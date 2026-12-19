---
layout: about
title: about
permalink: /
subtitle: Postdoc for Water-AI · <a href='https://hkust.edu.hk/'>The Hong Kong University of Science and Technology (HKUST)</a>

profile:
  align: right
  image: Gemini_Generated_Image_1c8d257b.jpeg
  image_circular: false
  more_info: >
    <p>The Hong Kong University of Science and Technology</p>
    <p>Clear Water Bay, Kowloon, Hong Kong</p>
    <p>Email: runzexu@ust.hk</p>

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I am a Postdoctoral Fellow focusing on **Water-AI** at [The Hong Kong University of Science and Technology (HKUST)](https://hkust.edu.hk/), supervised by [Prof. Guanghao Chen](https://researchportal.hkust.edu.hk/en/persons/guanghao-chen/). Previously, I completed postdoctoral research (2023–2026) and earned my Ph.D. in Municipal Engineering (2017–2023) and B.S. in Environmental Engineering (2013–2017) at Hohai University, supervised by Prof. Peifang Wang, Prof. Jiashun Cao, and Prof. Fang Fang.

My research bridges **artificial intelligence and environmental engineering**, with a focus on domain-specialized small-scale language models (such as **BioWater** for biological wastewater treatment), interpretable automated machine learning (AutoML), deep learning for fluorescence excitation-emission matrix (EEM) spectra, and mechanistic–data-driven hybrid modeling for full-scale wastewater treatment systems.

According to my October 2026 CV, I have authored **1 book chapter** and **44 peer-reviewed SCI papers**, including 14 first-authored and 4 corresponding-authored papers, in journals such as *Water Research*, *Chemical Engineering Journal*, *ACS ES&T Engineering*, *npj Clean Water*, and *Bioresource Technology*. My [ResearchGate profile](https://www.researchgate.net/profile/Runze-Xu-2) lists 48 articles, 1,594 citations, and an h-index of 24 as of December 19, 2026. I serve on the Youth Editorial Board of *Innovations in Water Treatment* and am a member of the **Rising Water Star** program of the IWA Young Water Professionals China Chapter.

<iframe id="stream-background" src="{{ '/assets/background/wastewater-stream.html' | relative_url }}" title="Interactive wastewater stream"></iframe>
<button id="stream-toggle" type="button" aria-pressed="false">Explore background</button>
<style>
html { background: #05070a; }
body { background: transparent !important; }
#stream-background { position: fixed; inset: 0; width: 100%; height: 100%; border: 0; z-index: 0; }
#navbar { background: var(--global-bg-color) !important; opacity: 1 !important; box-shadow: 0 14px 0 #05070a; }
body > .container[role="main"] { margin-top: 5rem !important; position: relative; z-index: 1; background: color-mix(in srgb, var(--global-bg-color) 93%, transparent); padding: 1.5rem; border-radius: 14px; }
#stream-toggle { position: fixed; right: 1rem; bottom: 3rem; z-index: 1100; padding: .5rem .8rem; border: 1px solid #aaa; border-radius: 999px; background: #151b22; color: white; cursor: pointer; }
body.stream-explore > header, body.stream-explore > .container[role="main"], body.stream-explore > footer { display: none !important; }
</style>
<script>
(() => {
  const background = document.getElementById('stream-background');
  const toggle = document.getElementById('stream-toggle');
  document.body.prepend(background);
  document.body.append(toggle);
  toggle.addEventListener('click', () => {
    const exploring = document.body.classList.toggle('stream-explore');
    toggle.setAttribute('aria-pressed', String(exploring));
    toggle.textContent = exploring ? 'Return to page' : 'Explore background';
  });
})();
</script>

