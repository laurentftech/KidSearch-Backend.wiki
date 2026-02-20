# KidSearch Backend — Wiki

Bienvenue sur la documentation complète de KidSearch Backend.

## Pages

| Page | Contenu |
|---|---|
| [Authentication](Authentication) | OIDC, proxy authcrunch, OAuth Google/GitHub, mot de passe |
| [Production Deployment](Production-Deployment) | HTTPS, Caddy, domaine personnalisé, Synology |
| [Environment Variables](Environment-Variables) | Référence complète de toutes les variables |
| [Sites Configuration](Sites-Configuration) | Configurer les sites à crawler (sites.yml) |

## Installation rapide

```bash
curl -fsSL https://raw.githubusercontent.com/laurentftech/MeilisearchCrawler/main/scripts/install.sh | bash
```

→ Pose 2 questions, génère les secrets, démarre tout.

## Architecture

```
Caddy (HTTPS) ──► Dashboard  :8501  (Streamlit)
              ──► API         :8080  (FastAPI)
                      │
                      ├── Typesense  :8108  (index local)
                      ├── Embeddings :8090  (HuggingFace TEI)
                      └── Google CSE        (recherche externe, optionnel)
```

## Commandes de base

```bash
make setup        # Configuration initiale ou reconfiguration
make docker-up    # Démarrer les services
make docker-down  # Arrêter les services
make docker-logs  # Suivre les logs
```
