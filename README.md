# Conclave budgétaire Arizona (décembre 2026)

**Le suivi est clos depuis le 27 décembre 2026** : le site reste en ligne comme archive (voir `cloture.md`).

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
| `index.html` | Accueil « En direct » : compte à rebours, curseurs, dossiers, fil |
| `cloture.md` | La note de clôture du 27 décembre 2026 |
| `recit.md` | Le long-read « Le dernier conclave », sources en notes |
| `acteurs.md` | Les personnages : distribution, attaques, cinq actes, portraits |
| `comprendre/` | Explicateurs : l'index, les 10 milliards, la méthode du conclave, lexique |
| `analyses/` | Analyses : qui paie, ce que la crise révèle, scénarios, nos angles morts |
| `dossiers.md` | Index des pages de fond |
| `contexte.md`, `chronologie.md`, `sur-la-table.md`, `comparaison.md`, `sources.md` | Pages de fond (mise en page `dossier`) |
| `_data/statut.yml` | État du conclave, titre et message de l'accueil, jauge |
| `_data/decisions.yml` | Curseurs (`ecarts`), statut des dossiers, fil du conclave |
| `_data/personnages.yml` | Distribution affichée sur le récit et les personnages |
| `_data/navigation.yml` | Menu principal et listes des dossiers, explicateurs et analyses |

Les pages de `comprendre/` et `analyses/` utilisent la mise en page `dossier` avec `rubrique` et `rubrique_url` dans l'en-tête, pour le lien de rubrique au-dessus du titre.

Pour mettre le site à jour pendant et après le conclave, voir [MISE-A-JOUR.md](MISE-A-JOUR.md).
