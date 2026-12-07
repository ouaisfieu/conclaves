# Conclave budgétaire Arizona (décembre 2026)

Site statique en français sur le conclave budgétaire de la coalition Arizona : contexte, chronologie, points de blocage, comparaison avec le conclave de fin septembre 2026, suivi des décisions, incertitudes et sources.

Le site est construit avec Jekyll, que GitHub Pages compile automatiquement : aucune étape de build n'est nécessaire.

## Publier avec GitHub Pages

1. Sur GitHub, ouvrir **Settings → Pages** du dépôt.
2. Sous **Build and deployment**, choisir **Source : Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Enregistrer.
3. Après une ou deux minutes, le site est en ligne à l'adresse `https://ouaisfieu.github.io/conclaves/`.

Si le dépôt change de nom ou si vous utilisez un domaine personnalisé, adaptez `baseurl` et `url` dans `_config.yml`.

## Prévisualiser en local (facultatif)

```sh
gem install jekyll
jekyll serve
# puis ouvrir http://127.0.0.1:4000/conclaves/
```

## Organisation

| Fichier | Contenu |
|---|---|
| `_data/statut.yml` | Bandeau d'état affiché sur toutes les pages |
| `_data/decisions.yml` | Suivi des décisions et journal du conclave |
| `index.md` | Accueil et synthèse |
| `contexte.md` | Trajectoire budgétaire, dette, Europe, défense, mouvement social |
| `chronologie.md` | Chronologie de juillet à décembre 2026 |
| `sur-la-table.md` | Format, points de blocage, mesures discutées |
| `acteurs.md` | Les personnages, leurs relations, clashs et propos anonymes |
| `comparaison.md` | Ce qui a changé depuis septembre, inflation, accord de 2025 |
| `decisions.md` | Page de suivi (alimentée par `_data/decisions.yml`) |
| `sources.md` | Incertitudes, sources engagées, liste des sources |

Pour mettre le site à jour pendant et après le conclave, voir [MISE-A-JOUR.md](MISE-A-JOUR.md).
