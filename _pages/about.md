---
permalink: /
title: "Wenyi Mo"
excerpt: "Research on multimodal agents, preference learning, and reward optimization for generative models."
author_profile: false
research_home: true
redirect_from:
  - /about/
  - /about.html
---

<header class="research-hero" id="about-me">
  <div class="research-hero__copy">
    <p class="research-affiliation">Ph.D. Student in Computer Science · Rutgers University</p>
    <h1>Wenyi Mo</h1>
    <p class="research-hero__focus">Multimodal Agents &amp; Generative AI Alignment</p>
    <p>I evaluate how visual agents maintain task state and develop methods for preference learning and multi-reward optimization in generative models.</p>
    <p class="research-hero__advisor">Advised by <a href="https://people.cs.rutgers.edu/~dnm/">Dimitris N. Metaxas</a>. M.S. in AI from <a href="http://ai.ruc.edu.cn/english/index.htm">Renmin University of China</a>, advised by <a href="https://gsai.ruc.edu.cn/english/bingsu">Bing Su</a>.</p>
    <div class="research-hero__links">
      <a class="research-cv" href="{{ '/files/Wenyi_Mo.pdf' | relative_url }}">Download CV</a>
      <a href="{{ site.author.googlescholar }}">Google Scholar</a>
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      <a href="mailto:{{ site.author.email }}">Email</a>
    </div>
  </div>
  <img class="research-hero__portrait" src="{{ '/images/portrait-hiking-2.jpg' | relative_url }}" alt="Wenyi Mo hiking in the mountains" width="720" height="960" fetchpriority="high">
</header>

<h2 class="research-heading" id="publications">Selected Publications</h2>

<div class="research-papers">

<section class="research-topic" aria-labelledby="multimodal-preference-learning">
<h3 id="multimodal-preference-learning">Multimodal Preference Learning</h3>
<article class="research-paper" markdown="1">

<div class="research-paper__body" markdown="1">

<span class="research-venue">NeurIPS 2026</span> <span class="research-venue-detail">Main-track poster</span>

#### Learning Preference Representations for Preference-Conditioned Image Generation

PrefGen learns visual preferences from examples and conditions diffusion models on those preferences.

<span class="research-authors">**Wenyi Mo**, Tianyu Zhang, Yalong Bai, Ligong Han, Ying Ba, Dimitris N. Metaxas</span>

[Conference paper](https://neurips.cc/virtual/2026/poster/154511) · [Project](https://prefgen.github.io/) · [Dataset](https://huggingface.co/datasets/wenyii/PrefBench) · [arXiv](https://arxiv.org/abs/2512.06020)

</div>

<div class="research-paper__image"><a href="{{ '/images/prefgen.png' | relative_url }}" aria-label="View the PrefGen method figure at full size"><img src="{{ '/images/prefgen.png' | relative_url }}" alt="PrefGen diagram showing how multimodal preference representations condition image generation" width="2022" height="714"></a></div>
  </article>
</section>

<section class="research-topic" aria-labelledby="visual-agent-evaluation">
<h3 id="visual-agent-evaluation">Visual Agents &amp; Reliability</h3>
<article class="research-paper" markdown="1">

<div class="research-paper__body" markdown="1">

<span class="research-venue">WACV 2027</span> <span class="research-venue-detail">Accepted</span>

#### Answer Agreement Is Not State Integrity: A Benchmark for Silent State Corruption in Visual Agents

A benchmark for silent state corruption in visual agents, where answers can agree even when task state has changed.

<span class="research-authors">**Wenyi Mo**, Dimitris N. Metaxas</span>

[Conference listing](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers) · [Code](https://github.com/Mowenyii/PathBench)

</div>

<div class="research-paper__image"><a href="{{ '/images/WACV27.pdf' | relative_url }}" aria-label="Open the WACV benchmark figure as a PDF"><img src="{{ '/images/wacv27-figure.png' | relative_url }}" alt="WACV benchmark example comparing canonical and reversed object order and showing how silent state corruption affects a later query" width="1200" height="471" loading="lazy"></a></div>
  </article>
</section>

<section class="research-topic" aria-labelledby="reward-optimization">
<h3 id="reward-optimization">Reward Modeling &amp; Optimization</h3>
<article class="research-paper" markdown="1">

<div class="research-paper__body" markdown="1">

<span class="research-venue">ICML 2026</span>

#### Pareto-Guided Optimal Transport for Multi-Reward Alignment

Uses prompt-specific Pareto frontiers to balance competing reward signals in text-to-image generation.

<span class="research-authors">Ying Ba, Tianyu Zhang, Mohan Zhou, Yalong Bai, **Wenyi Mo**, Guiwei Zhang, Bing Su, Ji-Rong Wen</span>

[Paper](https://proceedings.mlr.press/v306/ba26a.html) · [arXiv](https://arxiv.org/abs/2605.13155)

</div>

<div class="research-paper__image"><a href="{{ '/images/icml26-figure.png' | relative_url }}" aria-label="View the ICML qualitative comparison at full size"><img src="{{ '/images/icml26-figure.png' | relative_url }}" alt="ICML qualitative comparison of text-to-image outputs across reward optimization methods" width="1132" height="520" loading="lazy"></a></div>
  </article>
</section>

</div>

## News
{: .research-heading}

- **Oct 2026** · Recognized as a **NeurIPS 2026 Top Reviewer** for the main track.
- **Oct 2026** · Our benchmark for silent state corruption in visual agents was accepted to **WACV 2027**.
- **Sep 2026** · PrefGen was accepted to **NeurIPS 2026** as a main-track poster.
- **May 2026** · Received the **ICML 2026 Silver Reviewer Award**.
- **Apr 2026** · Our work on multi-reward alignment was accepted to **ICML 2026**.
{: .news-list}

<h2 class="research-heading" id="earlier-work">Earlier Work</h2>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='images/ICCV25-2.png' loading="lazy" alt="" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Enhancing Reward Models for High-quality Image Generation: Beyond Text-Image Alignment](https://arxiv.org/abs/2507.19002)

Ying Ba, Tianyu Zhang, Yalong Bai, **Wenyi Mo**, Tao Liang, Bing Su, Ji-Rong Wen.

<span class="venue-tag">ICCV 2025</span> [![](https://img.shields.io/github/stars/BarretBa/ICTHP?style=social&label=Code+Stars)](https://github.com/BarretBa/ICTHP)


</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">WACV 2025</div><img src='images/wacv.png' loading="lazy" alt="" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Uniform Attention Maps: Boosting Image Fidelity in Reconstruction and Editing](https://arxiv.org/abs/2411.19652)

**Wenyi Mo**, Tianyu Zhang, Yalong Bai, Bing Su<sup>✉</sup>, Ji-Rong Wen.

<span class="venue-tag">WACV 2025</span> [![](https://img.shields.io/github/stars/Mowenyii/Uniform-Attention-Maps?style=social&label=Code+Stars)](https://github.com/Mowenyii/Uniform-Attention-Maps)


</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2024</div><img src='images/DF_example.png' loading="lazy" alt="" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Dynamic Prompt Optimizing for Text-to-Image Generation](https://openaccess.thecvf.com/content/CVPR2024/papers/Mo_Dynamic_Prompt_Optimizing_for_Text-to-Image_Generation_CVPR_2024_paper.pdf)

**Wenyi Mo**, Tianyu Zhang, Yalong Bai, Bing Su<sup>✉</sup>, Ji-Rong Wen, Qing Yang.

<span class="venue-tag">CVPR 2024</span> [![](https://img.shields.io/github/stars/Mowenyii/PAE?style=social&label=Code+Stars)](https://github.com/Mowenyii/PAE)

</div>
</div>


## Conference Presentations
{: .research-heading}
- *10/2025*, Poster Presentation @ ICCV Honolulu, Hawaiʻi.
- *06/2024*, Poster Presentation @ CVPR Seattle, Washington.

## Honors and Awards
{: .research-heading}
- ICCV 2025 Travel Support Award
- Merit Graduated Student of Renmin University of China.
<!-- - Renmin University of China Scholarship.  -->
<!-- - China National Encouragement Scholarship, (Top 3%).  -->
- China National Scholarship, (Top 1%).


## Academic Service
{: .research-heading}

### Reviewer Recognition

- **NeurIPS 2026 Top Reviewer**, Main Track
- **ICML 2026 Silver Reviewer Award**
- **NeurIPS 2024 Top Reviewer** · [Official recognition](https://neurips.cc/Conferences/2024/ProgramCommittee#top-reviewers)

### Conference and Journal Reviewing

- **Machine learning** · NeurIPS ([2024](https://neurips.cc/Conferences/2024/ProgramCommittee), [2025](https://neurips.cc/Conferences/2025/ProgramCommittee), [2026](https://neurips.cc/Conferences/2026/ProgramCommittee)), ICML ([2025](https://icml.cc/Conferences/2025/ProgramCommittee), [2026](https://icml.cc/Conferences/2026/ProgramCommittee)), ICLR ([2025](https://iclr.cc/Conferences/2025/ProgramCommittee), [2026](https://iclr.cc/Conferences/2026/ProgramCommittee), 2027), AISTATS (2025–2027), AAAI (2026, 2027).
- **Computer vision** · CVPR ([2025](https://cvpr.thecvf.com/Conferences/2025/ProgramCommittee), 2026), WACV (2025, 2027), [ICCV 2025](https://iccv.thecvf.com/Conferences/2025/ProgramCommittee), BMVC 2026, ECCV Workshop (2026).
- **Journals** · IEEE Transactions on Multimedia, International Journal of Image and Graphics, Scientific Reports.

## Education
{: .research-heading}
- *09/2025 – present*, Ph.D. in Computer Science, [Rutgers University](https://www.rutgers.edu/), New Brunswick, NJ. Advised by [Prof. Dimitris N. Metaxas](https://people.cs.rutgers.edu/~dnm/).
- *08/2022 – 06/2025*, Master’s in Artificial Intelligence, [Renmin University of China](http://ai.ruc.edu.cn/english/index.htm), Beijing. Advised by [Prof. Bing Su](https://gsai.ruc.edu.cn/english/bingsu).
- *08/2018 – 06/2022*, B.E. in Computer Science, [South China University of Technology](https://www.scut.edu.cn/en/), Guangzhou.



## Internships
{: .research-heading}
<ul class="internship-list">
  <li>
    <span class="internship-logo"><img src="{{ '/images/companies/meta.svg' | relative_url }}" alt="" width="34" height="34" loading="lazy"></span>
    <div><strong>Meta</strong><span>Research Scientist Intern</span></div>
    <div class="internship-meta"><span>May–Nov 2026</span><span>Menlo Park, CA</span></div>
  </li>
  <li>
    <span class="internship-logo internship-wordmark" aria-hidden="true">In2X</span>
    <div><strong>In2X</strong><span>Research Intern</span></div>
    <div class="internship-meta"><span>Mar 2024 – Sep 2025</span><span>Beijing, China</span></div>
  </li>
  <li>
    <span class="internship-logo"><img src="{{ '/images/companies/bytedance.svg' | relative_url }}" alt="" width="34" height="34" loading="lazy"></span>
    <div><strong>ByteDance Seed</strong><span>Research Intern</span></div>
    <div class="internship-meta"><span>Jan–Mar 2024</span><span>Shanghai, China</span></div>
  </li>
  <li>
    <span class="internship-logo"><img src="{{ '/images/companies/duxiaoman.png' | relative_url }}" alt="" width="34" height="34" loading="lazy"></span>
    <div><strong>Du Xiaoman Technology</strong><span>Research Intern</span></div>
    <div class="internship-meta"><span>Sep 2023 – Jan 2024</span><span>Beijing, China</span></div>
  </li>
</ul>

<link rel="stylesheet" href="/assets/css/gallery.css">

<span class='anchor' id='gallery'></span>

## Conference Gallery
{: .research-heading}

<div class="photo-gallery">
  <div class="gallery-container">
    <div class="gallery-slider">
      <!-- CVPR 2024 会议照片 -->
      <div class="gallery-item">
        <img src="images/cvpr_2024.jpg" alt="CVPR 2024 Conference" />
        <div class="gallery-caption">
          <h3>CVPR 2024</h3>
          <p>Seattle, Washington - CVPR 2024</p>
        </div>
      </div>
      <!-- ICCV 2025 会议照片 -->
      <div class="gallery-item">
        <img src="images/iccv_2025.jpg" alt="ICCV 2025 Conference" />
        <div class="gallery-caption">
          <h3>ICCV 2025</h3>
          <p>Honolulu, Hawaiʻi - ICCV 2025</p>
        </div>
      </div>
      <!-- 个人照片
      <div class="gallery-item">
        <img src="images/me.jpg" alt="Personal Photo" />
        <div class="gallery-caption">
          <h3>学术研究</h3>
          <p>专注于生成模型和多模态学习研究</p>
        </div>
      </div> -->
    </div>
    <!-- 导航按钮 -->
    <button class="gallery-nav prev" onclick="changeSlide(-1)">❮</button>
    <button class="gallery-nav next" onclick="changeSlide(1)">❯</button>
    <!-- 指示器 -->
    <div class="gallery-indicators">
      <span class="indicator active" onclick="currentSlide(1)"></span>
      <span class="indicator" onclick="currentSlide(2)"></span>
      <!-- <span class="indicator" onclick="currentSlide(3)"></span>
      <span class="indicator" onclick="currentSlide(4)"></span>
      <span class="indicator" onclick="currentSlide(5)"></span> -->
    </div>
  </div>
</div>


<script src="/assets/js/gallery.js"></script>



<script type="text/javascript" id="clustrmaps" src="//clustrmaps.com/map_v2.js?d=1nRIFNSwVclwApwJhz16pZZAjy8G47awU92Eq0b1mQ8"></script>
