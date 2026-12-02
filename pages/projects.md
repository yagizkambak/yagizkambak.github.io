---
layout: landing
title: Projects
nav-menu: true
description: Tools I build for the pipelines I work with every day.
image: ../assets/images/banner2.jpg
banner-style: style-photo
show_tile: false
order: 2
---

{% include spotlights-style.html %}

<!-- Main -->
<div id="main">

<section id="two" class="spotlights">
    {% for project in site.data.projects %}
    <section>
        <a href="{{ project.links[0].url }}" class="image">
            <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" />
        </a>
        <div class="content">
            <div class="inner">
                <header class="major">
                    <h3>{{ project.title }}</h3>
                </header>
                <p>{{ project.summary }}</p>
                <p><em>{{ project.meta }}</em></p>
                <ul class="actions">
                    {% for link in project.links %}
                    <li><a href="{{ link.url }}" class="button{% if forloop.first %} special{% endif %}">{{ link.label }}</a></li>
                    {% endfor %}
                </ul>
            </div>
        </div>
    </section>
    {% endfor %}
</section>

</div>
