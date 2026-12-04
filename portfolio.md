---
layout: page
title: Portfolio
permalink: /portfolio/
hide_description: true
description: >
  Portfolio of Théophile Mouton: Shiny dashboards and web apps, Quarto reports, geospatial and fishing-effort analyses, and research on shark and ray conservation.
---

<style>
.pf { max-width: 1100px; margin: 0 auto; }
.pf-lede { font-size: 1.05rem; line-height: 1.6; margin: 0 0 1.2rem; }
.pf-avail { border-left: 4px solid #193747; background: #f4f7f9; padding: 0.9rem 1.1rem; margin: 0 0 2.4rem; font-size: 0.97rem; line-height: 1.55; }
.pf-avail strong { color: #193747; }
.pf-btn { display: inline-block; margin-top: .75rem; background: #193747; color: #fff !important; padding: .45rem 1.05rem; border-radius: 3px; font-size: .88rem; line-height: 1.3; text-decoration: none !important; }
.pf-btn:hover { background: #2a5a74; color: #fff !important; }
.pf h2.pf-sec { margin: 2.8rem 0 0.3rem; font-size: 1.45rem; color: #193747; border-bottom: 2px solid #193747; padding-bottom: 0.35rem; }
.pf .pf-sub { margin: 0 0 1.4rem; font-size: 0.95rem; color: #5a6a74; }
.pf h3.pf-grp { margin: 2.2rem 0 1rem; font-size: 1rem; color: #193747; text-transform: uppercase; letter-spacing: 0.06em; }
.pf-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 1.6rem; }
.pf-card { border: 1px solid #dfe5e9; border-radius: 4px; overflow: hidden; background: #fff; display: flex; flex-direction: column; transition: box-shadow .2s ease, transform .2s ease; }
.pf-card:hover { box-shadow: 0 6px 18px rgba(25,55,71,.13); transform: translateY(-2px); }
.pf-thumb { width: 100%; aspect-ratio: 16/10; object-fit: cover; object-position: center; background: #eef2f4; display: block; }
.pf-body { padding: 0.9rem 1rem 1.1rem; flex: 1; display: flex; flex-direction: column; }
.pf-body h4 { margin: 0 0 .45rem; font-size: 1.02rem; line-height: 1.3; color: #193747; }
.pf-body p { margin: 0 0 .8rem; font-size: .9rem; line-height: 1.5; color: #44535c; flex: 1; }
.pf-meta { font-size: .78rem; text-transform: uppercase; letter-spacing: .05em; color: #7d8d96; margin: 0 0 .4rem; }
.pf-links a { font-size: .85rem; margin-right: .85rem; white-space: nowrap; }
@media (max-width: 760px) { .pf-grid { grid-template-columns: 1fr; } }

.pf-paper { display: grid; grid-template-columns: 320px 1fr; gap: 1.4rem; align-items: start; border: 1px solid #dfe5e9; border-radius: 4px; padding: 1.2rem; margin-bottom: 1.4rem; background: #fff; }
.pf-paper.noimg { grid-template-columns: 1fr; }
.pf-paper.narrow { grid-template-columns: 215px 1fr; }
.pf-paper.wide { grid-template-columns: 430px 1fr; }
.pf-paper img { width: 100%; border: 1px solid #e6ebee; border-radius: 3px; display: block; background: #f7f9fa; }
.pf-figs img + img { margin-top: .7rem; }
.pf-figs.row { display: grid; grid-template-columns: 1fr 1fr; gap: .7rem; align-items: start; }
.pf-figs.row img + img { margin-top: 0; }
.pf-figs img.pf-half { width: 55%; margin-left: auto; margin-right: auto; }
.pf-figs img.pf-mid { width: 64%; margin-left: auto; margin-right: auto; }
.pf-paper h4 { margin: 0 0 .4rem; font-size: 1.06rem; line-height: 1.35; color: #193747; }
.pf-cite { font-size: .85rem; color: #6b7a83; margin: 0 0 .7rem; }
.pf-cite em { color: #44535c; }
.pf-paper p.pf-note { font-size: .92rem; line-height: 1.55; color: #44535c; margin: 0 0 .8rem; }
.pf-reports { font-size: .92rem; line-height: 1.7; color: #44535c; }
@media (max-width: 760px) { .pf-paper, .pf-paper.narrow, .pf-paper.wide { grid-template-columns: 1fr; } }
.pf-nav-slot { margin: 0 0 1.2rem; }
.pf-nav { box-sizing: border-box; display: flex; flex-wrap: wrap; align-items: center; gap: .45rem; background: #193747; border-radius: 999px; padding: .4rem .45rem .4rem 1rem; box-shadow: 0 4px 14px rgba(25,55,71,.18); z-index: 60; }
.pf-nav.is-fixed { position: fixed; top: 10px; box-shadow: 0 8px 22px rgba(25,55,71,.30); }
.pf-nav-label { color: #9cb7c9; font-size: .74rem; letter-spacing: .08em; text-transform: uppercase; margin-right: .2rem; }
.pf-nav a { color: #fff; text-decoration: none; font-size: .9rem; font-weight: 600; padding: .38rem .9rem; border-radius: 999px; white-space: nowrap; transition: background .2s, color .2s; }
.pf-nav a b { display: inline-block; min-width: 1.4rem; margin-left: .35rem; padding: 0 .35rem; border-radius: 999px; background: rgba(255,255,255,.16); font-size: .74rem; text-align: center; }
.pf-nav a:hover { background: rgba(255,255,255,.12); }
.pf-nav a.is-active { background: #fff; color: #193747; }
.pf-nav a.is-active b { background: #e4ecf0; }
.pf [id] { scroll-margin-top: 5rem; }
.pf .pf-hide { display: none !important; }
.pf-more { display: block; margin: .2rem auto 0; background: #fff; color: #193747; border: 1px solid #193747; border-radius: 999px; padding: .45rem 1.2rem; font: inherit; font-size: .88rem; cursor: pointer; }
.pf-more:hover { background: #f4f7f9; }
@media (max-width: 760px) { .pf-nav { flex-wrap: nowrap; overflow-x: auto; -webkit-overflow-scrolling: touch; border-radius: 12px; } .pf-nav-label { display: none; } }
.pf-feature { display: grid; grid-template-columns: 300px 1fr; gap: 1.5rem; align-items: start; border: 1px solid #c9d5dc; border-left: 4px solid #193747; border-radius: 4px; background: #fff; padding: 1.2rem; margin: 0 0 1.6rem; }
.pf-feature > img { width: 100%; align-self: start; border-radius: 4px; display: block; }
.pf-feature .pf-meta { margin: 0 0 .3rem; font-size: .76rem; letter-spacing: .06em; text-transform: uppercase; color: #5a6a74; }
.pf-feature h4 { margin: 0 0 .55rem; font-size: 1.18rem; line-height: 1.3; color: #193747; }
.pf-feature p { margin: 0 0 .7rem; font-size: .95rem; line-height: 1.6; }
.pf-feature .pf-shots { grid-column: 1 / -1; display: grid; grid-template-columns: 1fr 1fr; gap: .8rem; margin: 0; }
.pf-feature .pf-shots img { width: 100%; border: 1px solid #e6ebee; border-radius: 3px; display: block; }
@media (max-width: 760px) { .pf-feature { grid-template-columns: 1fr; } .pf-feature > img { max-width: 360px; margin: 0 auto; } }
</style>

<div class="pf" markdown="0">

<p class="pf-lede">I build what other people use to make sense of data: reporting systems, interactive applications, and analyses that turn large environmental datasets into something a non-specialist can read and act on. Mostly in R, Python and Quarto, mostly about the ocean.</p>

<div class="pf-avail"><strong>Available now.</strong> I'm looking for data scientist, data analyst or data visualisation roles, remote or hybrid from Montpellier or Barcelona, and I take on freelance data science and data visualisation work through DataSphere Analytics.<br><a class="pf-btn" href="mailto:theophile.mouton92@gmail.com?subject=Enquiry%20via%20theophile-mouton.com">Email me</a></div>

<div class="pf-nav-slot"><nav class="pf-nav" aria-label="Portfolio sections">
  <span class="pf-nav-label">Jump to</span>
  <a href="#tools" data-sec="tools">Tools and systems <b>7</b></a>
  <a href="#analysis" data-sec="analysis">Analysis <b>7</b></a>
  <a href="#research" data-sec="research">Research <b>13</b></a>
</nav></div>

<h2 class="pf-sec" id="tools">Tools and systems</h2>
<p class="pf-sub">Built for other people to use.</p>
<div class="pf-feature">
  <img src="/assets/img/portfolio/gfw_datalab_cards.gif" alt="Animated cards: from a shared Google Drive to a live, reproducible report, via Claude, GitHub and Quarto">
  <div>
    <p class="pf-meta">Project leadership &middot; Global Fishing Watch Mediterranean Data Lab, Rome, October 2026</p>
    <h4>From a shared Drive to a live, reproducible report</h4>
    <p>Project leader for a working group of ten scientists linking climate, the marine environment and trawling effort in the Mediterranean. Over three days I coordinated and facilitated the group, shared good practice in reproducible analysis, contributed to the science, and gave the workshop's closing presentation.</p>
    <p>Behind it, a pipeline kept the work organised while it happened: scripts and data curated with AI assistance, every change versioned in one GitHub repository, a live Quarto report the whole group followed, and Quarto slides that updated themselves from it.</p>
    <p class="pf-links"><a href="https://theophilemt92.github.io/gfw-med-data-lab/climate-env-ais/Quarto_report_CLIMATE-ENV-AIS.html">Live report</a> <a href="https://theophilemt92.github.io/gfw-med-data-lab/climate-env-ais/Quarto_slides_CLIMATE-ENV-AIS.html">Slides</a> <a href="https://github.com/TheophileMt92/gfw-med-data-lab/tree/main/climate-env-ais">Code</a> <a href="https://www.linkedin.com/feed/update/urn:li:activity:7523353061461835776/">LinkedIn post</a></p>
  </div>
  <div class="pf-shots">
    <img src="/assets/img/portfolio/gfw_datalab_how_we_worked.png" alt="Slide: how we worked, from working group to published report">
    <img src="/assets/img/portfolio/gfw_datalab_study.png" alt="Slide: the study in one picture, climate, red mullet and trawling">
  </div>
</div>

<div class="pf-grid">
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_quarto_map.png" alt="Reproducible reporting with Quarto: Leaflet map of marine protected areas from the demonstration report"><div class="pf-body"><p class="pf-meta">System &middot; DataSphere Analytics</p><h4>Reproducible reporting with Quarto</h4><p>The report template I build for research groups and public agencies. A single .qmd file produces a self-contained HTML report with a custom visual identity, a filterable plotly chart, a leaflet map with switchable basemaps and grouped layers, and a sortable reactable table with in-cell bars. No Bootstrap theme, nothing to install.</p><p class="pf-links"><a href="https://theophilemt92.github.io/quarto-report-template/">Live report</a> <a href="https://github.com/TheophileMt92/quarto-report-template">Repo</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_gfw_seasonality.png" alt="Fishing fleet seasonality"><div class="pf-body"><p class="pf-meta">Application &middot; Global Fishing Watch data</p><h4>Fishing fleet seasonality</h4><p>An interactive look at when national fleets fish, and where. Pick an FAO major fishing area and a set of flag states: the chart gives weekly or cumulative fishing hours per fleet across 2020, with the legend ordered by each fleet&rsquo;s peak week, and the map shows where that effort falls month by month.</p><p class="pf-links"><a href="https://theophile-mouton.shinyapps.io/gfw-seasonality/">Open the app</a> <a href="https://github.com/TheophileMt92/gfw-seasonality">Repo</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_vanuatu.png" alt="Disaster damage and response estimation"><div class="pf-body"><p class="pf-meta">Consultancy &middot; Government of Vanuatu</p><h4>Disaster damage and response estimation</h4><p>An automated pipeline turning a cyclone scenario into a costed, sector-by-sector damage and response assessment for every area council in the country. Built in R and Quarto with Yan Holtz. Every figure in the public demonstration is simulated.</p><p class="pf-links"><a href="https://theophilemt92.github.io/vanuatu-disaster-report-demo/">Live demo</a> <a href="https://github.com/TheophileMt92/vanuatu-disaster-report-demo">Repo</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_fins_taxonomy.png" alt="Taxonomic composition of the FINS dataset: occurrences by taxonomic rank, and by superorder and order of sharks, rays and skates"><div class="pf-body"><p class="pf-meta">Application &middot; University of Zurich</p><h4>FINS Explorer: the fossil record of sharks and rays</h4><p>A Shiny application built around the Fossil Neoselachian dataset, a curated global compilation of 30,066 fossil shark, ray and skate occurrences from 5,985 collections and 2,345 publications, spanning the Cretaceous to today. Occurrences, collections and references are browsable as linked tables, filterable by epoch, period, continent, palaeo-ocean and curation status, mapped in present-day or palaeo-coordinates, and extendable: new Paleobiology Database downloads can be uploaded, previewed and appended under the same curation rules. The figure, from the dataset paper, shows its taxonomic composition: occurrences by identification rank, and split between sharks and batoids and across their orders.</p><p class="pf-links"><a href="https://doi.org/10.1111/geb.70315">Read the paper (Global Ecology and Biogeography, 2026)</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_dateback.png" alt="DateBack, archaeobotany of the date palm"><div class="pf-body"><p class="pf-meta">Consultancy &middot; IRD</p><h4>DateBack: archaeobotany of the date palm</h4><p>An open platform centralising the archaeobotanical record of the date palm, <em>Phoenix dactylifera</em>, used to trace its domestication and spread across West Asia. My work was on the application: the interactive map and its popups, bins and legends, the data visualisation module and its figure captions, a configuration-driven country and region scheme, aggregation of radiocarbon dates to one median age per context, and the inverse distance weighting interpolation of oldest context dates shown here.</p><p class="pf-links"><a href="https://cloudapps.france-bioinformatique.fr/dateback/">Platform</a> <a href="https://doi.org/10.1101/2025.02.21.639487">Preprint</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/Shiny_screenshot.png" alt="Survey visualisation dashboard"><div class="pf-body"><p class="pf-meta">Client work &middot; Citizens for Europe</p><h4>Survey visualisation dashboard</h4><p>A Shiny application that lets researchers build 14 chart types from Germany&rsquo;s largest survey on discrimination: bar, stacked bar, circular bar, upset, bubble, dumbbell and Likert. Every chart is configurable from the interface, covering data and layout, labels and text, styles and colours, and chart-specific settings, and exports as a high-resolution PNG or straight to Google Drive, with matching publication-ready data tables.</p><p class="pf-links"><a href="https://citizensforeurope.org/">Citizens for Europe</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_rgraphgallery.png" alt="Data visualisation tutorials for the R Graph Gallery"><div class="pf-body"><p class="pf-meta">Teaching &middot; The R Graph Gallery</p><h4>Data visualisation tutorials</h4><p>Tutorials written for the R Graph Gallery, each one building a finished, publishable graphic from raw data and explaining the choices along the way: a chord diagram of who speaks about whom across nine seasons of a television series, a Sankey diagram with highlighting, and a Sankey of refugee flows into Europe.</p><p class="pf-links"><a href="https://r-graph-gallery.com/character-interaction-analysis.html">Chord diagram</a> <a href="https://r-graph-gallery.com/web-sankey-diagram-with-highlight.html">Sankey with highlight</a> <a href="https://r-graph-gallery.com/web-sankey-refugees.html">Refugee flows</a></p></div></div>
</div>

<h2 class="pf-sec" id="analysis">Analysis and visual explanation</h2>
<p class="pf-sub">Large datasets turned into a readable answer.</p>
<div class="pf-paper wide"><div class="pf-figs row"><a class="no-mark-external" href="https://theophilemt92.github.io/sport-retail-forecasting/"><img src="/assets/img/portfolio/an_retail_trend.png" alt="Sporting goods stores in France: 20 years of growth, then a plateau"></a><a class="no-mark-external" href="https://theophilemt92.github.io/sport-retail-forecasting/"><img src="/assets/img/portfolio/an_retail_seasonal.png" alt="Every year, the same rhythm, but August now beats Christmas"></a></div><div><p class="pf-meta">Demand forecasting &middot; INSEE public data</p><h4>Sporting goods retail in France: 27 years of monthly demand</h4><p class="pf-note">Growth has stalled, from +4.7&nbsp;% a year in 2000-2019 to +0.8&nbsp;% since 2022, and the yearly rhythm is shifting: August is now the biggest month, ahead of Christmas. The report covers stationarity, robust decomposition, anomaly detection and drift, then benchmarks forecasting models from seasonal naive to the Chronos-2 foundation model for a five-year outlook.</p><p class="pf-links"><a href="https://theophilemt92.github.io/sport-retail-forecasting/">Report</a> <a href="https://github.com/TheophileMt92/sport-retail-forecasting">Code</a></p></div></div>
<div class="pf-grid">
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_mpa_oil_slicks.png" alt="Oil slicks and marine protected areas"><div class="pf-body"><p class="pf-meta">SkyTruth Cerulean and the WDPA</p><h4>Oil slicks and marine protected areas</h4><p>Which countries, and which marine protected areas, are exposed to oil. Satellite-detected slicks from SkyTruth&rsquo;s Cerulean platform, Sentinel-1 radar with machine-learning detection for 2023 to 2025, intersected with every marine protected area in the World Database on Protected Areas.</p><p class="pf-links"><a href="https://github.com/TheophileMt92/mpa-oil-slicks">Repo</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_chinese_fleet.png" alt="A year of Chinese fleet effort"><div class="pf-body"><p class="pf-meta">Animation &middot; AIS 2017-2020</p><h4>A year of Chinese fleet effort</h4><p>An animated global map accumulating Chinese-flagged fishing hours per 0.25 degree cell from the first week of January, ending on the full annual footprint. A panel above tracks weekly effort across all waters, one to the side breaks the current week down by FAO major fishing area.</p><p class="pf-links"><a href="https://github.com/TheophileMt92/gfw-chinese-fleet">Repo</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_fishing_effort_beyond_ais.png" alt="Mapping fishing effort beyond AIS"><div class="pf-body"><p class="pf-meta">AIS and Sentinel-1 radar</p><h4>Mapping fishing effort beyond AIS</h4><p>Public monitoring of industrial fishing leans on AIS, and its coverage is uneven: not every vessel carries it, not every vessel keeps it switched on. Radar sees vessels regardless of what they broadcast, but a detection tells you only that something was there. A random forest trained on paired AIS and radar detections converts detections into estimated fishing hours where AIS goes quiet.</p><p class="pf-links"><a href="https://github.com/TheophileMt92/fishing-effort-beyond-ais">Repo</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_fleet_comparison_dec.png" alt="Cumulative 2020 fishing effort of six Mediterranean fleets, with monthly effort below"><div class="pf-body"><p class="pf-meta">Global Fishing Watch, 2020</p><h4>What &ldquo;largest fishing fleet&rdquo; actually means</h4><p>China operates the largest industrial fleet by total hours. Largest changes meaning depending on what you divide by, and dividing by area puts the Mediterranean fleets far above everyone else: Italy applies roughly 3,800 fishing hours to the average 0.5 degree cell it fishes, against about 660 for China across all the world&rsquo;s oceans. The piece is really about which normalisation tells you something.</p><p class="pf-links"><a href="https://github.com/TheophileMt92/gfw-fleet-comparison">Repo</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_us_settlement.png" alt="Two centuries of American settlement"><div class="pf-body"><p class="pf-meta">Animation &middot; HISDAC-US</p><h4>Two centuries of American settlement</h4><p>HISDAC-US records, for every 250 m cell of the conterminous United States, the year its first structure appears in the property record. The dataset is cumulative, so the whole 1810 to 2020 animation comes from one raster layer and a moving threshold rather than from 43 separate rasters.</p><p class="pf-links"><a href="https://github.com/TheophileMt92/us-settlement-age">Repo</a></p></div></div>
<div class="pf-card"><img class="pf-thumb" src="/assets/img/portfolio/new_hawaii_cetaceans_full.png" alt="Cetaceans in the Hawaiian Islands EEZ"><div class="pf-body"><p class="pf-meta">NOAA PIFSC survey data</p><h4>Cetaceans in the Hawaiian Islands EEZ</h4><p>Two analyses of cetacean survey data from the NOAA Pacific Islands Fisheries Science Center, written in R and wrapped as Quarto reports: an animated map of seasonal sighting records, and a density surface model for humpback whales.</p><p class="pf-links"><a href="https://theophilemt92.github.io/hawaii-cetacean-surveys/">Read the reports</a> <a href="https://github.com/TheophileMt92/hawaii-cetacean-surveys">Repo</a></p></div></div>
</div>


<h2 class="pf-sec" id="research">Research</h2>
<p class="pf-sub">Twelve peer-reviewed articles. Full list on <a href="https://scholar.google.com/citations?user=iiZ0klkAAAAJ&hl=en">Google Scholar</a>.</p>
<h3 class="pf-grp" id="first-author">First author</h3>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/pap_sciadv_bivar.png" alt="Fishing effort against conservation priority for functionally unique, specialised and endangered species"><img src="/assets/img/portfolio/pap_sciadv_ses.png" alt="Standardised effect size of no-take protection across shark and ray ranges"></div><div><h4>Global gaps and priorities for shark and ray conservation</h4><p class="pf-cite">Mouton T.L., Silvestro D., Kocáková K., Spitznagel D., Leprieur F., Pimiento C. (2025). <em>bioRxiv</em> 2025.11.28.691085.</p><p class="pf-note">A global prioritisation of 1,192 shark and ray species integrating threat status, functional distinctiveness and evolutionary distinctiveness. Species range overlap with the no-take marine protected area network is compared against null models of random placement, and a reinforcement learning algorithm (CAPTAIN) identifies spatial priorities at a 10% protection budget aligned with Target 3 of the Global Biodiversity Framework.</p><p class="pf-links"><a href="https://www.biorxiv.org/content/10.1101/2025.11.28.691085">Preprint</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/res_mpa_cumulative.jpg" alt="Cumulative number and area of marine protected areas by IUCN category in the Central and South American Pacific, 1940 to 2023"><img src="/assets/img/portfolio/mouton2024_mpa_expansion.png" alt="Marine protected area expansion from 2010 to 2023 as a share of each country&rsquo;s EEZ, no-take against all protected areas"></div><div><h4>Shortfalls in the protection of Important Shark and Ray Areas</h4><p class="pf-cite">Mouton T.L., Gonzalez-Pestana A., Rohner C.A., Charles R., <em>et al.</em> (2025). <em>Marine Policy</em> 171, 106448.</p><p class="pf-note">Led with 45 co-authors from academia, governments and NGOs under Rima Jabado, Chair of the IUCN SSC Shark Specialist Group. Trends in marine protected area expansion across 12 nations of the Central and South American Pacific, the spatial overlap between those areas and Important Shark and Ray Areas, and whether the governance in place actually protects critical habitat. Important Areas overlap all protected areas by 15.6% and no-take areas by 7.3%; 41.8% of the 182 protected areas have no management plan.</p><p class="pf-links"><a href="https://www.sciencedirect.com/science/article/pii/S0308597X24004482">Paper</a> <a href="https://github.com/TheophileMt92/ISRA_R12_MPA_overlaps">Repo</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/Mouton et al. 2022 Biocons.png" alt="Functional spaces of New Zealand cetaceans"><img src="/assets/img/portfolio/res_biocons_maps.png" alt="Maps of cetacean species richness, phylogenetic diversity and evolutionary distinctiveness across New Zealand waters"></div><div><h4>Spatial mismatch in diversity facets and New Zealand's cetacean biodiversity</h4><p class="pf-cite">Mouton T.L., Stephenson F., Torres L.G., Rayment W., Brough T., McLean M., Tonkin J.D., Albouy C., Leprieur F. (2022). <em>Biological Conservation</em> 267, 109484.</p><p class="pf-note">Taxonomic, functional and phylogenetic diversity of cetaceans modelled across New Zealand waters, testing where hotspots of richness and of uniqueness agree and where they do not, and measuring how much individual species contribute to each facet.</p><p class="pf-links"><a href="https://www.sciencedirect.com/science/article/abs/pii/S0006320722000374">Paper</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/Mouton et al. 2022 FD spaces.jpg" alt="Functional spaces of New Zealand river macroinvertebrates"><img src="/assets/img/portfolio/Mouton et al. 2022 Fig. 3.jpg" alt="Population trends, range size change and latitudinal shifts mapped on the taxonomic tree"></div><div><h4>Climate and land-use driven reorganisation of river communities</h4><p class="pf-cite">Mouton T.L., Leprieur F., Floury M., Stephenson F., Verburg P., Tonkin J.D. (2022). <em>Ecography</em> 2022(3), e06148.</p><p class="pf-note">Changes in population size and range shifts across a national macroinvertebrate species pool, related to taxonomy and functional traits. Increases in population and range size were more common than decreases, and species shifted towards higher latitudes by around 50 km per decade, with distinct trait signatures but little taxonomic signal.</p><p class="pf-links"><a href="https://nsojournals.onlinelibrary.wiley.com/doi/10.1111/ecog.06148">Paper</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/Mouton et al. 2020 GCB Fig 1.png" alt="Temporal change in taxonomic and functional beta-diversity"><img class="pf-half" src="/assets/img/portfolio/Mouton et al. 2020 map.png" alt="New Zealand river monitoring sites"></div><div><h4>Taxonomic homogenization but functional differentiation in rivers</h4><p class="pf-cite">Mouton T.L., Tonkin J.D., Stephenson F., Verburg P., Floury M. (2020). <em>Global Change Biology</em> 26(12), 6904-6915.</p><p class="pf-note">Thirty years of New Zealand national monitoring data analysed with hierarchical generalised additive models to test for temporal change in taxonomic and functional beta-diversity. The long-term trend is towards taxonomic homogenization and, at the same time, functional differentiation, mostly climate-driven.</p><p class="pf-links"><a href="https://onlinelibrary.wiley.com/doi/abs/10.1111/gcb.15389">Paper</a> <a href="https://issuu.com/naturevolve/docs/issue_12_naturevolve">NatureVolve</a></p></div></div>
<div class="pf-paper narrow"><div class="pf-figs"><img src="/assets/img/portfolio/Mouton et al. 2018 map.png" alt="Waikato stream survey sites"></div><div><h4>Environmental filtering of stream macrophytes by habitat disturbance</h4><p class="pf-cite">Mouton T.L., Matheson F.E., Stephenson F., Champion P.D., Wadhwa S., Hamer M.P., Catlin A., Riis T. (2019). <em>Science of the Total Environment</em> 659, 1370-1381.</p><p class="pf-note">First paper, written at NIWA. A database of native and non-native macrophyte abundance across Waikato streams, an 11-trait matrix and associated natural and human-driven processes, analysed with RLQ ordination, multidimensional functional diversity indices and model averaging. Reach-scale habitat disturbance favours more productive species and, with them, non-native abundance.</p><p class="pf-links"><a href="https://www.sciencedirect.com/science/article/abs/pii/S0048969718351507">Paper</a></p></div></div>
<h3 class="pf-grp" id="co-author">Co-author</h3>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/pap_cochran_head.png" alt="Only one percent of Important Shark and Ray Areas in the Western Indian Ocean are fully protected from fishing pressure"><img src="/assets/img/portfolio/pap_cochran_map.png" alt="Important Shark and Ray Areas of the Western Indian Ocean"></div><div><h4>Only one percent of Important Shark and Ray Areas in the Western Indian Ocean are fully protected from fishing pressure</h4><p class="pf-cite">Cochran J.E.M., Charles R., Temple A.J., Kyne P.M., García-Rodríguez E., <em>et al.</em> (2026). <em>Ecology and Evolution</em> 16, e72690.</p><p class="pf-note">The Important Shark and Ray Areas delineated for the Western Indian Ocean set against jurisdictions, the protected area network and the evidence base behind them. The areas hold 104 of the region&rsquo;s 270 chondrichthyan species, 76% of them threatened with extinction, yet only 7.1% of their extent falls within designated marine protected areas and 1.2% within fully protected no-take areas. The supporting evidence leans on inexpensive methods, visual census, landing site surveys and citizen science, and carries the same biases as the published record towards large, wide-ranging, shallow species.</p><p class="pf-links"><a href="https://doi.org/10.1002/ece3.72690">Paper</a></p></div></div>
<div class="pf-paper noimg"><div><h4>Important Shark and Ray Areas can inform conservation planning in the Mediterranean and Black Seas</h4><p class="pf-cite">Rohner C.A., Richardson A.J., García-Rodríguez E., Charles R., <em>et al.</em> (2025). <em>iScience</em> 113192.</p><p class="pf-note">Pairs the Important Shark and Ray Areas of the Mediterranean and Black Seas with a basin-scale spatial prioritisation, with fishing pressure derived from Global Fishing Watch AIS data supplemented by satellite detections where AIS coverage is absent.</p><p class="pf-links"><a href="https://www.cell.com/iscience/fulltext/S2589-0042(25)01453-1">Paper</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/Pimiento et al. 2024_6maps.png" alt="Global maps of elasmobranch functional, taxonomic and phylogenetic diversity"><img src="/assets/img/portfolio/Pimiento%20et%20al.%202024_2maps.png" alt="Global maps of shark and ray functional diversity"></div><div><h4>Functional diversity of sharks and rays is highly vulnerable and supported by unique species and locations worldwide</h4><p class="pf-cite">Pimiento C., Albouy C., Silvestro D., Mouton T.L., Velez L., Mouillot D., Judah A.B., Griffin J.N., Leprieur F. (2023). <em>Nature Communications</em> 14(1), 7691.</p><p class="pf-note">A trait dataset of more than 1,000 species used to map elasmobranch functional diversity against taxonomic and phylogenetic facets. Functional richness concentrates on continental shelves and around oceanic islands in 18 hotspots that barely overlap the other facets, and converges with fishing pressure along the coast of China. The maps here show, for each facet, where diversity is concentrated and where it is uniquely supported by a handful of species. Because those species carry traits nothing else in the assemblage replaces, losing them removes function from the system faster than a count of species would suggest, which is the argument the paper makes for weighting conservation towards functional distinctiveness rather than richness alone.</p><p class="pf-links"><a href="https://www.nature.com/articles/s41467-023-43212-3">Paper</a> <a href="https://github.com/Pimiento-Research-Group/sharks-FD_biodiv_global">Repo</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/pap_jones_head.png" alt="Disentangling the effects of eutrophication and natural variability on macrobenthic communities across French coastal lagoons"><img src="/assets/img/portfolio/pap_jones_map.png" alt="The 29 French Mediterranean coastal lagoons sampled"></div><div><h4>Disentangling the effects of eutrophication and natural variability on macrobenthic communities across French coastal lagoons</h4><p class="pf-cite">Jones A.G., Schaal G., Boyé A., Creemers M., Derolez V., Desroy N., <em>et al.</em> (2024). <em>Peer Community Journal</em> 4, e112.</p><p class="pf-note">Macrobenthic invertebrate abundance and hydro-morphological, water, sediment and macrophyte variables across 29 French Mediterranean coastal lagoons, analysed with correlograms, linear models and variance partitioning. Lagoon hydro-morphology and habitat diversity set community composition; eutrophication acts on the communities already there, mainly by reducing richness and diversity. M-AMBI, the index used to grade the ecological state of these lagoons, responds more to eutrophication than to natural variability, but 49% of its variance is shared between the two.</p><p class="pf-links"><a href="https://doi.org/10.24072/pcjournal.499">Paper</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/Stephenson et al. 2021.png" alt="Cetacean conservation planning in a global diversity hotspot"></div><div><h4>Cetacean conservation planning in a global diversity hotspot</h4><p class="pf-cite">Stephenson F., Hewitt J.E., Torres L.G., Mouton T.L., Brough T., Goetz K.T., <em>et al.</em> (2021). <em>Ecosphere</em> 12(7), e03633.</p><p class="pf-note">Spatial prioritisation with Zonation to identify cetacean richness hotspots, testing how different levels of uncertainty in the underlying occurrence layers change which areas come out as priorities.</p><p class="pf-links"><a href="https://esajournals.onlinelibrary.wiley.com/doi/full/10.1002/ecs2.3633">Paper</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/Stephenson et al. 2020.png" alt="Modelling the spatial distribution of cetaceans in New Zealand waters"></div><div><h4>Modelling the spatial distribution of cetaceans in New Zealand waters</h4><p class="pf-cite">Stephenson F., Goetz K., Sharp B.R., Mouton T.L., Beets F.L., Roberts J., <em>et al.</em> (2020). <em>Diversity and Distributions</em> 26(4), 495-516.</p><p class="pf-note">A national database of more than 7,000 at-sea cetacean sightings, with boosted regression trees and relative environmental suitability models predicting the distribution of 30 species and species richness across the New Zealand EEZ. A companion report was prepared for Fisheries New Zealand.</p><p class="pf-links"><a href="https://onlinelibrary.wiley.com/doi/full/10.1111/ddi.13035">Paper</a> <a href="https://docs.niwa.co.nz/library/public/NZAEBR-240.pdf">Fisheries NZ report</a></p></div></div>
<div class="pf-paper"><div class="pf-figs"><img src="/assets/img/portfolio/pap_stephenson_head.png" alt="Development of a seafloor community classification for the New Zealand region using a gradient forest approach"><img class="pf-mid" src="/assets/img/portfolio/pap_stephenson_scc.png" alt="Geographic distribution of the 75-group seafloor community classification"></div><div><h4>Development of a seafloor community classification for the New Zealand region using a gradient forest approach</h4><p class="pf-cite">Stephenson F., Rowden A.A., Brough T., Petersen G., Bulmer R.H., <em>et al.</em> (2022). <em>Frontiers in Marine Science</em> 8, 792712.</p><p class="pf-note">Gradient forest models of compositional turnover for demersal fish, reef fish, benthic invertebrates and macroalgae across the New Zealand region, combined into a single classification of the seafloor at 75 groups, with a spatially explicit estimate of uncertainty and of environmental coverage alongside it. The classification underpins marine spatial planning and ecosystem-based management advice for New Zealand waters.</p><p class="pf-links"><a href="https://www.frontiersin.org/articles/10.3389/fmars.2021.792712/full">Paper</a></p></div></div>
</div>

<script>
(function () {
  var root = document.querySelector('.pf');
  if (!root || root.dataset.pfInit) return;
  root.dataset.pfInit = '1';
  var SHOW = 4;
  var secs = [];
  root.querySelectorAll('h2.pf-sec').forEach(function (h2) {
    var nodes = [], n = h2.nextElementSibling;
    while (n && !(n.matches && n.matches('h2.pf-sec'))) { nodes.push(n); n = n.nextElementSibling; }
    var items = [];
    nodes.forEach(function (x) {
      if (x.classList.contains('pf-grid')) items = items.concat([].slice.call(x.children));
      else if (x.classList.contains('pf-paper') || x.classList.contains('pf-reports')) items.push(x);
    });
    if (items.length <= SHOW) return;
    var heads = nodes.filter(function (x) { return x.matches('h3.pf-grp'); });
    var btn = document.createElement('button');
    btn.type = 'button'; btn.className = 'pf-more';
    var label = h2.id === 'research' ? 'publications' : 'projects';
    var count = items.filter(function (x) { return !x.classList.contains('pf-reports'); }).length;
    var sec = { h2: h2, items: items, heads: heads, btn: btn, open: false };
    sec.set = function (open) {
      sec.open = open;
      items.forEach(function (x, i) { x.classList.toggle('pf-hide', !open && i >= SHOW); });
      heads.forEach(function (h) {
        var k = h.nextElementSibling, any = false;
        while (k && !k.matches('h3.pf-grp, h2.pf-sec, .pf-more')) { if (!k.classList.contains('pf-hide')) any = true; k = k.nextElementSibling; }
        h.classList.toggle('pf-hide', !any);
      });
      btn.textContent = open ? 'Show fewer' : 'Show all ' + count + ' ' + label;
      btn.setAttribute('aria-expanded', open ? 'true' : 'false');
    };
    btn.addEventListener('click', function () {
      var wasOpen = sec.open; sec.set(!sec.open);
      if (wasOpen) h2.scrollIntoView({ behavior: 'smooth', block: 'start' });
    });
    nodes[nodes.length - 1].after(btn);
    sec.set(false);
    secs.push(sec);
  });
  function openFor(el) {
    secs.forEach(function (s) { if (!s.open && (s.items.indexOf(el) > -1 || s.heads.indexOf(el) > -1 || s.h2 === el)) { if (el !== s.h2) s.set(true); } });
  }
  var links = [].slice.call(root.querySelectorAll('.pf-nav a'));
  links.forEach(function (a) {
    a.addEventListener('click', function (e) {
      var t = document.getElementById(a.dataset.sec);
      if (!t) return;
      e.preventDefault();
      openFor(t);
      t.scrollIntoView({ behavior: 'smooth', block: 'start' });
      try { history.replaceState(null, '', '#' + a.dataset.sec); } catch (err) {}
    });
  });
  if (location.hash) { var t0 = document.getElementById(location.hash.slice(1)); if (t0) { openFor(t0); setTimeout(function () { t0.scrollIntoView(); }, 50); } }
  var targets = links.map(function (a) { return document.getElementById(a.dataset.sec); }).filter(Boolean);
  var nav = root.querySelector('.pf-nav'), slot = root.querySelector('.pf-nav-slot');
  function pin() {
    var r = slot.getBoundingClientRect();
    if (r.top < 10) {
      if (!nav.classList.contains('is-fixed')) { slot.style.height = nav.offsetHeight + 'px'; nav.classList.add('is-fixed'); }
      nav.style.left = r.left + 'px'; nav.style.width = r.width + 'px';
    } else if (nav.classList.contains('is-fixed')) {
      nav.classList.remove('is-fixed'); nav.style.left = nav.style.width = ''; slot.style.height = '';
    }
  }
  function spy() {
    var main = null;
    targets.forEach(function (t) { if (t.getBoundingClientRect().top <= 140) main = t.id; });
    links.forEach(function (a) { a.classList.toggle('is-active', a.dataset.sec === main); });
  }
  function onScroll() { pin(); spy(); }
  window.addEventListener('scroll', onScroll, { passive: true });
  document.addEventListener('scroll', onScroll, { passive: true, capture: true });
  window.addEventListener('resize', onScroll);
  onScroll();
})();
</script>
