# Mettre le site à jour pendant le conclave

Tout se modifie directement sur GitHub (bouton crayon sur le fichier), sans rien installer. Chaque modification enregistrée sur `main` republie le site en une ou deux minutes.

## 1. Le bandeau d'état : `_data/statut.yml`

C'est le premier fichier à toucher. Il change le bandeau en haut de toutes les pages.

```yaml
etat: en_cours          # en_attente | en_cours | accord | echec
message: >-
  Les présidents se sont séparés à 23h sans accord. Reprise mardi à 10h.
mis_a_jour: "7 décembre 2026, 23h30"
```

La couleur du bandeau suit `etat` : jaune (en attente), bleu (en cours), vert (accord), rouge (échec).

## 2. Les décisions : `_data/decisions.yml`

Pour chaque dossier, quand une source fiable rapporte un arbitrage :

```yaml
  - nom: Économie sur l'indexation
    au_depart: "..."            # ne pas modifier
    statut: accord              # ouvert | accord | abandonne | reporte
    decision: "Économie de 450 millions, sans saut d'index."
    source: "https://..."
```

Pour le journal, ajouter une entrée **en haut** de la liste `journal` :

```yaml
journal:
  - quand: "8 décembre, 2h"
    quoi: "Accord annoncé par le Premier ministre."
    source: "https://..."
```

Un nouveau dossier peut être ajouté en copiant un bloc existant.

## 3. La chronologie : `chronologie.md`

Ajouter une ligne **en tête** du tableau, sous la ligne `|---|---|` :

```markdown
| **8 décembre** | Accord sur ... |
```

## 4. Après le conclave

- Mettre à jour la synthèse de l'accueil (`index.md`), en particulier la section « L'essentiel ».
- Dans `comparaison.md`, remplacer « En cours » par l'issue dans la ligne **Issue** du tableau.
- Dans `sources.md`, ajouter les nouvelles sources et signaler avec `<span class="tag engagee">source engagée</span>` celles qui sont militantes, partisanes, gouvernementales ou liées à l'auteur.

## Conventions

- `<span class="tag fait">Faits</span>` : ce que disent les sources.
- `<span class="tag analyse">Analyse</span>` : une interprétation.
- `<span class="tag engagee">source engagée</span>` : une source non neutre.
- Une décision n'entre dans `decisions.yml` que si une source identifiée la rapporte.
