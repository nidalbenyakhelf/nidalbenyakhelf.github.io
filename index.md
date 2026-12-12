---
layout: default
title: "Nidal Benyakhelf | محمد نضال بنيخلف"
description: "مطور برمجيات وصانع أفلام وثائقية."
---

<style>
  /* === Duolingo Style System === */
  :root {
    --duo-green: #58cc02; --duo-green-dark: #46a302;
    --duo-blue: #1cb0f6; --duo-blue-dark: #1899d6;
    --duo-pink: #ff4b4b; --duo-pink-dark: #ea2b2b;
    --duo-orange: #ff9600; --duo-orange-dark: #e07f00;
    --duo-purple: #ce82ff; --duo-purple-dark: #a568cc;
    --duo-gray: #e5e5e5; --duo-gray-dark: #afafaf;
    --text-main: #3c3c3c; --bg-white: #ffffff;
    --border-radius: 16px; --btn-radius: 12px;
  }

  body { font-family: 'Nunito', sans-serif; background-color: #ffffff; color: var(--text-main); margin: 0; }
  
  .container { max-width: 600px; margin: 0 auto; padding: 20px; }
  
  /* شبكة المشاريع الملونة */
  .projects-grid { 
    display: grid; 
    grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); 
    gap: 16px; 
    margin-top: 20px; 
  }
  
  .project-card {
    display: flex; flex-direction: column; justify-content: space-between;
    padding: 20px; border-radius: var(--btn-radius); text-decoration: none;
    font-weight: 800; font-size: 16px; text-align: center; color: white;
    transition: transform 0.1s; cursor: pointer; min-height: 120px;
    border-bottom-width: 4px; border-bottom-style: solid;
  }
  
  .project-card:active { transform: translateY(4px); border-bottom-width: 0; margin-bottom: 4px; }
  
  /* ألوان عشوائية للمشاريع */
  .color-1 { background: var(--duo-green); border-color: var(--duo-green-dark); }
  .color-2 { background: var(--duo-blue); border-color: var(--duo-blue-dark); }
  .color-3 { background: var(--duo-pink); border-color: var(--duo-pink-dark); }
  .color-4 { background: var(--duo-orange); border-color: var(--duo-orange-dark); }
  .color-5 { background: var(--duo-purple); border-color: var(--duo-purple-dark); }
  
  .project-name { margin-bottom: 8px; word-wrap: break-word; }
  .project-desc { font-size: 12px; font-weight: 600; opacity: 0.9; line-height: 1.4; }
  
  h2.section-title { 
    font-size: 22px; font-weight: 800; margin-bottom: 10px; 
    display: flex; align-items: center; gap: 8px; 
  }
  .icon-sm { width: 24px; height: 24px; fill: currentColor; }
</style>

<div class="container">
  
  <h2 class="section-title">
    <svg class="icon-sm" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>
    مشاريعي على GitHub
  </h2>
  
  <div class="projects-grid">
    {% for repo in site.github.public_repositories %}
      {% assign color_index = forloop.index | modulo: 5 %}
      {% if color_index == 0 %}{% assign color_class = "color-5" %}
      {% elsif color_index == 1 %}{% assign color_class = "color-1" %}
      {% elsif color_index == 2 %}{% assign color_class = "color-2" %}
      {% elsif color_index == 3 %}{% assign color_class = "color-3" %}
      {% else %}{% assign color_class = "color-4" %}{% endif %}
      
      <a href="{{ repo.html_url }}" target="_blank" class="project-card {{ color_class }}">
        <div class="project-name">{{ repo.name }}</div>
        <div class="project-desc">{{ repo.description | truncate: 60 }}</div>
      </a>
    {% endfor %}
  </div>

</div>
