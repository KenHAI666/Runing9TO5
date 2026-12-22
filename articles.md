---
layout: default
title: 文章列表｜K叔自媒體經營筆記
description: 這裡整理了 K叔關於自媒體經營、Threads 經營、內容變現與個人品牌的實戰心得。
keywords: 自媒體, 文章, 經營心得, K叔, 內容變現
permalink: /articles/
---

{% assign visible_posts = site.posts | where_exp: "entry", "entry.redirect_to == nil" %}

<section class="card-section article-index">
  
  <h1 style="text-align: center; color: #3B5B7A; margin-bottom: 30px;">📚 K叔的數位筆記本</h1>
  {% include guides.html %}

  <div id="article-tools" hidden>
    <div class="article-search" role="search">
      <label for="article-query">搜尋文章標題、摘要和標籤</label>
      <input id="article-query" type="search" placeholder="例如：互追、AI、詢問" autocomplete="off" maxlength="80">
      <button type="button" id="article-reset">清除搜尋與分類</button>
      <span id="article-count" role="status"></span>
    </div>
  <div id="category-menu" style="margin: 30px 0; text-align: center;">
    <strong style="margin-right:10px; color: #3B5B7A;">篩選主題：</strong>
    <button type="button" data-filter="all" aria-pressed="true" class="category-btn active">全部文章</button>
    {% assign categories = visible_posts | map: 'categories' | join: ',' | split: ',' | uniq %}
    {% for category in categories %}
      {% if category != "" %}
      <button type="button" data-filter="{{ category | strip | escape }}" aria-pressed="false" class="category-btn">
        {% assign category_name = category | strip %}
        {% case category_name %}
          {% when "content-strategy" %}自媒體策略
          {% when "personal-growth" %}個人成長
          {% when "side-hustle" %}副業斜槓
          {% else %}{{ category_name }}
        {% endcase %}
      </button>
      {% endif %}
    {% endfor %}
  </div>


  </div>
  {% assign pinned_posts = visible_posts | where: "pinned", true | sort: "date" | reverse %}
  {% for post in pinned_posts %}
  <article class="card-section-1 article-card" data-keywords="{{ post.tags | join: ' ' | escape }} {{ post.description | escape }}" data-category="{{ post.categories | join: ',' | escape }}" style="border-left: 5px solid #C48E64; margin-bottom: 20px;">
    <p style="margin: 0 0 10px; color: #C48E64; font-weight: 600;">置頂文章</p>
    <h2 style="margin: 0 0 15px; font-size: 1.4em;">
      <a href="{{ post.url | relative_url }}" style="text-decoration: none; color: #3B5B7A;">{{ post.title }}</a>
    </h2>
    <p style="color: #555; line-height: 1.6;">{{ post.description | escape }}</p>
    <a href="{{ post.url | relative_url }}" class="btn-external">閱讀文章</a>
  </article>
  {% endfor %}

  <div id="article-offer" class="card-section-1" style="border-left: 5px solid #C48E64; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 15px;">
    <div>
      <h2 style="margin: 0 0 10px 0; color: #C48E64; font-size: 1.5em;">📄 免費領取《自媒體變現三大核心心法》</h2>
      <p style="margin: 0; color: #555;">先自己看看卡在哪。<br>免費 PDF＋歡迎信＋8 天內容經營序列信，每天看一個問題就好。</p>
    </div>
    <a href="/free" class="btn-external" style="background-color: #C48E64; border-color: #C48E64; margin-top:0;">免費領取 →</a>
  </div>


  <div id="articles-list">
    {% assign regular_posts = visible_posts | sort: "date" | reverse %}
    {% for post in regular_posts %}
    {% unless post.pinned %}
    
    <div class="card-section-1 article-card" 
         data-keywords="{{ post.tags | join: ' ' | escape }} {{ post.description | escape }}" data-category="{{ post.categories | join: ',' | escape }}"
         onclick="window.location.href='{{ post.url | relative_url }}';"
         style="cursor: pointer; margin-bottom: 20px; transition: all 0.3s;">
         
      <h2 style="margin-top:0; font-size: 1.4em;">
        <a href="{{ post.url | relative_url }}" style="text-decoration:none; color:#3B5B7A;">
          {{ post.title }}
        </a>
      </h2>
      
      <p style="color:#555; line-height:1.6; margin: 15px 0;">
        {{ post.content | strip_html | truncate: 80 }}
      </p>
      
      <div style="border-top: 1px dashed #ddd; padding-top: 10px; margin-top: 15px; display: flex; justify-content: space-between; align-items: center; color:#888; font-size: 0.9em;">
        <span>🏷️
          {% for category in post.categories %}
            {% case category %}
              {% when "content-strategy" %}自媒體策略
              {% when "personal-growth" %}個人成長
              {% when "side-hustle" %}副業斜槓
              {% else %}{{ category }}
            {% endcase %}{% unless forloop.last %}, {% endunless %}
          {% endfor %}
        </span>
        <span>📅 {{ post.date | date: "%Y-%m-%d" }}</span>
      </div>
      
    </div>
    {% endunless %}
    {% endfor %}
  </div>

  <script>
    (() => {
      const tools = document.getElementById('article-tools');
      const query = document.getElementById('article-query');
      const buttons = [...tools.querySelectorAll('[data-filter]')];
      const normalize = s => s.normalize('NFKC').toLowerCase().trim();
      const entries = [...document.querySelectorAll('.article-card')].map(card => ({
        card, text: normalize(card.textContent + ' ' + card.dataset.keywords),
        categories: card.dataset.category.split(',').map(s => s.trim())
      }));
      let category = 'all';
      function update() {
        const words = normalize(query.value).split(/\s+/).filter(Boolean);
        let count = 0;
        for (const item of entries) {
          const show = (category === 'all' || item.categories.includes(category)) &&
            words.every(word => item.text.includes(word));
          item.card.style.display = show ? '' : 'none';
          if (show) count++;
        }
        buttons.forEach(btn => {
          const active = btn.dataset.filter === category;
          btn.classList.toggle('active', active);
          btn.setAttribute('aria-pressed', String(active));
        });
        document.getElementById('article-offer').style.display = words.length || category !== 'all' ? 'none' : 'flex';
        document.getElementById('article-count').textContent = count ? '找到 ' + count + ' 篇' : '沒有符合的文章，請減少關鍵字或清除分類。';
      }
      buttons.forEach(btn => btn.onclick = () => { category = btn.dataset.filter; update(); });
      query.oninput = update;
      document.getElementById('article-reset').onclick = () => {
        query.value = '';
        category = 'all';
        update();
        query.focus();
      };
      update();
      tools.hidden = false;
    })();
  </script>
</section>
