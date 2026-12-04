---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---




I'm a third-year master's student at Huazhong University of Science and Technology, under the supervision of Prof. [Xiang Bai](https://scholar.google.com/citations?user=UeltiQ4AAAAJ&hl=en) ([IEEE Fellow](https://mp.weixin.qq.com/s/U9_vbKV15dzJyxy5S72Q8A)) and Prof. [Dingkang Liang](https://dk-liang.github.io/) at HUST [VLRLab](https://vlrlab.com/en/). Previously, I was advised by Prof. [Hai Liu](https://scholar.google.com/citations?user=Tjw7zHEAAAAJ&hl=en) at Central China Normal University. Since May 2026, I have been a research intern at Huawei's [Lingxi Lab](https://linxlab-research.com/) under the supervision of [Xuanyang Xi](https://www.researchgate.net/profile/Xuanyang-Xi) and [Di Xu](https://openreview.net/profile?id=~Di_Xu9).

My research interests include spatial intelligence, multimodal large language models (MLLMs), embodied AI, and 3D vision.

**I'm currently seeking PhD opportunities.** Please feel free to contact me if you are interested in my research.

<div class="windsong-regular gradient-text">
  Less is more, slow is fast.
</div>

🔍 Research Interests
------
<ul>
{% for interest in site.data.home.research_interests -%}
  <li>{{ interest }}</li>
{% endfor -%}
</ul>


🔥 News
------
<ul>
{% for item in site.data.home.news -%}
  <li>{{ item | markdownify | remove: '<p>' | remove: '</p>' }}</li>
{% endfor -%}
</ul>

📝 Publications
------
<span class="home-note">* Equal Contribution, † Corresponding Author</span>

{% include home-publications.html items=site.data.home.publications %}

See full publication list on [Google Scholar ->](https://scholar.google.com/citations?user=YVDMI8EAAAAJ&hl=en)



💼 Internship
------
{% include home-list-section.html items=site.data.home.internship spacing="compact" %}


📘 Research Experience
------
{% include home-list-section.html items=site.data.home.research_experience %}

🏅 Honors and Awards
------
{% include home-list-section.html items=site.data.home.honors spacing="compact" %}


Patents
------
{% include home-list-section.html items=site.data.home.patents spacing="tight" %}


📖 Educations
------
{% include home-list-section.html items=site.data.home.education spacing="compact" %}


🎓 Academic Service
------
{{ site.data.home.academic_service }}






{% include floating-nav.html %}


---

<script type="text/plain" id="clustrmaps" data-deferred-src="//cdn.clustrmaps.com/map_v2.js?cl=ffffff&w=300&t=tt&d=4yP6BEk3dPm3WM4dSyHf6UzOTTNUv23thzo95DQTAsw&co=a8e6ff&cmo=3acc3a&cmn=ff5353&ct=000000"></script>

---

<div class="center_box">
    <img class="counter" alt="Site visitor counter" loading="lazy" decoding="async" fetchpriority="low" data-deferred-src="https://count.getloli.com/@zc2023.github.io?name=zc2023.github.io&theme=moebooru&padding=7&offset=0&align=center&scale=0.85&pixelated=1&darkmode=auto">
</div>
