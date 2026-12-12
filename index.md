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
  
  /* الأزرار والبطاقات ثلاثية الأبعاد */
  .duo-btn, .duo-card {
    display: block; width: 100%; padding: 16px 20px; 
    border-radius: var(--btn-radius); text-decoration: none; 
    font-weight: 800; font-size: 18px; text-align: center;
    transition: transform 0.1s, box-shadow 0.1s; cursor: pointer;
    border-bottom-width: 4px; border-bottom-style: solid;
  }
  
  .duo-btn:active, .duo-card:active { transform: translateY(4px); border-bottom-width: 0; margin-bottom: 4px; }
  
  /* ألوان البطاقات */
  .card-green { background: var(--duo-green); border-color: var(--duo-green-dark); color: white; }
  .card-blue { background: var(--duo-blue); border-color: var(--duo-blue-dark); color: white; }
  .card-pink { background: var(--duo-pink); border-color: var(--duo-pink-dark); color: white; }
  .card-orange { background: var(--duo-orange); border-color: var(--duo-orange-dark); color: white; }
  .card-purple { background: var(--duo-purple); border-color: var(--duo-purple-dark); color: white; }
  .card-gray { background: var(--duo-gray); border-color: var(--duo-gray-dark); color: var(--text-main); }

  /* الشبكة والتخطيط */
  .container { max-width: 600px; margin: 0 auto; padding: 20px; }
  .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-top: 20px; }
  
  /* قسم الهوية */
  .hero-avatar { 
    width: 140px; height: 140px; border-radius: 50%; 
    border: 4px solid var(--duo-gray); margin: 0 auto 20px; display: block; 
  }
  
  /* شارات الشركاء */
  .partner-pill {
    display: inline-block; padding: 8px 16px; background: var(--bg-white);
    border: 2px solid var(--duo-gray); border-radius: 50px; 
    font-weight: 700; font-size: 14px; margin: 4px; color: var(--text-main);
  }

  /* قائمة المهام */
  .todo-item {
    display: flex; align-items: center; gap: 16px; padding: 16px;
    background: var(--bg-white); border: 2px solid var(--duo-gray);
    border-radius: var(--btn-radius); margin-bottom: 12px; font-weight: 700;
  }
  .check-circle {
    width: 32px; height: 32px; border-radius: 50%; border: 2px solid var(--duo-gray);
    display: flex; align-items: center; justify-content: center; flex-shrink: 0;
  }
  .check-circle.active { background: var(--duo-green); border-color: var(--duo-green-dark); }
</style>

<div class="container">
  
  <!-- القسم الأول: الهوية -->
  <div style="text-align: center; margin-bottom: 40px;">
    <img src="https://github.com/nidalbenyakhelf.png?size=256" alt="Avatar" class="hero-avatar">
    <h1 style="font-size: 28px; font-weight: 800; margin-bottom: 10px;">محمد نضال بنيخلف</h1>
    <p style="color: #777; font-size: 18px; line-height: 1.6;">
      مطور برمجيات وصانع أفلام وثائقية.<br>
      أجمع بين التقنية والإبداع لخدمة المجتمع والقيم.
    </p>
  </div>

  <!-- القسم الثاني: أبرز الأعمال (شبكة بطاقات) -->
  <h2 style="font-size: 22px; font-weight: 800; margin-bottom: 10px;">✨ أبرز الأعمال</h2>
  <div class="grid-2">
    <a href="https://github.com/nidalbenyakhelf/wasel" target="_blank" class="duo-btn card-green">
      منصة وصل (Wasel)
    </a>
    <div class="duo-btn card-pink">
      فيلم وثائقي قصير
    </div>
    <a href="https://github.com/nidalbenyakhelf/nuru-vscode" target="_blank" class="duo-btn card-blue">
      لغة Nuru
    </a>
    <div class="duo-btn card-orange">
      إذاعة المدية
    </div>
  </div>

  <!-- القسم الثالث: القيم والشراكات -->
  <div style="margin-top: 40px;">
    <h2 style="font-size: 22px; font-weight: 800; margin-bottom: 10px;">🤝 الشراكات والقيم</h2>
    <div style="display: flex; flex-wrap: wrap;">
      <span class="partner-pill">🕌 المساهمات الدينية</span>
      <span class="partner-pill">🎓 نادي بوليماتيس</span>
      <span class="partner-pill">📻 إذاعة المدية</span>
      <span class="partner-pill">💡 منتدى مدية مواهب</span>
    </div>
    
    <div style="margin-top: 20px; padding: 20px; background: #f7f7f7; border-radius: var(--border-radius); border: 2px solid var(--duo-gray);">
      <h3 style="margin-top: 0; font-size: 18px;">🔄 نقاط التحول</h3>
      <p style="margin-bottom: 0; color: #555;">أشخاص قاموا بفعل محوري غيّر مساري. القائمة ليست ترتيباً للأفضلية، بل توثيق لحظات تحول.</p>
    </div>
  </div>

  <!-- القسم الرابع: الشفافية (قائمة مهام) -->
  <div style="margin-top: 40px; margin-bottom: 60px;">
    <h2 style="font-size: 22px; font-weight: 800; margin-bottom: 10px;">✅ مهامي الحالية</h2>
    
    <div class="todo-item">
      <div class="check-circle"></div>
      <span>إنهاء الفيلم الوثائقي القصير</span>
    </div>
    
    <div class="todo-item">
      <div class="check-circle active">✓</div>
      <span>تحديث منصة Wasel</span>
    </div>
    
    <div class="todo-item" style="opacity: 0.6;">
      <div class="check-circle active" style="background: #ccc; border-color: #aaa;">✓</div>
      <span style="text-decoration: line-through;">التواصل مع إذاعة المدية</span>
    </div>
  </div>

</div>
