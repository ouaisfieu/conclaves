---
layout: default
title: Dossiers
permalink: /dossiers/
dossier: true
description: "Le détail de la crise budgétaire : contexte, chronologie, mesures sur la table, comparaison avec septembre, sources."
---
<div class="cadre large">
  <p class="surtitre">Dossiers</p>
  <h1>Tout le détail</h1>
  <p class="chapo" style="max-width: 40rem">Pour aller au-delà du récit : les chiffres, les dates, les tableaux de positions et toutes les sources.</p>
  <div class="cartes">
  {%- for d in site.data.navigation.dossiers %}
    <a class="carte" href="{{ d.url | relative_url }}"><strong>{{ d.titre }}</strong><span>{{ d.resume }}</span></a>
  {%- endfor %}
  </div>
</div>
