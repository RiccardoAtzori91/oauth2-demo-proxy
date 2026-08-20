# OAuth2 Proxy + React + Go Backend + GitLab OIDC JWT Verification

Questa configurazione utilizza **OAuth2 Proxy in modalità OIDC** per autenticare gli utenti tramite GitLab self-hosted, e passa l'**id_token JWT** al backend Go per verificarlo **offline senza fare call a GitLab**.

## Architettura

```
┌──────────────────────────────────────────────────────────┐
│                    Browser / Client                       │
└────────────────────────────┬─────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   NGINX (80)    │
                    │  reverse proxy  │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
   ┌────▼─────┐      ┌──────▼────────┐   ┌──────▼─────┐
   │ OAuth2    │      │   Frontend    │   │  Backend   │
   │ Proxy     │      │   React       │   │   Go       │
   │ (4180)    │      │   (3000)      │   │   (8080)   │
   └────┬─────┘      └──────┬────────┘   └──────┬─────┘
        │                   │                   │
        │            ┌──────┴───────┐           │
        │            │              │           │
        │    ┌───────▼──────┐       │           │
        │    │ OIDC Token   │       │           │
        │    │ (id_token)   │       │           │
        │    └──────────────┘       │           │
        │                           │           │
        └─────────────────────────────────────┐ │
                                  │           │ │
                                  └───────────┼─┘
                            Authorization    │
                            X-Access-Token    │
                            X-User            │
                            X-Email           │
                                              │
                                    ┌─────────▼────────┐
                                    │  GitLab OIDC     │
                                    │ (login + JWKS)   │
                                    └──────────────────┘
```

## Flusso di Autenticazione

1. **Utente accede** → Browser → Nginx
2. **Nginx chiede verifica** → oauth2-proxy tramite `/oauth2/auth`
3. **oauth2-proxy redirige** → GitLab OIDC login
4. **Utente si logga** su GitLab
5. **GitLab rilascia**:
   - `id_token` (JWT con claims utente)
   - `access_token` (per chiamare GitLab API)
6. **oauth2-proxy salva** entrambi nel cookie di sessione
7. **Nginx** passa:
   - `Authorization: Bearer <id_token>` al backend
   - `X-Access-Token: <access_token>` al backend
8. **Backend Go** verifica il JWT **offline** usando le chiavi pubbliche di GitLab (JWKS)
9. **Zero latenza** — nessuna chiamata a GitLab a runtime

## Struttura Progetto

```
project/
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
├── oauth2-proxy/
│   └── oauth2-proxy.cfg
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       └── App.tsx
├── backend/
│   ├── Dockerfile
│   ├── go.mod
│   ├── go.sum
│   └── main.go
└── README.md
```

## Configurazione

### 1. GitLab OIDC Registration

Nel tuo GitLab self-hosted:

1. Accedi come admin
2. Vai a **Admin Area → Applications** (oppure User Settings → Applications)
3. Crea una nuova app OAuth:
   - **Name**: `Oauth2 Proxy OIDC`
   - **Redirect URI**: `http://localhost/oauth2/callback`
   - **Scopes**: seleziona `openid`, `read_user`, `api`
4. Salva e copia:
   - **Application ID** (Client ID)
   - **Secret** (Client Secret)

### 2. docker-compose.yml

```yaml
version: "3.8"

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - oauth2-proxy
      - frontend
      - backend

  oauth2-proxy:
    image: quay.io/oauth2-proxy/oauth2-proxy:v7.6.0
    command: --config=/etc/oauth2-proxy.cfg
    volumes:
      - ./oauth2-proxy/oauth2-proxy.cfg:/etc/oauth2-proxy.cfg:ro
    expose:
      - "4180"

  frontend:
    build: ./frontend
    expose:
      - "3000"

  backend:
    build: ./backend
    expose:
      - "8080"
```

### 3. oauth2-proxy/oauth2-proxy.cfg

```ini
# OIDC Provider Configuration
provider = "oidc"
oidc_issuer_url = "https://gitlab.tuodominio.com"

# OAuth Application Credentials
client_id = "<GITLAB_APP_ID>"
client_secret = "<GITLAB_APP_SECRET>"

# Callback URL
redirect_url = "http://localhost/oauth2/callback"

# Scopes (openid è OBBLIGATORIO per ottenere id_token)
scope = "openid read_user api"

# Pass ID Token to Backend
# - set_xauthrequest: abilita X-Auth-Request-* headers
# - pass_access_token: passa l'access_token come X-Auth-Request-Access-Token
# - set_authorization_header: mette l'id_token in Authorization: Bearer <jwt>
set_xauthrequest = true
pass_access_token = true
set_authorization_header = true

# Cookie Configuration
cookie_secret = "<RANDOM_32_BYTE_BASE64>"
cookie_refresh = "55m"
cookie_secure = false        # true in produzione con HTTPS
cookie_httponly = true

# HTTP Server
http_address = "0.0.0.0:4180"
email_domains = ["*"]
upstreams = ["static://200"]
```

**Genera il `cookie_secret`:**
```bash
python3 -c 'import os,base64; print(base64.urlsafe_b64encode(os.urandom(32)).decode())'
```

### 4. nginx/nginx.conf

```nginx
worker_processes 1;
events { worker_connections 1024; }

http {
  server {
    listen 80;
    server_name localhost;

    # ─── OAuth2 Proxy Endpoints ───────────────────────
    location /oauth2/ {
      proxy_pass       http://oauth2-proxy:4180;
      proxy_set_header Host                    $host;
      proxy_set_header X-Real-IP               $remote_addr;
      proxy_set_header X-Scheme                $scheme;
      proxy_set_header X-Auth-Request-Redirect $request_uri;
    }

    location = /oauth2/auth {
      internal;
      proxy_pass              http://oauth2-proxy:4180/oauth2/auth;
      proxy_set_header        Content-Length   "";
      proxy_pass_request_body off;
    }

    # ─── Backend API (Protetto) ────────────────────────
    location /api/ {
      auth_request /oauth2/auth;
      error_page 401 = /oauth2/start?rd=$request_uri;

      # ID Token JWT (per autenticazione nel backend)
      auth_request_set $id_token $upstream_http_authorization;
      proxy_set_header Authorization $id_token;

      # Access Token (per chiamare GitLab API)
      auth_request_set $access_token $upstream_http_x_auth_request_access_token;
      proxy_set_header X-Access-Token $access_token;

      # Informazioni Utente
      auth_request_set $user  $upstream_http_x_auth_request_user;
      auth_request_set $email $upstream_http_x_auth_request_email;
      proxy_set_header X-User  $user;
      proxy_set_header X-Email $email;

      proxy_pass http://backend:8080;
      proxy_set_header Host $host;
    }

    # ─── Frontend React (Protetto) ─────────────────────
    location / {
      auth_request /oauth2/auth;
      error_page 401 = /oauth2/start?rd=$request_uri;

      proxy_pass http://frontend:3000;
      proxy_set_header Host $host;
    }
  }
}
```

### 5. backend/Dockerfile

```Dockerfile
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go mod download
RUN go build -o server .

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

### 6. backend/go.mod

```
module myapp

go 1.21

require (
    github.com/coreos/go-oidc/v3 v3.9.0
)
```

### 7. backend/main.go

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"strings"

	"github.com/coreos/go-oidc/v3/oidc"
)

var verifier *oidc.IDTokenVerifier

func init() {
	// Inizializza il provider OIDC
	provider, err := oidc.NewProvider(
		context.Background(),
		"https://gitlab.tuodominio.com",
	)
	if err != nil {
		log.Fatalf("Failed to create OIDC provider: %v", err)
	}

	// Crea il verifier per validare i JWT
	verifier = provider.Verifier(&oidc.Config{
		ClientID: "<GITLAB_APP_ID>", // DEVE matchare il client_id in oauth2-proxy
	})

	log.Println("OIDC provider initialized")
}

func main() {
	// Middleware di autenticazione
	http.Handle("/api/", authMiddleware(http.HandlerFunc(handleAPI)))
	http.HandleFunc("/health", handleHealth)

	log.Println("Backend listening on :8080")
	http.ListenAndServe(":8080", nil)
}

// Middleware che verifica il JWT
func authMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Estrai il JWT dall'header Authorization: Bearer <token>
		auth := r.Header.Get("Authorization")
		if !strings.HasPrefix(auth, "Bearer ") {
			http.Error(w, "missing or invalid authorization header", http.StatusUnauthorized)
			return
		}
		rawToken := strings.TrimPrefix(auth, "Bearer ")

		// Verifica la firma del JWT OFFLINE
		// (usa le chiavi pubbliche di GitLab già cachate)
		idToken, err := verifier.Verify(r.Context(), rawToken)
		if err != nil {
			http.Error(w, fmt.Sprintf("invalid token: %v", err), http.StatusUnauthorized)
			return
		}

		// Estrai i claims dal JWT
		var claims struct {
			Sub               string   `json:"sub"`
			Email             string   `json:"email"`
			EmailVerified     bool     `json:"email_verified"`
			PreferredUsername string   `json:"preferred_username"`
			Groups            []string `json:"groups"`
		}

		if err := idToken.Claims(&claims); err != nil {
			http.Error(w, fmt.Sprintf("failed to extract claims: %v", err), http.StatusInternalServerError)
			return
		}

		// Metti i claims nel context per gli handler successivi
		ctx := context.WithValue(r.Context(), "claims", claims)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

func handleAPI(w http.ResponseWriter, r *http.Request) {
	// Estrai i claims dal context
	claims := r.Context().Value("claims").(struct {
		Sub               string   `json:"sub"`
		Email             string   `json:"email"`
		EmailVerified     bool     `json:"email_verified"`
		PreferredUsername string   `json:"preferred_username"`
		Groups            []string `json:"groups"`
	})

	// Recupera l'access_token se devi chiamare GitLab API
	accessToken := r.Header.Get("X-Access-Token")

	// Esempio di autorizzazione granulare: solo utenti del gruppo "developers"
	if len(claims.Groups) > 0 {
		hasAccess := false
		for _, group := range claims.Groups {
			if group == "developers" {
				hasAccess = true
				break
			}
		}
		if !hasAccess {
			http.Error(w, "forbidden: not in developers group", http.StatusForbidden)
			return
		}
	}

	// Rispondi con le info dell'utente
	response := map[string]interface{}{
		"user":           claims.PreferredUsername,
		"email":          claims.Email,
		"groups":         claims.Groups,
		"has_api_token":  accessToken != "",
		"message":        "Successfully authenticated with JWT verification!",
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(response)
}

func handleHealth(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]string{"status": "ok"})
}
```

### 8. frontend/Dockerfile

```Dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 3000
```

### 9. frontend/src/App.tsx

```typescript
import { useEffect, useState } from "react";

interface User {
  user: string;
  email: string;
  groups: string[];
  has_api_token: boolean;
  message: string;
}

function App() {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    // Chiama il backend — il cookie di sessione viene inviato automaticamente
    fetch("/api/user", {
      credentials: "include",
    })
      .then((res) => {
        if (res.status === 401) {
          // Sessione scaduta, redirect al login
          window.location.href = "/oauth2/start";
          return Promise.reject("Unauthorized");
        }
        return res.json();
      })
      .then((data) => {
        setUser(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err.toString());
        setLoading(false);
      });
  }, []);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  if (!user) return <div>No user data</div>;

  return (
    <div style={{ padding: "20px", fontFamily: "Arial" }}>
      <h1>Welcome, {user.user}!</h1>
      <p>Email: {user.email}</p>
      <p>Groups: {user.groups.join(", ") || "None"}</p>
      <p>Has API Token: {user.has_api_token ? "Yes" : "No"}</p>
      <p>{user.message}</p>
      <a href="/oauth2/sign_out">Sign Out</a>
    </div>
  );
}

export default App;
```

## Avvio

### 1. Configura le variabili

Modifica i file:
- `oauth2-proxy/oauth2-proxy.cfg`: sostituisci `<GITLAB_APP_ID>`, `<GITLAB_APP_SECRET>`, `<RANDOM_32_BYTE_BASE64>`, `gitlab.tuodominio.com`
- `backend/main.go`: sostituisci `<GITLAB_APP_ID>` e `https://gitlab.tuodominio.com`

### 2. Build e run

```bash
docker-compose up --build
```

### 3. Accedi

Vai a `http://localhost` nel browser. Verrai reindirizzato a GitLab per il login.

## Cosa ottieni

✅ **Verifica JWT offline** — zero latenza, zero dipendenza da GitLab a runtime  
✅ **Accesso all'access_token** — per chiamare GitLab API a nome dell'utente  
✅ **Autorizzazione granulare** — puoi controllare accessi tramite gruppi GitLab  
✅ **Info utente completa** — email, username, gruppi, tutto nel JWT  
✅ **Sessione sicura** — token firmato crittograficamente  

## Headers ricevuti dal backend

Ogni richiesta autenticata riceve:
- `Authorization: Bearer <id_token_jwt>` — JWT firmato con claims utente
- `X-Access-Token: <access_token>` — per chiamare GitLab API
- `X-User: <username>` — username da oauth2-proxy
- `X-Email: <email>` — email da oauth2-proxy

## Come usare il token per chiamare GitLab API

Nel backend Go:

```go
func callGitLabAPI(accessToken string) error {
	req, _ := http.NewRequest("GET",
		"https://gitlab.tuodominio.com/api/v4/projects?membership=true", nil)
	req.Header.Set("Authorization", "Bearer "+accessToken)

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()

	var projects []map[string]interface{}
	json.NewDecoder(resp.Body).Decode(&projects)

	// Usa i dati...
	return nil
}
```

## Troubleshooting

### "invalid token" error nel backend

- Verifica che `client_id` in `oauth2-proxy.cfg` e `backend/main.go` siano identici
- Verifica che `oidc_issuer_url` e `https://gitlab.tuodominio.com` siano identici
- Controlla i log: `docker-compose logs backend`

### Sessione scaduta

- oauth2-proxy refresha automaticamente con `cookie_refresh = "55m"`
- Se scade comunque, il browser viene reindirizzato a `/oauth2/start`

### CORS errors

- Se il frontend chiama il backend da un dominio diverso, aggiungi:
  ```nginx
  proxy_set_header Access-Control-Allow-Origin *;
  ```

## Risorse

- [oauth2-proxy OIDC Docs](https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/providers/oidc/)
- [GitLab OIDC Provider](https://docs.gitlab.com/ee/integration/openid_connect_provider.html)
- [go-oidc Library](https://github.com/coreos/go-oidc)
- [RFC 6749 - OAuth 2.0](https://tools.ietf.org/html/rfc6749)
- [RFC 7519 - JWT](https://tools.ietf.org/html/rfc7519)
