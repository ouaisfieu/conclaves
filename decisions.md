---
layout: default
title: Décisions du conclave
permalink: /decisions/
description: "Suivi des arbitrages du conclave budgétaire, dossier par dossier."
---

Cette page suit le sort de chaque point de blocage. **Au 7 décembre 2026 avant 14h, aucune décision n'est prise.** Une décision n'est notée ici que lorsqu'elle est rapportée par une source identifiée, et tout reste lié à un accord global tant que celui-ci n'est pas annoncé.

## Dossier par dossier

<div class="table-wrap">
<table>
  <thead><tr><th>Dossier</th><th>Positions au départ</th><th>Statut</th><th>Décision</th></tr></thead>
  <tbody>
  {%- for d in site.data.decisions.dossiers %}
    {%- case d.statut -%}
      {%- when "accord" -%}{%- assign lib = "Tranché" -%}
      {%- when "abandonne" -%}{%- assign lib = "Abandonné" -%}
      {%- when "reporte" -%}{%- assign lib = "Reporté" -%}
      {%- else -%}{%- assign lib = "Ouvert" -%}
    {%- endcase %}
    <tr>
      <td><strong>{{ d.nom }}</strong></td>
      <td>{{ d.au_depart }}</td>
      <td>{{ lib }}</td>
      <td>{% if d.decision != "" %}{{ d.decision }}{% if d.source != "" %} (<a href="{{ d.source }}">source</a>){% endif %}{% else %}<em>en attente</em>{% endif %}</td>
    </tr>
  {%- endfor %}
  </tbody>
</table>
</div>

Le détail des positions est sur la page [Ce qui est sur la table]({{ '/sur-la-table/' | relative_url }}).

## Journal du conclave

<ul>
{%- for e in site.data.decisions.journal %}
  <li><strong>{{ e.quand }}.</strong> {{ e.quoi }}{% if e.source and e.source != "" %} (<a href="{{ e.source }}">source</a>){% endif %}</li>
{%- endfor %}
</ul>
