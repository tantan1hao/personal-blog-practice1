---
layout: default
title: 首页
---

<section class="hero">
  <h1>张俊豪的个人 Blog</h1>
  <p class="lead">这里记录开源软件开发课程实践、GitHub 使用过程和后续学习笔记。</p>
</section>

<section class="post-list">
  {% for post in site.posts %}
  <article class="post-card">
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <p class="meta">{{ post.date | date: "%Y-%m-%d" }}</p>
    <p>{{ post.excerpt | strip_html | truncate: 100 }}</p>
  </article>
  {% endfor %}
</section>
