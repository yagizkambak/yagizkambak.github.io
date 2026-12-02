---
layout: landing
title: All Articles
nav-menu: true
description: You may access all of my published content on Medium through this page.
image: ../assets/images/all-articles.jpg
banner-style: style-photo
author: null
show_tile: true
order: 3
---

{% include spotlights-style.html %}

<!-- Main -->
<div id="main">

<!-- Two -->
<section id="two" class="spotlights">
    {% for post in site.posts %}
    <section>
        <a href="{{ post.url | relative_url }}" class="image">
            <img src="{{ post.image }}" alt="" data-position="center center" />
        </a>
        <div class="content">
            <div class="inner">
                <header class="major">
                    <h3>{{ post.title }}</h3>
                </header>
                <p>{{ post.excerpt | strip_html | truncatewords: 35 }}</p>
                <p><em>{{ post.date | date: "%B %d, %Y" }}</em></p>
                <ul class="actions">
                    <li><a href="{{ post.url | relative_url }}" class="button">Read the Article</a></li>
                </ul>
            </div>
        </div>
    </section>
    {% endfor %}
</section>

</div>