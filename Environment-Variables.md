# Référence des variables d'environnement

Toutes les variables sont définies dans `.env`. Les valeurs entre crochets sont les défauts Docker.

## Obligatoires

| Variable | Description |
|---|---|
| `JWT_SECRET_KEY` | Clé de signature JWT — générer avec `python3 -c "import secrets; print(secrets.token_hex(32))"` |
| `TYPESENSE_API_KEY` | Clé d'accès Typesense (partagée entre les services) |

## Authentification

| Variable | Défaut | Description |
|---|---|---|
| `AUTH_DISABLED` | `false` | Désactiver toute auth (dev uniquement) |
| `AUTH_PROVIDERS` | _(auto)_ | Forcer une méthode : `simple`, `oidc`, `proxy`, `google`, `github` |
| `DASHBOARD_PASSWORD` | — | Mot de passe simple |
| `ALLOWED_EMAILS` | — | Restriction par email (séparés par virgule) |
| `AUTH_PROXY_ENABLED` | `false` | Activer l'auth proxy |
| `AUTH_PROXY_LOGOUT_URL` | `/` | URL de logout du proxy |
| `AUTH_PROXY_EMAIL_HEADER` | `X-Token-User-Email` | Header injecté par le proxy |
| `AUTH_PROXY_NAME_HEADER` | `X-Token-User-Name` | Header injecté par le proxy |
| `OIDC_ISSUER` | — | URL du fournisseur OIDC |
| `OIDC_CLIENT_ID` | — | Client ID OIDC |
| `OIDC_CLIENT_SECRET` | — | Client Secret OIDC |
| `OIDC_REDIRECT_URI` | `http://localhost:8501/` | URI de redirection OIDC |
| `OIDC_SCOPES` | `openid profile email` | Scopes demandés |
| `GOOGLE_OAUTH_CLIENT_ID` | — | OAuth Google |
| `GOOGLE_OAUTH_CLIENT_SECRET` | — | OAuth Google |
| `GITHUB_OAUTH_CLIENT_ID` | — | OAuth GitHub |
| `GITHUB_OAUTH_CLIENT_SECRET` | — | OAuth GitHub |

## JWT

| Variable | Défaut | Description |
|---|---|---|
| `JWT_ALGORITHM` | `HS256` | Algorithme de signature |
| `JWT_EXPIRATION_MINUTES` | `1440` | Durée de vie des tokens (24h) |

## API

| Variable | Défaut Docker | Description |
|---|---|---|
| `API_URL` | `http://kidsearch-all:8080/api` | URL interne utilisée par le Dashboard |
| `API_ENABLED` | `true` | Activer le backend API |
| `API_WORKERS` | `2` | Nombre de workers Uvicorn |

## Typesense

| Variable | Défaut Docker | Description |
|---|---|---|
| `TYPESENSE_URL` | `http://typesense:8108` | URL du service Typesense |
| `INDEX_NAME` | `kidsearch` | Nom de l'index |

## Embeddings

| Variable | Défaut Docker | Description |
|---|---|---|
| `EMBEDDING_PROVIDER` | `huggingface` | Provider : `huggingface` ou `gemini` |
| `HUGGINGFACE_API_URL` | `http://embeddings_small:80/embed` | ⚠️ Ne pas modifier en Docker |
| `HUGGINGFACE_MODEL` | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | Modèle utilisé |
| `EMBEDDING_BATCH_DELAY` | `2` | Délai entre les batches (secondes) |
| `GEMINI_API_KEY` | — | Clé API Google Gemini (provider alternatif) |
| `GEMINI_EMBEDDING_BATCH_SIZE` | `20` | Taille des batches Gemini |

## Reranking

| Variable | Défaut | Description |
|---|---|---|
| `RERANKING_ENABLED` | `true` | Activer le reranking sémantique |
| `RERANKER_API_URL` | `http://embeddings_small:80/embed` | ⚠️ Ne pas modifier en Docker |
| `RERANKER_MODEL` | _(même que HF)_ | Modèle de reranking |
| `RERANKER_BATCH_SIZE` | `3` | Taille des batches |
| `RERANKER_MAX_CHARS` | `200` | Longueur max des extraits |
| `RERANKER_CACHE_SIZE` | `4096` | Taille du cache LRU |
| `RERANKER_TIMEOUT` | `12` | Timeout en secondes |

## Recherche

| Variable | Défaut | Description |
|---|---|---|
| `MEILISEARCH_WEIGHT` | `0.7` | Poids des résultats locaux |
| `CSE_WEIGHT` | `0.3` | Poids des résultats Google CSE |
| `GOOGLE_CSE_API_KEY` | — | Clé API Google Custom Search |
| `GOOGLE_CSE_ID` | — | ID du moteur de recherche Google |

## Wiki intégré

| Variable | Défaut | Description |
|---|---|---|
| `WIKI_API_URL` | `https://fr.vikidia.org/w/api.php` | URL de l'API MediaWiki principale |
| `WIKI_SITE_URL` | `https://fr.vikidia.org/wiki/` | URL de base des articles |
| `WIKI_SITE_NAME` | `Vikidia` | Nom affiché |
| `WIKI_2_API_URL` | `https://en.vikidia.org/w/api.php` | Wiki secondaire |
| `WIKI_2_SITE_URL` | `https://en.vikidia.org/wiki/` | |
| `WIKI_2_SITE_NAME` | `Vikidia EN` | |

## URLs de production

| Variable | Description |
|---|---|
| `FRONTEND_URL` | URL publique du frontend (pour les headers CORS) |
| `DISPLAY_HOST` | Hôte affiché dans l'interface |
| `DASHBOARD_DISPLAY_HOST` | Hôte affiché pour le dashboard |
| `API_DISPLAY_HOST` | Hôte affiché pour l'API |

## Logs

| Variable | Défaut | Description |
|---|---|---|
| `LOG_LEVEL` | `info` | Niveau de log : `debug`, `info`, `warning`, `error` |
