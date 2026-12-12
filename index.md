---
layout: default
title: "Nidal Benyakhelf | محمد نضال بن يخلف"
description: "مطور ,سينما و التأليف."
---

<style>
  :root {
    --duo-green: #58cc02; --duo-green-dark: #46a302;
    --duo-blue: #1cb0f6; --duo-blue-dark: #1899d6;
    --duo-pink: #ff4b4b; --duo-pink-dark: #ea2b2b;
    --duo-orange: #ff9600; --duo-orange-dark: #e07f00;
    --duo-purple: #ce82ff; --duo-purple-dark: #a568cc;
    --text-main: #3c3c3c;
  }
  
  .container { max-width: 600px; margin: 0 auto; padding: 20px; }
  
  .projects-grid { 
    display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; margin-top: 20px; 
  }
  
  .project-card {
    display: flex; flex-direction: column; justify-content: center; align-items: center;
    padding: 24px 16px; border-radius: 16px; text-decoration: none;
    font-weight: 800; font-size: 18px; text-align: center; color: white;
    transition: transform 0.1s; cursor: pointer; min-height: 140px;
    border-bottom-width: 5px; border-bottom-style: solid;
  }
  
  .project-card:active { transform: translateY(5px); border-bottom-width: 0; margin-bottom: 5px; }
  
  .c-green { background: var(--duo-green); border-color: var(--duo-green-dark); }
  .c-blue { background: var(--duo-blue); border-color: var(--duo-blue-dark); }
  .c-pink { background: var(--duo-pink); border-color: var(--duo-pink-dark); }
  .c-orange { background: var(--duo-orange); border-color: var(--duo-orange-dark); }
  .c-purple { background: var(--duo-purple); border-color: var(--duo-purple-dark); }
  
  h2.section-title { font-size: 22px; font-weight: 800; margin-bottom: 10px; display: flex; align-items: center; gap: 8px; }
  .icon-sm { width: 24px; height: 24px; fill: currentColor; }
</style>

<div class="container">
  
  <h2 class="section-title">
    <svg class="icon-sm" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>
    مشاريعي الحالية
  </h2>
  
  <div class="projects-grid">
    <!-- Nuru -->
    <a href="https://github.com/nidalbenyakhelf/nuru-vscode" target="_blank" class="project-card c-blue">
      <div>Nuru Lang</div>
      <div style="font-size:12px; opacity:0.9; font-weight:600; margin-top:4px;">أدوات اللغة السواحيلية</div>
    </a>

    <!-- فيلم وثائقي -->
    <div class="project-card c-pink">
      <div>فيلم وثائقي</div>
      <div style="font-size:12px; opacity:0.9; font-weight:600; margin-top:4px;">عمل سينمائي مستقل</div>
    </div>

    <!-- إذاعة المدية -->
    <div class="project-card c-orange">
      <div>إذاعة المدية</div>
      <div style="font-size:12px; opacity:0.9; font-weight:600; margin-top:4px;">برنامج رواد</div>
    </div>

    <!-- مشروع قادم -->
    <div class="project-card c-purple">
      <div>مشروع قادم</div>
      <div style="font-size:12px; opacity:0.9; font-weight:600; margin-top:4px;">قريباً...</div>
    </div>
  </div>

</div>
