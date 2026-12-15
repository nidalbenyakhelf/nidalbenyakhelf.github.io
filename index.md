---
layout: default
title: "Nidal Benyakhelf | بن يخلف محمد نضال"
description: "مصمم."
---

<style>
  :root {
    --duo-green: #58cc02; --duo-green-dark: #46a302;
    --duo-blue: #1cb0f6; --duo-blue-dark: #1899d6;
    --duo-pink: #ff4b4b; --duo-pink-dark: #ea2b2b;
    --duo-orange: #ff9600; --duo-orange-dark: #e07f00;
    --text-main: #3c3c3c;
  }
  .container { max-width: 600px; margin: 0 auto; padding: 0 20px 60px; }
  
  h2.section-title { 
    font-size: 22px; font-weight: 800; margin-bottom: 16px; 
    display: flex; align-items: center; gap: 8px; color: var(--text-main);
  }
  
  .projects-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
  
  .project-card {
    display: flex; flex-direction: column; justify-content: center; align-items: center;
    padding: 24px 16px; border-radius: 16px; text-decoration: none;
    font-weight: 800; font-size: 18px; text-align: center; color: white;
    transition: transform 0.1s, box-shadow 0.1s; cursor: pointer; min-height: 140px;
    border-bottom-width: 5px; border-bottom-style: solid;
  }
  
  /* تأثير الضغط ثلاثي الأبعاد */
  .project-card:active { 
    transform: translateY(5px); 
    border-bottom-width: 0; 
    margin-bottom: 5px; 
  }
  
  .c-green { background: var(--duo-green); border-color: var(--duo-green-dark); }
  .c-blue { background: var(--duo-blue); border-color: var(--duo-blue-dark); }
  .c-pink { background: var(--duo-pink); border-color: var(--duo-pink-dark); }
  .c-orange { background: var(--duo-orange); border-color: var(--duo-orange-dark); }
  
  .sub-text { font-size: 12px; opacity: 0.9; font-weight: 600; margin-top: 6px; }
</style>

<div class="container">
  
  <h2 class="section-title">
    <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>
    ما أعمل عليه الآن
  </h2>
  
  <div class="projects-grid">
    <!-- Nuru (رابط فعلي) -->
    <a href="https://github.com/nidalbenyakhelf/nuru-vscode" target="_blank" class="project-card c-blue">
      <div>Nuru Lang</div>
      <div class="sub-text">أدوات اللغة السواحيلية</div>
    </a>

    <!-- Zig (رابط فعلي للمستودع الرسمي) -->
    <a href="https://github.com/ziglang/zig" target="_blank" class="project-card c-green">
      <div>Zig Language</div>
      <div class="sub-text">برمجة أنظمة آمنة</div>
    </a>

    <!-- Rust (رابط فعلي للمستودع الرسمي) -->
    <a href="https://github.com/rust-lang/rust" target="_blank" class="project-card c-pink">
      <div>Rust Ecosystem</div>
      <div class="sub-text">أداء وأمان عالي</div>
    </a>

    <!-- Mojo (رابط فعلي لمستودع Modular) -->
    <a href="https://github.com/modularml/mojo" target="_blank" class="project-card c-orange">
      <div>Mojo AI</div>
      <div class="sub-text">لغة ذكاء اصطناعي</div>
    </a>
  </div>

</div>
