---
title: 공유 파일
---
# 공유 파일

<ul>
{% for p in site.html_pages %}{% unless p.url == "/" or p.url == "/404.html" %}<li><a href="{{ p.url | relative_url }}">{{ p.path | escape }}</a></li>
{% endunless %}{% endfor %}{% for f in site.static_files %}{% unless f.extname == ".md" %}<li><a href="{{ f.path | relative_url }}">{{ f.path | remove_first: "/" | escape }}</a></li>
{% endunless %}{% endfor %}</ul>
