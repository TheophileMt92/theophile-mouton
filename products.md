---
layout: page
title: Products
permalink: /products/
hide_description: true
description: >
  Products built and run by Théophile Mouton, including Cuban Salsa Festivals, a multilingual guide to Cuban salsa festivals worldwide built with Astro, MapLibre and a Python data pipeline.
---

<style>
.pr { max-width: 1100px; margin: 0 auto; color: #24323b; }
.pr-lede { font-size: 1.05rem; line-height: 1.6; margin: 0 0 2rem; }
.pr-card { border: 1px solid #dfe5e9; border-radius: 4px; background: #fff; overflow: hidden; margin-bottom: 2rem; }
.pr-hero { display: block; width: 100%; height: auto; border-bottom: 1px solid #dfe5e9; }
.pr-body { padding: 1.4rem 1.5rem 1.6rem; }
.pr-meta { font-size: .78rem; text-transform: uppercase; letter-spacing: .05em; color: #7d8d96; margin: 0 0 .35rem; }
.pr-body h2 { margin: 0 0 .4rem; font-size: 1.5rem; color: #193747; border: 0; padding: 0; }
.pr-tag { font-size: 1.02rem; line-height: 1.55; margin: 0 0 1.2rem; color: #44535c; }
.pr-stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: .8rem; margin: 0 0 1.4rem; }
.pr-stat { background: #f4f7f9; border-radius: 4px; padding: .8rem .9rem; text-align: center; }
.pr-stat b { display: block; font-size: 1.5rem; color: #193747; line-height: 1.1; }
.pr-stat span { font-size: .8rem; color: #5a6a74; }
.pr-cols { display: grid; grid-template-columns: 1.15fr 1fr; gap: 1.6rem; align-items: start; }
.pr-body h3 { margin: 0 0 .5rem; font-size: 1rem; color: #193747; text-transform: uppercase; letter-spacing: .05em; }
.pr-body ul { margin: 0 0 1rem; padding-left: 1.1rem; font-size: .93rem; line-height: 1.6; }
.pr-body p { font-size: .95rem; line-height: 1.6; margin: 0 0 1rem; }
.pr-fig { margin: 0 0 1rem; }
.pr-fig img { width: 100%; border: 1px solid #e6ebee; border-radius: 3px; display: block; }
.pr-fig figcaption { font-size: .8rem; color: #5a6a74; margin-top: .4rem; }
.pr-chips { display: flex; flex-wrap: wrap; gap: .4rem; margin: 0 0 1.2rem; }
.pr-chips span { font-size: .78rem; background: #eef2f4; color: #193747; border-radius: 999px; padding: .2rem .65rem; }
.pr-btn { display: inline-block; background: #193747; color: #fff !important; padding: .5rem 1.1rem; border-radius: 3px; font-size: .9rem; text-decoration: none !important; }
.pr-btn:hover { background: #2a5a74; }
.pr-cta { border-left: 4px solid #193747; background: #f4f7f9; padding: .9rem 1.1rem; font-size: .97rem; line-height: 1.55; }
@media (max-width: 860px) { .pr-cols { grid-template-columns: 1fr; } .pr-stats { grid-template-columns: 1fr 1fr 1fr; } .pr-stat b { font-size: 1.2rem; } }
</style>

<div class="pr">

<p class="pr-lede">Alongside client work, I design, build and run my own data products, from the data model and pipeline to the live site, its content and its growth.</p>

<div class="pr-card">
  <a class="no-mark-external" href="https://cubansalsafestivals.com/"><img class="pr-hero" src="/assets/img/products/csf_home.jpg" alt="Home page of cubansalsafestivals.com: Every Cuban salsa festival worth travelling for"></a>
  <div class="pr-body">
    <p class="pr-meta">Founder, designer and developer &middot; live</p>
    <h2>Cuban Salsa Festivals</h2>
    <p class="pr-tag">The reference guide to Cuban salsa festivals worldwide: when and where they are, what each one is actually like, how to get there, and where to find tickets, flights and places to stay.</p>

    <div class="pr-stats">
      <div class="pr-stat"><b>150+</b><span>upcoming festivals</span></div>
      <div class="pr-stat"><b>40+</b><span>countries</span></div>
      <div class="pr-stat"><b>3</b><span>languages: EN, FR, ES</span></div>
    </div>

    <div class="pr-cols">
      <div>
        <h3>What I built</h3>
        <ul>
          <li><strong>A data pipeline:</strong> every festival edition is a row in a spreadsheet; a Python build script validates it and generates the site's data, so a broken entry fails the build instead of going live.</li>
          <li><strong>A fast static site</strong> with Astro and Tailwind CSS, deployed on Cloudflare Pages.</li>
          <li><strong>An interactive world map</strong> (MapLibre) with clustering, plus filters by month, country, style, venue and activities.</li>
          <li><strong>A page for every festival,</strong> with dates, venue, nearest airport and station, prices, ticket discounts and nearby festivals.</li>
          <li><strong>Three languages</strong> with proper multilingual SEO, a newsletter and saved favourites.</li>
        </ul>
        <p>The focus is accuracy rather than volume: each listing is checked and describes what the festival is really like, not just the organiser's marketing.</p>
      </div>
      <div>
        <figure class="pr-fig"><img src="/assets/img/products/csf_map.jpg" alt="World map of upcoming Cuban salsa festivals with clustered pins"><figcaption>The festival map: upcoming festivals clustered by region.</figcaption></figure>
        <div class="pr-chips"><span>Astro</span><span>Tailwind CSS</span><span>MapLibre</span><span>Python</span><span>Cloudflare Pages</span><span>SEO</span><span>i18n</span></div>
        <a class="pr-btn" href="https://cubansalsafestivals.com/">Visit cubansalsafestivals.com</a>
      </div>
    </div>
  </div>
</div>

<p class="pr-cta"><strong>Need something similar?</strong> I build fast, multilingual directories, dashboards and data-driven websites for organisations and projects. <a href="mailto:theophile.mouton92@gmail.com">Get in touch</a>.</p>

</div>
