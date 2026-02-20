# Déploiement en production

Cette page couvre la mise en production avec HTTPS, un domaine personnalisé et Caddy comme reverse proxy.

## Prérequis

- Un serveur Linux avec Docker installé
- Un nom de domaine pointant vers votre serveur
- Ports 80 et 443 ouverts

## 1. Installer KidSearch

```bash
curl -fsSL https://raw.githubusercontent.com/laurentftech/MeilisearchCrawler/main/scripts/install.sh | bash
```

Lors du setup, configurez les URLs de production quand demandé.

## 2. Configurer les URLs dans .env

```env
FRONTEND_URL=https://search.example.com
API_DISPLAY_HOST=api.example.com
DASHBOARD_DISPLAY_HOST=dashboard.example.com
DISPLAY_HOST=api.example.com
```

## 3. Installer Caddy avec le plugin authcrunch

Si vous utilisez l'authentification proxy (recommandé) :

```bash
# Télécharger Caddy avec xcaddy
curl -fsSL https://getcaddy.com | bash -s personal

# Ou via Docker
docker pull caddy:latest
```

Pour authcrunch, utilisez l'image custom ou compilez avec `xcaddy` :

```bash
xcaddy build --with github.com/greenpau/caddy-security
```

## 4. Caddyfile complet

```caddy
{
    email admin@example.com

    security {
        local identity store localdb {
            realm local
            path /data/auth/users.json
        }

        authentication portal myportal {
            enable identity store localdb
            cookie domain example.com
        }

        authorization policy dashboard_policy {
            set auth url https://auth.example.com
            allow roles authp/admin
            inject headers with claims
        }
    }
}

# Dashboard de supervision
https://dashboard.example.com {
    authorize with dashboard_policy
    reverse_proxy kidsearch-all:8501 {
        header_up Connection {>Connection}
        header_up Upgrade {>Upgrade}
    }
}

# API
https://api.example.com {
    reverse_proxy kidsearch-all:8080
    header {
        X-Frame-Options SAMEORIGIN
        X-Content-Type-Options nosniff
    }
}
```

## 5. DNS Cloudflare (optionnel)

Si vous utilisez Cloudflare pour le DNS, ajoutez dans le Caddyfile :

```caddy
{
    acme_dns cloudflare {env.CLOUDFLARE_API_TOKEN}
}
```

Et dans l'environnement Docker ou système :

```bash
export CLOUDFLARE_API_TOKEN=your_token
```

## 6. Démarrer

```bash
# Lancer Caddy
caddy start --config /path/to/Caddyfile

# Lancer KidSearch
docker compose up -d
```

## Sur Synology NAS

1. Installez Docker via le Package Center
2. Utilisez le reverse proxy intégré Synology pour le HTTPS (Control Panel → Application Portal → Reverse Proxy)
3. Pointez les entrées vers `localhost:8501` (dashboard) et `localhost:8082` (API)
4. Pour l'authentification, le proxy Synology peut injecter des headers si configuré avec authcrunch

## Mémoire recommandée

| Service | Réservé | Limite |
|---|---|---|
| Typesense | 1.5 GB | 2.5 GB |
| Embeddings (HF) | 500 MB | 1 GB |
| KidSearch app | 256 MB | 512 MB |
| **Total** | **~2.3 GB** | **~4 GB** |
