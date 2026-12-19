---
layout: default
title: Ana Sayfa
---
<section>
  <h2>Yazılar</h2>
  <ul class="list">
    {% for post in site.posts limit:5 %}
    <li>
      <a href="{{ post.external_url | default: post.url | relative_url }}">{{ post.title }}</a>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%d.%m.%Y" }}</time>
    </li>
    {% endfor %}
  </ul>
  <p><a href="{{ '/blog/' | relative_url }}">Tüm yazılar →</a></p>
</section>

<section id="baglantilar">
  <h2>Bağlantılar</h2>
  <ul class="links">
    <li><a href="https://www.linkedin.com/in/tolgaaydemir/">LinkedIn</a></li>
    <li><a href="https://github.com/aydemirtolga">GitHub</a></li>
    <li><a href="https://medium.com/@tolgaaydemir">Medium</a></li>
    <li><a href="https://www.youtube.com/@softaydemir">YouTube</a></li>
    <li><a href="https://www.instagram.com/softaydemir">Instagram</a></li>
  </ul>
</section>
