# Authentification

KidSearch supporte plusieurs méthodes d'authentification pour le dashboard. L'installation par défaut (`make setup`) configure un mot de passe simple.

## Méthodes disponibles

| Méthode | Cas d'usage | Complexité |
|---|---|---|
| Mot de passe simple | Dev / usage personnel | ⭐ Minimal |
| OIDC | SSO via Keycloak, Authentik, Google... | ⭐⭐ |
| OAuth Google / GitHub | Login avec compte existant | ⭐⭐ |
| Proxy authcrunch | Production avec Caddy | ⭐⭐⭐ |

---

## Mot de passe simple

Le plus rapide. Configuré lors du `make setup` ou manuellement dans `.env` :

```env
AUTH_PROVIDERS=simple
DASHBOARD_PASSWORD=mon_mot_de_passe
```

---

## OIDC (Keycloak, Authentik, Google Workspace...)

```env
AUTH_PROVIDERS=oidc
OIDC_ISSUER=https://auth.example.com
OIDC_CLIENT_ID=kidsearch
OIDC_CLIENT_SECRET=your_client_secret
OIDC_REDIRECT_URI=https://dashboard.example.com/
OIDC_SCOPES=openid profile email
```

Le fournisseur OIDC doit autoriser la redirect URI configurée.

---

## OAuth Google

1. Créez des identifiants OAuth dans la [Google Cloud Console](https://console.cloud.google.com/)
2. Type : **Application Web**, redirect URI : `https://votre-dashboard/`

```env
AUTH_PROVIDERS=google
GOOGLE_OAUTH_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_OAUTH_CLIENT_SECRET=xxx
GOOGLE_OAUTH_REDIRECT_URI=https://dashboard.example.com/
```

---

## OAuth GitHub

1. Créez une OAuth App sur [github.com/settings/developers](https://github.com/settings/developers)
2. Homepage URL et callback URL pointent vers votre dashboard

```env
AUTH_PROVIDERS=github
GITHUB_OAUTH_CLIENT_ID=xxx
GITHUB_OAUTH_CLIENT_SECRET=xxx
GITHUB_OAUTH_REDIRECT_URI=https://dashboard.example.com/
```

---

## Proxy authcrunch (Caddy — Production)

Méthode recommandée en production. Caddy avec le plugin authcrunch gère l'authentification OIDC et injecte les informations utilisateur dans les headers HTTP.

```env
AUTH_PROVIDERS=proxy
AUTH_PROXY_ENABLED=true
AUTH_PROXY_LOGOUT_URL=/
AUTH_PROXY_EMAIL_HEADER=X-Token-User-Email
AUTH_PROXY_NAME_HEADER=X-Token-User-Name
```

Exemple Caddyfile minimal :

```caddy
{
    security {
        authorization policy kidsearch_policy {
            set auth url https://auth.example.com
            allow roles authp/user
            inject headers with claims
        }
    }
}

https://dashboard.example.com {
    authorize with kidsearch_policy
    reverse_proxy kidsearch-all:8501 {
        header_up Connection {>Connection}
        header_up Upgrade {>Upgrade}
    }
}
```

---

## Restriction par email

Toutes méthodes confondues, vous pouvez restreindre l'accès à une liste d'emails :

```env
ALLOWED_EMAILS=alice@example.com,bob@example.com
```

Si vide : tous les utilisateurs authentifiés ont accès.

---

## Désactiver l'authentification (dev uniquement)

```env
AUTH_DISABLED=true
```

> ⚠️ Ne jamais utiliser en production.
