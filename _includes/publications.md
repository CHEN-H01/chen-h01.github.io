<h2 id="publications" style="margin: 2px 0px 15px;">Selected Publications</h2>

<p class="publication-note">* Equal contribution <span aria-hidden="true">·</span> † Project leader</p>

<div class="publications">
  <ul class="bibliography" role="list">
    {% for paper in site.data.publications.main %}
    <li>
      <article class="pub-card">
        {% if paper.image %}
        <a class="publication-image" href="{{ paper.image | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="View figure for {{ paper.title | escape }}">
          <img src="{{ paper.image | relative_url }}" alt="{{ paper.image_alt | escape }}" width="{{ paper.image_width }}" height="{{ paper.image_height }}" loading="lazy" decoding="async">
        </a>
        {% endif %}
        <div class="publication-content">
          <div class="title">
            {% if paper.pdf %}
            <a href="{{ paper.pdf | escape }}" target="_blank" rel="noopener noreferrer">{{ paper.title | escape }}</a>
            {% else %}
            {{ paper.title | escape }}
            {% endif %}
          </div>
          <div class="author">{{ paper.authors }}</div>
          <div class="periodical">{{ paper.conference }}</div>
        </div>
      </article>
    </li>
    {% endfor %}
  </ul>
</div>
