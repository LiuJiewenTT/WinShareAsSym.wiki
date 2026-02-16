Welcome to the WinShareAsSym wiki!

<ul>
{% for page in site.data["wiki-pages"] %}
  <li><a href="./{{ page | append: '.html' }}">{{ page }}</a></li>
{% endfor %}
</ul>
