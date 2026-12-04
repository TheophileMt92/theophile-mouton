---
layout: page
title: Products
permalink: /products/
hide_description: true
description: >
  Products built and run by Théophile Mouton, including Cuban Salsa Festivals: the guide that lets dancers find, compare and book Cuban salsa festivals worldwide in one place.
---

<style>
.pr { max-width: 1100px; margin: 0 auto; color: #404040; }
.pr-lede { font-size: 1.05rem; line-height: 1.6; margin: 0 0 2rem; }
.pr-card { border: 1px solid #dfe5e9; border-radius: 4px; background: #fff; padding: 1.5rem 1.5rem 1.7rem; margin-bottom: 2rem; }
.pr-meta { font-size: .78rem; text-transform: uppercase; letter-spacing: .05em; color: #c9851f; margin: 0 0 .35rem; }
.pr-card h2 { margin: 0 0 .5rem; font-size: 1.55rem; color: #171717; font-family: -apple-system, system-ui, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif; font-weight: 700; letter-spacing: -.01em; border: 0; padding: 0; }
.pr-tag { font-size: 1.02rem; line-height: 1.6; margin: 0 0 1rem; color: #525252; }
.pr-shot { margin: 0 0 1.4rem; }
.pr-shot img { display: block; width: 100%; height: auto; border: 1px solid #d5dde2; border-radius: 6px; box-shadow: 0 6px 20px rgba(25,55,71,.12); }
.pr-shot figcaption { font-size: .8rem; color: #737373; margin-top: .5rem; }
.pr-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1.8rem; align-items: center; margin: 2rem 0; }
.pr-row.flip > :first-child { order: 2; }
.pr-row .pr-shot { margin: 0; }
.pr h3 { margin: 0 0 .5rem; font-size: 1.05rem; color: #171717; font-family: -apple-system, system-ui, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif; font-weight: 700; }
.pr strong { color: #171717; }
.pr li::marker { color: #e9a23b; }
.pr p, .pr li { font-size: .95rem; line-height: 1.6; }
.pr p { margin: 0 0 .8rem; }
.pr ul { margin: 0 0 .8rem; padding-left: 1.1rem; }
.pr-why { border-left: 4px solid #e9a23b; background: #fdf6ea; padding: 1rem 1.2rem; margin: 0 0 2rem; font-size: 1rem; line-height: 1.6; }
.pr-cols { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.2rem; margin-top: 2.2rem; }
.pr-col { background: #fafafa; border: 1px solid #ececec; border-top: 3px solid #e9a23b; border-radius: 4px; padding: 1.1rem 1.2rem; }
.pr-col h3 { text-transform: uppercase; letter-spacing: .05em; font-size: .9rem; margin-bottom: .7rem; }
.pr-col ul { padding-left: 1rem; margin: 0; }
.pr-col li { font-size: .9rem; margin-bottom: .35rem; }
.pr-chips { display: flex; flex-wrap: wrap; gap: .35rem; margin-top: .6rem; }
.pr-chips span { font-size: .75rem; background: #fff; color: #404040; border: 1px solid #d4d4d4; border-radius: 999px; padding: .15rem .6rem; }
.pr-btn { display: inline-block; background: linear-gradient(#f3b85a, #e9a23b 55%, #dc932c); color: #171717 !important; font-weight: 600; padding: .5rem 1.1rem; border-radius: 3px; font-size: .9rem; text-decoration: none !important; margin: 0 0 1.4rem; }
.pr-btn:hover { filter: brightness(1.05); }
.pr-cta { border-left: 4px solid #e9a23b; background: #fdf6ea; padding: .9rem 1.1rem; font-size: .97rem; line-height: 1.55; margin: 0 0 1.6rem; color: #404040; }
.pr-cta a { color: #171717; text-decoration-color: #e9a23b; }
.pr-desktop { margin: 0 0 2rem; }
.pr-points { list-style: none; padding: 0 !important; margin: .3rem 0 1.2rem !important; }
.pr-points li { padding-left: 1.1rem; position: relative; margin-bottom: .3rem; }
.pr-points li::before { content: ""; position: absolute; left: 0; top: .62em; width: 7px; height: 7px; border-radius: 50%; background: #e9a23b; }
.pr-trio { display: flex; gap: 1rem; align-items: flex-start; }
.pr-trio .pr-shot { margin: 0; min-width: 0; text-align: center; }
@media (max-width: 860px) { .pr-trio { flex-direction: column; } .pr-trio .pr-shot { flex: none !important; } }
.pr-points li { cursor: pointer; border-radius: 3px; transition: background .2s; }
.pr-points li.on { background: #fdf6ea; }
.pr-slider { position: relative; border: 1px solid #d5dde2; border-radius: 6px; box-shadow: 0 6px 20px rgba(0,0,0,.10); overflow: hidden; background: #fafafa; }
.pr-track { display: flex; transition: transform .45s ease; }
.pr-slide { flex: 0 0 100%; aspect-ratio: 16 / 10; display: flex; align-items: center; justify-content: center; background: #fafafa; }
.pr-slide img { max-width: 100%; max-height: 100%; object-fit: contain; display: block; }
.pr-nav { position: absolute; top: 50%; transform: translateY(-50%); width: 38px; height: 38px; border-radius: 50%; border: 0; background: rgba(16,19,26,.78); color: #fff; font-size: 1.6rem; line-height: 1; cursor: pointer; padding: 0 0 3px; }
.pr-nav:hover { background: #10131a; }
.pr-nav.prev { left: 10px; } .pr-nav.next { right: 10px; }
.pr-dots { position: absolute; bottom: 10px; left: 0; right: 0; display: flex; justify-content: center; gap: 7px; }
.pr-dots button { width: 9px; height: 9px; border-radius: 50%; border: 0; padding: 0; background: #d4d4d4; cursor: pointer; }
.pr-dots button.on { background: #e9a23b; }
.pr-mobile { margin: 2.2rem 0 0; }
.pr-phones { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.4rem; max-width: 760px; margin: 1rem auto 0; }
.pr-phone { margin: 0; text-align: center; }
.pr-phone a { display: block; background: #10131a; border-radius: 28px; padding: 10px; box-shadow: 0 8px 24px rgba(0,0,0,.18); }
.pr-phone img { display: block; width: 100%; height: auto; border-radius: 19px; }
.pr-phone figcaption { font-size: .8rem; color: #737373; margin-top: .6rem; }
@media (max-width: 860px) { .pr-phones { grid-template-columns: repeat(3, 1fr); gap: .6rem; } .pr-phone a { border-radius: 16px; padding: 5px; } .pr-phone img { border-radius: 11px; } }
@media (max-width: 860px) { .pr-row, .pr-cols { grid-template-columns: 1fr; } .pr-row.flip > :first-child { order: 0; } }
</style>

<div class="pr">

<p class="pr-lede">Alongside client work, I build automated products that sell themselves. Data pipelines keep the content accurate and up to date, Google and social media bring in the audience, and partner links turn visits into revenue, with very little day-to-day work once they are running.</p>

<p class="pr-cta"><strong>Need something similar?</strong> I build fast, multilingual directories, dashboards and data-driven websites for organisations and projects, and I can also join an existing product team to work on data pipelines, search, SEO or growth. <a href="mailto:theophile.mouton92@gmail.com">Get in touch</a>.</p>

<div class="pr-card">
  <p class="pr-meta">Founder, designer and developer &middot; live</p>
  <h2>Cuban Salsa Festivals</h2>
  <p class="pr-tag">A worldwide guide to Cuban salsa festivals, built for dancers who travel: find the right festival, understand what it is really like, and book the whole trip from one page.</p>
  <a class="pr-btn" href="https://cubansalsafestivals.com/">Visit cubansalsafestivals.com</a>

  <figure class="pr-shot"><a class="no-mark-external" href="https://cubansalsafestivals.com/"><img src="/assets/img/products/csf_home_full.jpg" alt="Home page of cubansalsafestivals.com"></a></figure>

  <p class="pr-why"><strong>Why it exists.</strong> Until now, planning a dance trip meant scrolling Instagram and opening dozens of festival pages to piece together dates, line-ups, venues, travel and prices. Cuban Salsa Festivals is the one website that accurately describes what each festival actually offers, and lets people combine travelling with dancing without the hassle: every festival checked, characterised and comparable in one place.</p>

  <div class="pr-desktop">
    <h3>On desktop</h3>
    <ul class="pr-points">
      <li><strong>Themed collections and smart search:</strong> browse Timba, By the beach, Live concerts or Pool parties, or search by destination, venue type, style or activity.</li>
      <li><strong>The whole trip on one page:</strong> tickets (often discounted), flights and stays already filled in.</li>
      <li><strong>Map, filters and three languages:</strong> 150+ upcoming festivals in English, French and Spanish.</li>
    </ul>
    <div class="pr-slider" id="prSlider">
      <div class="pr-track">
        <a class="pr-slide no-mark-external" data-point="0" href="https://cubansalsafestivals.com/"><img src="/assets/img/products/csf_collections.jpg" alt="Home page collections of festivals: Timba, By the beach, With live concerts"></a>
        <a class="pr-slide no-mark-external" data-point="0" href="https://cubansalsafestivals.com/"><img src="/assets/img/products/csf_search.jpg" loading="lazy" alt="Search bar suggesting festival types and festivals for the query beach"></a>
        <a class="pr-slide no-mark-external" data-point="1" href="https://cubansalsafestivals.com/festivals/guaguancofestival/"><img src="/assets/img/products/csf_guaguanco_page.jpg" alt="Guaguancó Festival page with discounted ticket, Skyscanner flight and Booking.com accommodation buttons" loading="lazy"></a>
        <a class="pr-slide no-mark-external" data-point="2" href="https://cubansalsafestivals.com/festivals/"><img src="/assets/img/products/csf_explore_list.jpg" alt="Festival list page with filters, world map and upcoming festivals" loading="lazy"></a>
      </div>
      <button class="pr-nav prev" type="button" aria-label="Previous screenshot">&#8249;</button>
      <button class="pr-nav next" type="button" aria-label="Next screenshot">&#8250;</button>
      <div class="pr-dots"><button type="button" aria-label="Themed collections"></button><button type="button" aria-label="Smart search"></button><button type="button" aria-label="Festival page"></button><button type="button" aria-label="Filters and map"></button></div>
    </div>
  </div>

  <div class="pr-mobile">
    <h3>Designed for mobile too</h3>
    <p>Most dancers discover festivals on their phone, so every page is built mobile-first: the same search, festival pages and booking links, laid out for one hand.</p>
    <div class="pr-phones">
      <figure class="pr-phone"><a class="no-mark-external" href="https://cubansalsafestivals.com/"><img src="/assets/img/products/csf_m_home.jpg" alt="Cuban Salsa Festivals home page on a phone" loading="lazy"></a><figcaption>Home and search</figcaption></figure>
      <figure class="pr-phone"><a class="no-mark-external" href="https://cubansalsafestivals.com/festivals/guaguancofestival/"><img src="/assets/img/products/csf_m_festival.jpg" alt="Guaguancó Festival booking options on a phone" loading="lazy"></a><figcaption>Tickets, flights and stays</figcaption></figure>
      <figure class="pr-phone"><a class="no-mark-external" href="https://cubansalsafestivals.com/festivals/"><img src="/assets/img/products/csf_m_list.jpg" alt="Festival filters and map on a phone" loading="lazy"></a><figcaption>Filters and map</figcaption></figure>
    </div>
  </div>

  <div class="pr-cols">
    <div class="pr-col">
      <h3>Business model</h3>
      <ul>
        <li>Affiliate partnerships, with everything for the trip on one page: festival passes, flights, accommodation and a dance apparel brand.</li>
        <li>A commission on each booking made through the site.</li>
        <li>Exclusive ticket discounts negotiated with festivals, which bring readers back.</li>
      </ul>
    </div>
    <div class="pr-col">
      <h3>Growth and SEO</h3>
      <ul>
        <li>An SEO strategy built on one page per festival, country and style in three languages, targeting the searches dancers actually type.</li>
        <li>Partnerships with festival organisers and international artists.</li>
        <li>Backlinks from festival and artist websites, plus Instagram and a newsletter.</li>
      </ul>
    </div>
    <div class="pr-col">
      <h3>How it's built</h3>
      <ul>
        <li>A spreadsheet-to-Python data pipeline that validates every entry before it goes live.</li>
        <li>Code versioned on GitHub, with a GitHub Actions job that rebuilds the site every night, so past festivals drop off and dates stay current automatically.</li>
        <li>A fast static site served worldwide by Cloudflare.</li>
      </ul>
      <div class="pr-chips"><span>Astro</span><span>Tailwind CSS</span><span>MapLibre</span><span>Python</span><span>GitHub Actions</span><span>Cloudflare</span><span>i18n</span><span>SEO</span></div>
    </div>
  </div>
</div>



</div>

<script>
(function () {
  var root = document.getElementById('prSlider'); if (!root) return;
  var track = root.querySelector('.pr-track'), dots = root.querySelectorAll('.pr-dots button');
  var points = document.querySelectorAll('.pr-points li'), slides = root.querySelectorAll('.pr-slide'), n = dots.length, i = 0, timer;
  function go(k) {
    i = (k + n) % n; track.style.transform = 'translateX(' + (-100 * i) + '%)';
    dots.forEach(function (d, j) { d.classList.toggle('on', j === i); });
    var pt = +slides[i].getAttribute('data-point');
    points.forEach(function (p, j) { p.classList.toggle('on', j === pt); });
  }
  function restart() { clearInterval(timer); timer = setInterval(function () { go(i + 1); }, 5000); }
  root.querySelector('.prev').addEventListener('click', function () { go(i - 1); restart(); });
  root.querySelector('.next').addEventListener('click', function () { go(i + 1); restart(); });
  dots.forEach(function (d, j) { d.addEventListener('click', function () { go(j); restart(); }); });
  points.forEach(function (p, j) { p.addEventListener('click', function () { for (var k = 0; k < n; k++) { if (+slides[k].getAttribute('data-point') === j) { go(k); break; } } restart(); }); });
  root.addEventListener('mouseenter', function () { clearInterval(timer); });
  root.addEventListener('mouseleave', restart);
  var x0 = null;
  root.addEventListener('touchstart', function (e) { x0 = e.touches[0].clientX; }, { passive: true });
  root.addEventListener('touchend', function (e) { if (x0 === null) return; var dx = e.changedTouches[0].clientX - x0; if (Math.abs(dx) > 40) { go(i + (dx < 0 ? 1 : -1)); restart(); } x0 = null; });
  go(0); restart();
})();
</script>
