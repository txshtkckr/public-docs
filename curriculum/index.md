---
title: BoozeTutor curricula
---
# BoozeTutor curricula

The full curriculum of each course: every strand, lesson and topic at every level, as the app shows it.
{% for course in site.data.curriculum.courses %}
## {{ course.name }}

<p class="langs">{% for l in site.data.curriculum.languages %}<a href="{{ l.dir }}{{ course.id }}" lang="{{ l.code }}">{{ l.name }}</a>{% unless forloop.last %} &middot; {% endunless %}{% endfor %}</p>
{% endfor %}
