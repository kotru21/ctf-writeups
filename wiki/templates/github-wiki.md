{% set library = url_for('home', _external=true) -%}
<p align="center">
  <a href="{{ library }}">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="{{ url_for('static', filename='brand/bsuir-ctf-neon.svg', _external=true) }}">
      <img src="{{ url_for('static', filename='brand/bsuir-ctf-dark.svg', _external=true) }}" alt="{{ site }}" width="320">
    </picture>
  </a>
</p>

<p align="center"><samp>DATACITY &nbsp; // &nbsp; {{ year }}</samp></p>

[![Ночная панорама DataCity]({{ url_for('static', filename='responsive/datacity-1020.webp', _external=true) }})]({{ library }})

<h2 align="center"><a href="{{ library }}">Открыть библиотеку райтапов →</a></h2>

<div align="center">

| Направление | Райтапы |
|:---|---:|
{% for key, group in groups.items() -%}
{% set link = url_for('home', category=key, _external=true) if group.docs else platform -%}
| [**{{ group.name|e }}**]({{ link }}){% if group.venue %} · {{ group.venue|e }}{% endif %} | {{ group.docs|length }} |
{% endfor -%}
| [**Все райтапы**]({{ url_for('home', view='list', _external=true) }}) | **{{ groups.values()|map(attribute='docs')|map('length')|sum }}** |

</div>
