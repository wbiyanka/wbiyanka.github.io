---
layout: default
title: About
---

<div class="about-grid">
  <div class="about-img">
    {% assign profile_exists = false %}
    {% for static_file in site.static_files %}
      {% if static_file.path == '/assets/images/profile.jpg' or static_file.path == '/assets/images/profile.JPG' %}
        {% assign profile_exists = true %}
      {% endif %}
    {% endfor %}
    {% if profile_exists %}
    <img src="{{ '/assets/images/profile.jpg' | relative_url }}" alt="Biyanka Thejani" class="profile-img">
    {% else %}
    <div class="profile-placeholder">photo</div>
    {% endif %}
  </div>
  <div class="about-text">
    <h2>Biyanka Thejani</h2>
    <p>
      QA engineer with experience in manual and automated testing of web
      and mobile applications. Skilled in designing test strategies,
      writing test cases, and building automation frameworks to ensure
      software quality across the delivery pipeline.
    </p>
    <p>
      Passionate about test-driven development, continuous integration,
      and exploring tools that improve testing efficiency and reliability.
    </p>
    <div class="about-links">
      <a href="https://github.com/{{ site.github_username }}">github</a>
      <a href="mailto:{{ site.github_username }}@gmail.com">email</a>
      <a href="{{ '/resume' | relative_url }}">resume</a>
    </div>
  </div>
</div>

<hr>

<h2>Recent Posts</h2>

{% for post in site.posts limit:3 %}
<div class="post-entry">
  <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
  <p class="post-date">{{ post.date | date: "%Y-%m-%d" }}</p>
  {% if post.description %}<p class="post-desc">{{ post.description }}</p>{% endif %}
</div>
{% else %}
<p>No posts yet.</p>
{% endfor %}

{% if site.posts.size > 3 %}
<p><a href="{{ '/blog' | relative_url }}">all posts &rarr;</a></p>
{% endif %}
