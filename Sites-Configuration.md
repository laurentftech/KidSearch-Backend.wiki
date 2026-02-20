# Configuration des sites (sites.yml)

Le fichier `config/sites.yml` définit les sites que le crawler va indexer.

## Structure de base

```yaml
sites:
  - name: "Nom du site"
    crawl: "https://example.com"
    type: html          # html | json | mediawiki
    max_pages: 500      # 0 = illimité
    depth: 3
```

## Types de sources

### `html` — Site web classique

Suit les liens à partir de l'URL de départ jusqu'à la profondeur indiquée.

```yaml
- name: "Mon site"
  crawl: "https://example.com"
  type: html
  max_pages: 1000
  depth: 4
  delay: 1.0                    # Délai entre requêtes (secondes)
  selector: ".article-content"  # Sélecteur CSS du contenu principal (optionnel)
  exclude:
    - "/login"
    - "/admin"
  no_index:                     # Visité pour les liens mais pas indexé
    - "/categories"
```

### `mediawiki` — Wikipedia, Vikidia...

Utilise l'API MediaWiki pour récupérer toutes les pages efficacement.

```yaml
- name: "Vikidia FR"
  crawl: "https://fr.vikidia.org"
  type: mediawiki
  max_pages: 50000
```

### `json` — API JSON

```yaml
- name: "Mon API"
  crawl: "https://api.example.com/articles"
  type: json
  lang: "fr"
  json:
    root: "items"           # Clé racine contenant la liste
    title: "title"
    url: "https://example.com/article/{{id}}"  # Template avec variables
    content: "body,summary"  # Champs de contenu (séparés par virgule)
    image: "thumbnail_url"
```

## Propriétés complètes

| Propriété | Type | Description |
|---|---|---|
| `name` | string | Nom du site (utilisé pour filtrer dans Typesense) |
| `crawl` | string | URL de départ |
| `type` | string | `html`, `json` ou `mediawiki` |
| `max_pages` | int | Pages max à crawler (0 = illimité) |
| `depth` | int | Profondeur max de suivi des liens (html uniquement) |
| `delay` | float | Délai entre requêtes en secondes |
| `selector` | string | Sélecteur CSS du contenu (html uniquement) |
| `lang` | string | Langue du contenu : `fr`, `en`... |
| `exclude` | list | Patterns d'URL à ignorer complètement |
| `no_index` | list | Patterns visités mais non indexés |
| `json` | object | Mapping JSON (json uniquement) |

## Exemple complet

```yaml
sites:
  # Encyclopédie francophone pour enfants
  - name: "Vikidia"
    crawl: "https://fr.vikidia.org"
    type: mediawiki
    max_pages: 0

  # Site éducatif
  - name: "1jour1actu"
    crawl: "https://www.1jour1actu.com"
    type: html
    max_pages: 2000
    depth: 3
    delay: 1.5
    selector: ".entry-content"
    exclude:
      - "/wp-admin"
      - "/feed"
      - ".pdf"

  # API de ressources pédagogiques
  - name: "Ressources EN"
    crawl: "https://api.educationresources.example.com/list"
    type: json
    lang: "en"
    json:
      root: "resources"
      title: "name"
      url: "https://educationresources.example.com/resource/{{id}}"
      content: "description,full_text"
      image: "cover_image"
```

## Fichiers disponibles

- `config/sites.yml` — configuration active (non versionné)
- `config/sites.yml.example` — exemple à copier
- `config/sites-complet.yml` — liste étendue de sites éducatifs
