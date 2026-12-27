<h2 id="publications" style="margin: 2px 0px 15px;">Selected Publications</h2>

<p class="publication-note">* Equal contribution <span aria-hidden="true">·</span> † Project leader</p>

<div class="publications">
  <ul class="bibliography" role="list">
    {% for paper in site.data.publications.main %}
    <li>
      <article class="pub-card">
        <div class="title">{{ paper.title | escape }}</div>
        <div class="author">{{ paper.authors }}</div>
        <div class="periodical">{{ paper.conference }}</div>
      </article>
    </li>
    {% endfor %}
  </ul>
</div>
