---
title: Home
---

# Trans_isolation workshop 2027!

{% include figure.html img="Drave_2023.jpg" alt="intro image here" caption="Library workshop" width="75%" %}
*Workshop date and location*
A minimal Jekyll theme for creating workshop websites.
*Spakers*

*Add your workshop abstract here!*

Lorem ipsum dolor sit amet, consectetur adipiscing elit. In pulvinar consequat enim, ac venenatis nisl aliquet quis. Quisque consectetur condimentum interdum. Proin sed quam at quam lacinia mollis. Nullam lacinia euismod enim, vel varius odio mattis sit amet. Fusce luctus leo lorem, quis aliquet diam ornare et. Donec ut lectus ut mi tristique semper. Vivamus posuere nibh odio, vel cursus neque faucibus sit amet. Phasellus sagittis ultrices arcu, sit amet posuere erat egestas quis. Nulla molestie nibh commodo, feugiat sapien ac, sodales tortor. Pellentesque vitae dolor nibh. Sed feugiat est euismod tempor accumsan. Mauris vel lectus iaculis, consequat turpis ut, convallis mi. 

*See also:* [workshop-template-b](https://evanwill.github.io/workshop-template-b/), Bootstrap version.

<div class="toc" markdown="1">
## Contents:

{% for lesson in site.pages %}
{% if lesson.nav == true %}- [{{ lesson.title }}]({{ lesson.url | relative_url }}){% endif %}
{% endfor %}
</div>

Hosted by [University of Idaho Library](http://www.lib.uidaho.edu/), {{ site.pub_year }}.
 
> built using [Jekyll](https://jekyllrb.com/) and [GitHub Pages](https://pages.github.com/)
>
> images and content: cc-by-sa <a href="https://github.com/{{ site.github_username }}">{{ site.author }}</a> {{ site.pub_year}} (get [source code]({{ site.repo }})).
> Last build date: {{ site.time | date: "%Y-%m-%d" }}.
>
> <a href="http://creativecommons.org/licenses/by-sa/4.0/" rel="license"><img style="border-width: 0;" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" alt="Creative Commons License" /></a>
