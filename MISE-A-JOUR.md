# Mettre le site à jour pendant le conclave

> **Le suivi est clos depuis le 27 décembre 2026.** Dans `_data/statut.yml`, `etat: clos` et `cloture: "27 décembre 2026"` affichent un bandeau gris « Suivi clos », un lien vers la note de clôture (`cloture.md`) et une mention dans le pied de page. Pour rouvrir le suivi, remettre `etat` à une autre valeur et vider `cloture`.

Tout se modifie directement sur GitHub (bouton crayon sur le fichier), sans rien installer. Chaque modification enregistrée sur `main` republie le site en une ou deux minutes.

## 1. L'état du conclave : `_data/statut.yml`

C'est le premier fichier à toucher. Il change l'en-tête de l'accueil « En direct » et le bandeau des autres pages.

```yaml
etat: en_cours          # en_attente | en_cours | accord | echec | affaires_courantes | clos
titre: "Conclave Arizona : nuit blanche à Bruxelles"
message: >-
  Les présidents se sont séparés à 23h sans accord. Reprise mardi à 10h.
identifie: 9            # milliards déjà identifiés (jauge)
mis_a_jour: "7 décembre 2026, 23h30"
```

La couleur du bandeau suit `etat` : jaune (en attente), bleu (en cours), vert (accord), rouge (échec ou affaires courantes), gris (suivi clos).

## 2. Les décisions : `_data/decisions.yml`

**Curseurs de l'accueil** (`ecarts`) : quand un compromis est annoncé sur l'index ou les millionnaires, inscrire le montant en millions dans `compromis` (par exemple `compromis: 600`). Un point vert « Accord » apparaît sur le curseur.

**Dossiers** : 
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

- Ajouter un chapitre VI au récit (`recit.md`) sur l'issue du conclave, et mettre à jour son chapeau.
- Si un nouveau personnage s'impose, l'ajouter dans `_data/personnages.yml`.
- Dans `comparaison.md`, remplacer « En cours » par l'issue dans la ligne **Issue** du tableau.
- Dans `sources.md`, ajouter les nouvelles sources et signaler avec `<span class="tag engagee">source engagée</span>` celles qui sont militantes, partisanes, gouvernementales ou liées à l'auteur.

## 5. Les analyses et explicateurs

- **Scénarios** (`analyses/scenarios.md`) : chaque scénario est un bloc `<section class="scenario">`. Quand l'issue est connue, ajouter en tête de page un encadré qui dit lequel s'est réalisé, et ce que nous avions mal anticipé. Ne pas réécrire les scénarios après coup.
- **Qui paie** (`analyses/qui-paie.md`) : remplacer les mesures « sur la table » par les mesures décidées, avec leur montant officiel.
- **Nos angles morts** (`analyses/angles-morts.md`) : y consigner toute erreur corrigée, avec sa date.
- **Index** (`comprendre/index-salaires.md`) : ajouter chaque mois le chiffre d'inflation de Statbel dans le graphique en colonnes (hauteur en px proportionnelle).
- **Lexique** (`comprendre/lexique.md`) : un terme = un `<dt>` et un `<dd>`, dans l'ordre alphabétique.
- Une nouvelle page de ces rubriques s'ajoute aussi dans `_data/navigation.yml` (listes `comprendre` ou `analyses`) pour apparaître dans l'index de la rubrique.

## Conventions

- `<span class="tag fait">Faits</span>` : ce que disent les sources (étiquette masquée à l'affichage).
- `<span class="tag analyse">Analyse</span>` : une interprétation.
- `<span class="tag engagee">source engagée</span>` : une source non neutre.
- `<span class="tag rumeur">anonyme</span>` : une confidence non attribuée.
- Dans le récit, les sources vont en notes de bas de page : `texte[^cle]`, puis `[^cle]: [Média, date](url)` en fin de fichier.
- Une décision n'entre dans `decisions.yml` que si une source identifiée la rapporte.
