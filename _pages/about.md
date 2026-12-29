---
permalink: /
title: "About Me"
share_title: "Yiyang Huang | Multimodal Agents & RL Post-Training"
share_image: "/images/social/yiyang-huang.jpg"
share_image_alt: "Yiyang Huang — Multimodal Agents, RL Post-Training & Self-Improvement"
share_image_width: 1734
share_image_height: 907
excerpt: "Ph.D. candidate at Northeastern University and two-time Adobe Research intern working on multimodal agents, reinforcement learning, and self-improvement."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="intro-block">
  <p>
    I am a third-year Ph.D. candidate at <a href="https://www.northeastern.edu/">Northeastern University</a> in Boston,
    advised by <a href="https://www1.ece.neu.edu/~yunfu/">Prof. Yun Raymond Fu</a> in the
    <a href="https://fulab.sites.northeastern.edu/">SMILE Lab</a>.
    I interned at <a class="intro-company" href="https://research.adobe.com/"><img src="/images/Adobe.png" alt=""> <strong>Adobe Research</strong></a> in the summers of 2025 and 2026.
  </p>
  <p>
    I aim to build capable, reliable, and efficient <strong>multimodal large language models (MLLMs) and agents</strong> through post-training and self-improvement, with a focus on video understanding, layout &amp; document understanding, and visual hallucination detection &amp; mitigation.
  </p>
  <ul class="research-interests">
    <li><strong>Multimodal Agents</strong> · Planning, <a href="#pub-racer" data-paper="RACER" aria-label="Tool Use — RACER">Tool Use</a>, and <a href="#pub-grace" data-paper="GRACE" aria-label="Recursive Self-Improvement (RSI) — GRACE">Recursive Self-Improvement (RSI)</a></li>
    <li><strong>MLLMs</strong> · Reasoning, Reflection, <a href="#pub-mason" data-paper="MASON" aria-label="Mid-Training — MASON">Mid-Training</a>, and <a href="#pub-grace" data-paper="GRACE" aria-label="Post-Training — GRACE">Post-Training</a></li>
    <li><strong>Trustworthy MLLMs</strong> · Alignment, Evaluation, <a href="#pub-videollm-hallucination" data-paper="Survey" aria-label="Hallucination Detection — Survey">Hallucination Detection</a> &amp; <a href="#pub-shield" data-paper="SHIELD" aria-label="Mitigation — SHIELD">Mitigation</a></li>
    <li><strong>Efficient MLLMs</strong> · <a href="#pub-mft-vlm" data-paper="MFT" aria-label="Efficient Training — MFT">Efficient Training</a> &amp; Inference, <a href="#pub-dcode" data-paper="D-CoDe" aria-label="Token Compression — D-CoDe">Token Compression</a>, and <a href="#pub-streamvlm" data-paper="StreamVLM" aria-label="Long-Context Modeling — StreamVLM">Long-Context Modeling</a></li>
  </ul>
  <div class="intro-callout">
    <em class="intro-callout__text">Actively seeking internship opportunities for <strong>Spring/Summer 2027</strong>.</em>
  </div>
</div>

<h1 id="news">News</h1>

<div class="news-wrapper">
  <a href="https://github.com/hukcc/Awesome-Self-Improving-Agents" class="news-item news-item--pinned news-item--link" target="_blank" rel="noopener noreferrer">
    <span class="news-date">TOP</span>
    <span class="news-text"><strong>Awesome Recursive Self-Improvement&nbsp;(RSI)</strong><span class="pin-description"> · Papers and code on self-improving agents</span></span>
    <i class="fa-brands fa-github" aria-hidden="true"></i>
  </a>
  <div class="news-scroll" role="region" aria-label="Recent news" tabindex="0">
    <a href="#pub-mft-vlm" class="news-item news-item--link">
      <span class="news-date">Dec. 2026</span>
      <span class="news-text">Our paper <em>Rethinking Fine-Tuning</em> was accepted to <span class="news-venue">ICLR 2027</span>.</span>
    </a>
    <a href="#pub-grace" class="news-item news-item--link">
      <span class="news-date">Nov. 2026</span>
      <span class="news-text">I completed my second <span class="news-venue">Adobe Research</span> internship, where I developed GRACE to evaluate layouts and guide edits.</span>
    </a>
    <a href="#pub-racer" class="news-item news-item--link">
      <span class="news-date">Oct. 2026</span>
      <span class="news-text">Our <em>RACER</em> preprint is available. It uses visual feedback to refine which frames an agent retrieves from a long video.</span>
    </a>
    <a href="#pub-mason" class="news-item news-item--link">
      <span class="news-date">Jun. 2026</span>
      <span class="news-text">One paper accepted by <span class="news-venue">ECCV 2026</span> (Adobe internship project). Thanks to my mentors!</span>
    </a>
    <a href="#adobe-2026" class="news-item news-item--link">
      <span class="news-date">May 2026</span>
      <span class="news-text">Started my internship at <span class="news-venue">Adobe Research</span>, excited to work with Zhaowen again.</span>
    </a>
    <a href="#pub-videollm-hallucination" class="news-item news-item--link">
      <span class="news-date">Apr. 2026</span>
      <span class="news-text">Our survey on hallucinations in video LLMs was accepted for publication in <span class="news-venue">Findings of ACL 2026</span>.</span>
    </a>
    <a id="pub-idea" href="https://doi.org/10.1109/FG67764.2026.11557073" class="news-item news-item--link" target="_blank" rel="noopener noreferrer">
      <span class="news-date">Apr. 2026</span>
      <span class="news-text">One co-authored paper <em>IDEA</em> accepted by <span class="news-venue">IEEE FG 2026</span></span>
    </a>
    <a href="#pub-shield" class="news-item news-item--link">
      <span class="news-date">Jan. 2026</span>
      <span class="news-text">One paper <em>SHIELD</em> accepted by <span class="news-venue">ICLR 2026</span></span>
    </a>
    <div class="news-item">
      <span class="news-date">Dec. 2025</span>
      <span class="news-text">Passed the Ph.D. Qualifying Exam, thanks to my advisor and committee members.</span>
    </div>
    <a href="#pub-dcode" class="news-item news-item--link">
      <span class="news-date">Aug. 2025</span>
      <span class="news-text">One paper <em>D-CoDe</em> accepted by <span class="news-venue">EMNLP 2025</span></span>
    </a>
    <a href="#adobe-2025" class="news-item news-item--link">
      <span class="news-date">May 2025</span>
      <span class="news-text">Started Research Internship at <span class="news-venue">Adobe Research</span>.</span>
    </a>
    <a href="#northeastern" class="news-item news-item--link">
      <span class="news-date">Sep. 2024</span>
      <span class="news-text">Started my journey at <span class="news-venue">Northeastern University</span>.</span>
    </a>
  </div>
</div>

<div class="pub-heading">
  <h1 id="research"><span id="publications"><span id="publications-google-scholar">Selected Publications</span></span></h1>
  <p class="pub-note">Full publication list is available on <a href="https://scholar.google.com/citations?user=A0H2ZYQAAAAJ">Google Scholar</a>.</p>
</div>

<div class="pub-grid">

  <div class="pub-item" id="pub-grace" data-status="under-review">
    <div class="pub-meta">
      <div class="pub-badge">Under review</div>
      <div class="pub-labels">
        <span class="internship-badge"><img src="/images/Adobe.png" alt="Adobe"> Internship</span>
        <span class="pub-topic" data-area="agents">Self-Improvement</span>
        <span class="pub-topic" data-area="training">Post-Training</span>
      </div>
    </div>
    <div class="pub-content">
      <button type="button" class="pub-copy" data-url="/papers/grace/" aria-label="Copy link to When Plausibility Fails: Learning Human-Aligned Layout Evaluation with VLMs" title="Copy paper link"><i class="fa-solid fa-link" aria-hidden="true"></i></button>
      <div class="pub-title"><a href="/papers/grace/">When Plausibility Fails: Learning <span class="pub-term">Human-Aligned</span> Layout Evaluation with&nbsp;VLMs</a></div>
      <div class="pub-authors"><strong>Yiyang&nbsp;Huang</strong>, Zhaowen&nbsp;Wang, Shraman&nbsp;Pramanick, Yun&nbsp;Fu</div>
    </div>
    <div class="pub-body" data-figure="panels">
      <button type="button" class="pub-thumb-link" aria-label="Enlarge figure for When Plausibility Fails: Learning Human-Aligned Layout Evaluation with VLMs" aria-haspopup="dialog">
        <img class="pub-thumb-img" width="1280" height="1540" decoding="async" src="/images/pub_grace.jpg?v=panels" alt="GRACE teaser comparing human-designed posters with alternative layouts and showing how human and model preferences differ." onerror="this.style.display='none'">
        <img class="pub-thumb-panel" width="1280" height="1540" decoding="async" src="/images/pub_grace.jpg?v=panels" alt="" aria-hidden="true">
        <span class="pub-zoom" aria-hidden="true"><i class="fa-solid fa-magnifying-glass-plus"></i></span>
        <img class="pub-thumb-preview" width="1280" height="1540" loading="lazy" decoding="async" src="/images/pub_grace.jpg?v=panels" alt="" aria-hidden="true" role="presentation">
      </button>
    </div>
    <div class="pub-actions">
      <details class="pub-summary">
        <summary>TL;DR</summary>
        <div class="pub-tldr">GRACE critiques layouts, guides a Codex editing agent, and ranks the edits it helped produce. In each round, GRACE uses those rankings to create preference pairs for its next GRPO update. <span class="pub-term">GRACE-27B</span> achieved <strong>83.7% mean accuracy</strong> on DesignJudge. In a user study, a majority of raters preferred edits guided by <span class="pub-term">GRACE-27B</span> over those guided by <span class="pub-term">Gemini-4-argon</span> on <strong>70% of Crello layouts</strong>.</div>
      </details>
    </div>
  </div>

  <div class="pub-item" id="pub-racer" data-status="preprint">
    <div class="pub-meta">
      <div class="pub-badge" id="pub-scout">Preprint</div>
      <div class="pub-labels">
        <span class="pub-topic" data-area="agents">Multimodal Agents</span>
        <span class="pub-topic" data-area="video">Efficient Video Understanding</span>
      </div>
    </div>
    <div class="pub-content">
      <button type="button" class="pub-copy" data-url="/papers/racer/" aria-label="Copy link to RACER: Reflective Agent Coupling Query Interpretation and Tool-Based Retrieval for Frame Selection in Long Video Understanding" title="Copy paper link"><i class="fa-solid fa-link" aria-hidden="true"></i></button>
      <div class="pub-title"><a href="https://arxiv.org/abs/2610.08954">RACER: Reflective Agent Coupling Query Interpretation and <span class="pub-term">Tool-Based</span> Retrieval for Frame Selection in Long Video&nbsp;Understanding</a></div>
      <div class="pub-authors"><strong>Yiyang&nbsp;Huang</strong>, Yitian&nbsp;Zhang, Yizhou&nbsp;Wang, Jianglin&nbsp;Lu, Qihua&nbsp;Dong, Hailing&nbsp;Wang, Huimin&nbsp;Zeng, Mingyuan&nbsp;Zhang, Yun&nbsp;Fu</div>
    </div>
    <div class="pub-body" data-figure="full">
      <button type="button" class="pub-thumb-link" aria-label="Enlarge figure for RACER: Reflective Agent Coupling Query Interpretation and Tool-Based Retrieval for Frame Selection in Long Video Understanding" aria-haspopup="dialog">
        <img class="pub-thumb-img" width="2000" height="481" decoding="async" src="/images/pub_racer.png" alt="RACER framework: query comprehension, tool-based retrieval, and reflection" onerror="this.style.display='none'">
        <span class="pub-zoom" aria-hidden="true"><i class="fa-solid fa-magnifying-glass-plus"></i></span>
        <img class="pub-thumb-preview" width="2000" height="481" loading="lazy" decoding="async" src="/images/pub_racer.png" alt="" aria-hidden="true" role="presentation">
      </button>
    </div>
    <div class="pub-actions">
      <details class="pub-summary">
        <summary>TL;DR</summary>
        <div class="pub-tldr">RACER is a reflective agent that breaks a question into search queries, retrieves video frames with a search tool, and uses visual feedback to refine its queries. With a <span class="pub-term">32-frame</span> budget, the four models we tested gained <strong><span class="pub-term">4.3–6.6</span>&nbsp;points</strong> over uniform sampling, averaged across <span class="pub-term">Video-MME</span>, MLVU, <span class="pub-phrase">and LongVideoBench.</span></div>
      </details>
      <div class="pub-links">
        <a class="resource-arxiv" href="https://arxiv.org/abs/2610.08954" title="arXiv 2610.08954" aria-label="arXiv 2610.08954" rel="noopener noreferrer"><i class="ai ai-arxiv" aria-hidden="true"></i>arXiv</a>
      </div>
    </div>
  </div>

  <div class="pub-item" id="pub-mason" data-status="published">
    <div class="pub-meta">
      <div class="pub-badge">ECCV 2026</div>
      <div class="pub-labels">
        <span class="internship-badge"><img src="/images/Adobe.png" alt="Adobe"> Internship</span>
        <span class="pub-topic" data-area="training">Mid-Training</span>
      </div>
    </div>
    <div class="pub-content">
      <button type="button" class="pub-copy" data-url="/papers/mason/" aria-label="Copy link to Beyond Atomic Layouts: Compositional Design Understanding with Vision-Language Models" title="Copy paper link"><i class="fa-solid fa-link" aria-hidden="true"></i></button>
      <div class="pub-title"><a href="https://arxiv.org/abs/2608.26716">Beyond Atomic Layouts: Compositional Design Understanding with <span class="pub-term">Vision-Language</span>&nbsp;Models</a></div>
      <div class="pub-authors"><strong>Yiyang&nbsp;Huang</strong>, Zhaowen&nbsp;Wang, Simon&nbsp;Jenni, Jing&nbsp;Shi, Yitian&nbsp;Zhang, Yizhou&nbsp;Wang, Yun&nbsp;Fu</div>
    </div>
    <div class="pub-body" data-figure="panels">
      <button type="button" class="pub-thumb-link" aria-label="Enlarge figure for Beyond Atomic Layouts: Compositional Design Understanding with Vision-Language Models" aria-haspopup="dialog">
        <img class="pub-thumb-img" width="2134" height="1800" loading="lazy" decoding="async" src="/images/beyondatomiclayout.png" alt="Thumbnail: Beyond Atomic Layouts paper" onerror="this.style.display='none'">
        <img class="pub-thumb-panel" width="2134" height="1800" loading="lazy" decoding="async" src="/images/beyondatomiclayout.png" alt="" aria-hidden="true">
        <span class="pub-zoom" aria-hidden="true"><i class="fa-solid fa-magnifying-glass-plus"></i></span>
        <img class="pub-thumb-preview" width="2134" height="1800" loading="lazy" decoding="async" src="/images/beyondatomiclayout.png" alt="" aria-hidden="true" role="presentation">
      </button>
    </div>
    <div class="pub-actions">
      <details class="pub-summary">
        <summary>TL;DR</summary>
        <div class="pub-tldr">MASON matches design metadata to visual elements and models their 3D layer structure to identify which elements belong together. On CoDeLayout, our benchmark of about 20,000&nbsp;examples, <span class="pub-term">Qwen2.5-VL-7B</span> with MASON achieved <strong>91.66% weighted accuracy</strong>, a 15% relative gain over <span class="pub-term">GPT-o3</span>. With just 30% of the training data, MASON outperformed direct fine-tuning on the full dataset (89.32% vs. 88.80%).</div>
      </details>
      <div class="pub-links">
        <a class="resource-arxiv" href="https://arxiv.org/abs/2608.26716" title="arXiv 2608.26716" aria-label="arXiv 2608.26716" rel="noopener noreferrer"><i class="ai ai-arxiv" aria-hidden="true"></i>arXiv</a>
        <a class="resource-project" href="https://hukcc.github.io/Beyond-Atomic-Layouts/" rel="noopener noreferrer"><i class="fa-solid fa-globe" aria-hidden="true"></i>Project</a>
        <a class="resource-code" href="https://github.com/hukcc/Beyond-Atomic-Layouts" rel="noopener noreferrer"><i class="fa-brands fa-github" aria-hidden="true"></i>Code</a>
      </div>
    </div>
  </div>

  <div class="pub-item" id="pub-videollm-hallucination" data-status="published">
    <div class="pub-meta">
      <div class="pub-badge">ACL 2026 Findings</div>
      <div class="pub-labels">
        <span class="pub-topic" data-area="trust">Hallucination</span>
      </div>
    </div>
    <div class="pub-content">
      <button type="button" class="pub-copy" data-url="/papers/videollm-hallucination/" aria-label="Copy link to Distorted or Fabricated? A Survey on Hallucination in Video LLMs" title="Copy paper link"><i class="fa-solid fa-link" aria-hidden="true"></i></button>
      <div class="pub-title"><a href="https://arxiv.org/abs/2604.12944">Distorted or Fabricated? A Survey on Hallucination in Video&nbsp;LLMs</a></div>
      <div class="pub-authors"><strong>Yiyang&nbsp;Huang</strong>, Yitian&nbsp;Zhang, Yizhou&nbsp;Wang, Mingyuan&nbsp;Zhang, Liang&nbsp;Shi, Huimin&nbsp;Zeng, Yun&nbsp;Fu</div>
    </div>
    <div class="pub-body" data-figure="full">
      <button type="button" class="pub-thumb-link" aria-label="Enlarge figure for Distorted or Fabricated? A Survey on Hallucination in Video LLMs" aria-haspopup="dialog">
        <img class="pub-thumb-img" width="1778" height="610" loading="lazy" decoding="async" src="/images/pub_arr_hallucination.png" alt="Thumbnail: Video LLM Hallucination Survey paper" onerror="this.style.display='none'">
        <span class="pub-zoom" aria-hidden="true"><i class="fa-solid fa-magnifying-glass-plus"></i></span>
        <img class="pub-thumb-preview" width="1778" height="610" loading="lazy" decoding="async" src="/images/pub_arr_hallucination.png" alt="" aria-hidden="true" role="presentation">
      </button>
    </div>
    <div class="pub-actions">
      <details class="pub-summary">
        <summary>TL;DR</summary>
        <div class="pub-tldr">A video model can mistake sitting down for standing up or report a sound that never occurred. Our survey distinguishes <strong>dynamic distortion</strong> from <strong>content fabrication</strong> and maps each type of error to the benchmarks that measure it and the methods that address it.</div>
      </details>
      <div class="pub-links">
        <a class="resource-arxiv" href="https://arxiv.org/abs/2604.12944" title="arXiv 2604.12944" aria-label="arXiv 2604.12944" rel="noopener noreferrer"><i class="ai ai-arxiv" aria-hidden="true"></i>arXiv</a>
        <a class="resource-browser" href="https://hukcc.github.io/Awesome-Video-Hallucination/" rel="noopener noreferrer" aria-label="Interactive Browser"><i class="fa-solid fa-globe" aria-hidden="true"></i><span><span class="browser-prefix">Interactive </span>Browser</span></a>
        <a class="resource-code" aria-label="Repository" href="https://github.com/hukcc/Awesome-Video-Hallucination" rel="noopener noreferrer"><i class="fa-brands fa-github" aria-hidden="true"></i><span>Repo<span class="repo-suffix">sitory</span></span></a>
      </div>
    </div>
  </div>

  <div class="pub-item" id="pub-shield" data-status="published">
    <div class="pub-meta">
      <div class="pub-badge">ICLR 2026</div>
      <div class="pub-labels">
        <span class="pub-topic" data-area="trust">Hallucination</span>
      </div>
    </div>
    <div class="pub-content">
      <button type="button" class="pub-copy" data-url="/papers/shield/" aria-label="Copy link to SHIELD: Suppressing Hallucinations in LVLM Encoders via Bias and Vulnerability Defense" title="Copy paper link"><i class="fa-solid fa-link" aria-hidden="true"></i></button>
      <div class="pub-title"><a href="https://arxiv.org/abs/2510.16596">SHIELD: Suppressing Hallucinations in LVLM Encoders via Bias and Vulnerability&nbsp;Defense</a></div>
      <div class="pub-authors"><strong>Yiyang&nbsp;Huang</strong>, Liang&nbsp;Shi, Yitian&nbsp;Zhang, Yi&nbsp;Xu, Yun&nbsp;Fu</div>
    </div>
    <div class="pub-body" data-figure="full">
      <button type="button" class="pub-thumb-link" aria-label="Enlarge figure for SHIELD: Suppressing Hallucinations in LVLM Encoders via Bias and Vulnerability Defense" aria-haspopup="dialog">
        <img class="pub-thumb-img" width="1004" height="496" loading="lazy" decoding="async" src="/images/pub_shield.png" alt="Thumbnail: SHIELD hallucination mitigation paper" onerror="this.style.display='none'">
        <span class="pub-zoom" aria-hidden="true"><i class="fa-solid fa-magnifying-glass-plus"></i></span>
        <img class="pub-thumb-preview" width="1004" height="496" loading="lazy" decoding="async" src="/images/pub_shield.png" alt="" aria-hidden="true" role="presentation">
      </button>
    </div>
    <div class="pub-actions">
      <details class="pub-summary">
        <summary>TL;DR</summary>
        <div class="pub-tldr">Visual encoders can favor familiar patterns or overreact to small changes in an image, leading models to describe objects that are absent. SHIELD edits visual tokens at inference time and uses adversarial contrastive decoding to reduce these errors. On <span class="pub-term">LLaVA-1.5</span>, it reduced the object hallucination rate in captions by <strong>27% relative to the baseline</strong>.</div>
      </details>
      <div class="pub-links">
        <a class="resource-arxiv" href="https://arxiv.org/abs/2510.16596" title="arXiv 2510.16596" aria-label="arXiv 2510.16596" rel="noopener noreferrer"><i class="ai ai-arxiv" aria-hidden="true"></i>arXiv</a>
        <a class="resource-project" href="https://hukcc.github.io/SHIELD/" rel="noopener noreferrer"><i class="fa-solid fa-globe" aria-hidden="true"></i>Project</a>
        <a class="resource-code" href="https://github.com/hukcc/SHIELD" rel="noopener noreferrer"><i class="fa-brands fa-github" aria-hidden="true"></i>Code</a>
      </div>
    </div>
  </div>

  <div class="pub-item" id="pub-dcode" data-status="published">
    <div class="pub-meta">
      <div class="pub-badge">EMNLP 2025</div>
      <div class="pub-labels">
        <span class="pub-topic" data-area="video">Efficient Video Understanding</span>
      </div>
    </div>
    <div class="pub-content">
      <button type="button" class="pub-copy" data-url="/papers/dcode/" aria-label="Copy link to D-CoDe: Scaling Image-Pretrained VLMs to Video via Dynamic Compression and Question Decomposition" title="Copy paper link"><i class="fa-solid fa-link" aria-hidden="true"></i></button>
      <div class="pub-title"><a href="https://arxiv.org/abs/2510.08818"><span class="pub-term">D-CoDe</span>: Scaling <span class="pub-term">Image-Pretrained</span> VLMs to Video via Dynamic Compression and Question&nbsp;Decomposition</a></div>
      <div class="pub-authors"><strong>Yiyang&nbsp;Huang</strong>, Yizhou&nbsp;Wang, Yun&nbsp;Fu</div>
    </div>
    <div class="pub-body" data-figure="full">
      <button type="button" class="pub-thumb-link" aria-label="Enlarge figure for D-CoDe: Scaling Image-Pretrained VLMs to Video via Dynamic Compression and Question Decomposition" aria-haspopup="dialog">
        <img class="pub-thumb-img" width="1094" height="844" loading="lazy" decoding="async" src="/images/pub_dcode.png" alt="Thumbnail: D-CoDe video understanding paper" onerror="this.style.display='none'">
        <span class="pub-zoom" aria-hidden="true"><i class="fa-solid fa-magnifying-glass-plus"></i></span>
        <img class="pub-thumb-preview" width="1094" height="844" loading="lazy" decoding="async" src="/images/pub_dcode.png" alt="" aria-hidden="true" role="presentation">
      </button>
    </div>
    <div class="pub-actions">
      <details class="pub-summary">
        <summary>TL;DR</summary>
        <div class="pub-tldr"><span class="pub-term">D-CoDe</span> adapts models pretrained on images to answer questions about long videos. It breaks a question into subquestions, selects relevant frames, and compresses visual tokens to fit more of the video into the model’s context. Without additional training, <span class="pub-term">D-CoDe</span> raised <span class="pub-term">LLaVA-NeXT-7B’s</span> accuracy on EgoSchema from <strong>44.8% to&nbsp;58.0%</strong>.</div>
      </details>
      <div class="pub-links">
        <a class="resource-arxiv" href="https://arxiv.org/abs/2510.08818" title="arXiv 2510.08818" aria-label="arXiv 2510.08818" rel="noopener noreferrer"><i class="ai ai-arxiv" aria-hidden="true"></i>arXiv</a>
        <a class="resource-project" href="https://hukcc.github.io/D-CoDe/" rel="noopener noreferrer"><i class="fa-solid fa-globe" aria-hidden="true"></i>Project</a>
        <a class="resource-code" href="https://github.com/hukcc/D-CoDe" rel="noopener noreferrer"><i class="fa-brands fa-github" aria-hidden="true"></i>Code</a>
      </div>
    </div>
  </div>

  <div class="pub-item" id="pub-mft-vlm" data-status="published">
    <div class="pub-meta">
      <div class="pub-badge">ICLR 2027</div>
      <div class="pub-labels">
        <span class="pub-topic" data-area="training">Efficient Fine-Tuning</span>
      </div>
    </div>
    <div class="pub-content">
      <button type="button" class="pub-copy" data-url="/papers/mft-vlm/" aria-label="Copy link to Rethinking Fine-Tuning: Unlocking Hidden Capabilities in Vision-Language Models" title="Copy paper link"><i class="fa-solid fa-link" aria-hidden="true"></i></button>
      <div class="pub-title"><a href="https://openreview.net/forum?id=0gHEpzGMuS">Rethinking <span class="pub-term">Fine-Tuning</span>: Unlocking Hidden Capabilities in <span class="pub-term">Vision-Language</span>&nbsp;Models</a></div>
      <div class="pub-authors">Mingyuan&nbsp;Zhang, Yue&nbsp;Bai, Yifan&nbsp;Wang, <strong>Yiyang&nbsp;Huang</strong>, Yun&nbsp;Fu</div>
    </div>
    <div class="pub-body" data-figure="full">
      <button type="button" class="pub-thumb-link" aria-label="Enlarge figure for Rethinking Fine-Tuning: Unlocking Hidden Capabilities in Vision-Language Models" aria-haspopup="dialog">
        <img class="pub-thumb-img" width="1464" height="647" loading="lazy" decoding="async" src="/images/pub_mft_vlm.png" alt="Thumbnail: Rethinking Fine-Tuning for VLMs paper" onerror="this.style.display='none'">
        <span class="pub-zoom" aria-hidden="true"><i class="fa-solid fa-magnifying-glass-plus"></i></span>
        <img class="pub-thumb-preview" width="1464" height="647" loading="lazy" decoding="async" src="/images/pub_mft_vlm.png" alt="" aria-hidden="true" role="presentation">
      </button>
    </div>
    <div class="pub-actions">
      <details class="pub-summary">
        <summary>TL;DR</summary>
        <div class="pub-tldr">Mask <span class="pub-term">Fine-Tuning</span> (MFT) adapts a vision-language model to a new task while keeping its pretrained weights frozen. It learns a binary mask that switches off selected connections in the projector and language model. The resulting <strong>task-specific subnetworks</strong> outperformed both LoRA and full fine-tuning on <span class="pub-phrase">multiple benchmarks.</span></div>
      </details>
      <div class="pub-links">
        <a class="resource-paper" href="https://openreview.net/forum?id=0gHEpzGMuS" rel="noopener noreferrer"><i class="fa-regular fa-file-lines" aria-hidden="true"></i>OpenReview</a>
      </div>
    </div>
  </div>

  <div class="pub-item" id="pub-streamvlm" data-status="under-review">
    <div class="pub-meta">
      <div class="pub-badge">Under review</div>
      <div class="pub-labels">
        <span class="pub-topic" data-area="video">Efficient Video Understanding</span>
      </div>
    </div>
    <div class="pub-content">
      <button type="button" class="pub-copy" data-url="/papers/streamvlm/" aria-label="Copy link to StreamVLM: Adapting Offline Vision-Language Models for Streaming Understanding" title="Copy paper link"><i class="fa-solid fa-link" aria-hidden="true"></i></button>
      <div class="pub-title"><a href="/papers/streamvlm/">StreamVLM: Adapting Offline <span class="pub-term">Vision-Language</span>&nbsp;Models for Streaming&nbsp;Understanding</a></div>
      <div class="pub-authors">Hailing&nbsp;Wang, Jianglin&nbsp;Lu, Xu&nbsp;Ma, <strong>Yiyang&nbsp;Huang</strong>, Yun&nbsp;Fu</div>
    </div>
    <div class="pub-body" data-figure="full">
      <button type="button" class="pub-thumb-link" aria-label="Enlarge figure for StreamVLM: Adapting Offline Vision-Language Models for Streaming Understanding" aria-haspopup="dialog">
        <img class="pub-thumb-img" width="2544" height="872" loading="lazy" decoding="async" src="/images/pub_streamvlm.png" alt="Thumbnail: StreamVLM paper" onerror="this.style.display='none'">
        <span class="pub-zoom" aria-hidden="true"><i class="fa-solid fa-magnifying-glass-plus"></i></span>
        <img class="pub-thumb-preview" width="2544" height="872" loading="lazy" decoding="async" src="/images/pub_streamvlm.png" alt="" aria-hidden="true" role="presentation">
      </button>
    </div>
    <div class="pub-actions">
      <details class="pub-summary">
        <summary>TL;DR</summary>
        <div class="pub-tldr">StreamVLM adapts offline vision-language models to answer questions as a video unfolds. It uses optical flow to divide the incoming video into events and stores their representations in the KV&nbsp;cache. When a question arrives, <strong>nearest-neighbor search</strong> retrieves relevant past events so the model can interpret the current frame in context.</div>
      </details>
    </div>
  </div>

</div>

<div>
  <dialog id="figure-viewer" aria-label="Paper figure">
    <a class="figure-original" target="_blank" rel="noopener noreferrer">Full size <span aria-hidden="true">↗</span></a>
    <button type="button" aria-label="Close figure">×</button>
    <img alt="">
  </dialog>
</div>

<section class="detail-card exp-card" aria-labelledby="experience">
<h1 id="experience"><i class="fa-solid fa-briefcase" aria-hidden="true"></i>Experience</h1>
<div class="exp-list">
  <div class="exp-item" id="northeastern">
    <div class="exp-media">
      <img src="/images/neu.png" alt="Northeastern University">
    </div>
    <div class="exp-org">Northeastern University <span class="exp-location"><i class="fa-solid fa-location-dot" aria-hidden="true"></i>Boston, MA</span></div>
    <div class="exp-entries">
      <div class="exp-entry">
        <div class="exp-role">
          <span>Ph.D. in Computer Engineering</span>
          <span class="exp-date"><time datetime="2024-09">Sep. 2024</time> – Present <span class="exp-expected">(expected <time datetime="2029-05">May 2029</time>)</span></span>
        </div>
        <div class="exp-supervisor"><span class="exp-lab"><a href="https://fulab.sites.northeastern.edu/">SMILE Lab</a></span>Advisor: <a href="https://www1.ece.neu.edu/~yunfu/">Prof. Yun Raymond Fu</a></div>
      </div>
    </div>
  </div>
  <div class="exp-item" id="adobe-2026">
    <div class="exp-media">
      <img src="/images/Adobe.png" alt="Adobe Research">
    </div>
    <div class="exp-org" id="adobe-2025"><a href="https://research.adobe.com/">Adobe Research</a> <span class="exp-location"><i class="fa-solid fa-location-dot" aria-hidden="true"></i>San Jose, CA</span></div>
    <div class="exp-entries">
      <div class="exp-entry">
        <div class="exp-role">
          <span>Research Intern</span>
          <span class="exp-date"><time datetime="2026-05">May 2026</time> – <time datetime="2026-11">Nov. 2026</time></span>
        </div>
        <div class="exp-supervisor">Mentors: <a href="https://scholar.google.com/citations?user=lwlYARMAAAAJ&hl">Zhaowen Wang</a> and <a href="https://shramanpramanick.github.io/">Shraman Pramanick</a></div>
      </div>
      <div class="exp-entry">
        <div class="exp-role">
          <span>Research Intern</span>
          <span class="exp-date"><time datetime="2025-05">May 2025</time> – <time datetime="2025-11">Nov. 2025</time></span>
        </div>
        <div class="exp-supervisor">Mentors: <a href="https://scholar.google.com/citations?user=lwlYARMAAAAJ&hl">Zhaowen Wang</a>, <a href="https://sjenni.github.io/">Simon Jenni</a>, and <a href="https://jshi31.github.io/jingshi/">Jing Shi</a></div>
      </div>
    </div>
  </div>
  <div class="exp-item">
    <div class="exp-media">
      <img src="/images/Kyoto University Emblem.svg" alt="Kyoto University">
    </div>
    <div class="exp-org"><a href="https://www.kyoto-u.ac.jp/en">Kyoto University</a> <span class="exp-location"><i class="fa-solid fa-location-dot" aria-hidden="true"></i>Kyoto, Japan</span></div>
    <div class="exp-entries">
      <div class="exp-entry">
        <div class="exp-role">
          <span>Visiting Student</span>
          <span class="exp-date"><time datetime="2023-09">Sep. 2023</time> – <time datetime="2024-03">Mar. 2024</time></span>
        </div>
        <div class="exp-supervisor">Advisor: <a href="https://kdb.iimc.kyoto-u.ac.jp/profile/en.a61c204316cdb5fc.html#display-items_basic-information">Prof. Takatsune Kumada</a></div>
      </div>
    </div>
  </div>
  <div class="exp-item">
    <div class="exp-media">
      <img src="/images/xdu.png" alt="Xidian University">
    </div>
    <div class="exp-org"><a href="https://en.xidian.edu.cn/">Xidian University</a> <span class="exp-location"><i class="fa-solid fa-location-dot" aria-hidden="true"></i>Xi’an, China</span></div>
    <div class="exp-entries">
      <div class="exp-entry">
        <div class="exp-role">
          <span>M.S. in Computer Science</span>
          <span class="exp-date"><time datetime="2021-09">Sep. 2021</time> – <time datetime="2024-06">Jun. 2024</time></span>
        </div>
        <div class="exp-supervisor">Advisor: <a href="https://web.xidian.edu.cn/xliang/en/index.html">Prof. Xuefeng Liang</a></div>
      </div>
      <div class="exp-entry">
        <div class="exp-role">
          <span>B.Eng. in Intelligence Science and Technology</span>
          <span class="exp-date"><time datetime="2017-09">Sep. 2017</time> – <time datetime="2021-06">Jun. 2021</time></span>
        </div>
      </div>
    </div>
  </div>
</div>
</section>

<div class="profile-details">
  <div class="detail-grid">
    <section class="detail-card review-card" aria-labelledby="academic-service">
      <h1 id="academic-service"><i class="fa-solid fa-book-open" aria-hidden="true"></i>Academic Service</h1>
      <div class="review-conferences">
        <strong>Conference Reviewer</strong>
        <div>NeurIPS, ICLR, CVPR, ACL, <span>EMNLP, WWW</span></div>
      </div>
      <div class="review-journal">
        <strong>Journal Reviewer</strong>
        <a href="https://dl.acm.org/journal/tkdd" rel="noopener noreferrer">ACM TKDD</a>
      </div>
    </section>

    <section class="detail-card awards-card" aria-labelledby="honors-awards">
      <h1 id="honors--awards"><i class="fa-solid fa-award" aria-hidden="true"></i><span id="honors-awards">Honors &amp; Awards</span></h1>
      <ul class="awards-list">
        <li>
          <time datetime="2022">2022</time>
          <div><strong>Outstanding Student</strong><span>Xidian University</span></div>
        </li>
        <li>
          <time datetime="2021">2021</time>
          <div><strong>National Scholarship for Graduate Students</strong><span>China <b class="award-rank">Top 1%</b></span></div>
        </li>
        <li>
          <time datetime="2021">2021</time>
          <div><strong>Undergraduate Computer Design Competition</strong><span>1st Prize · National Level · China</span></div>
        </li>
        <li>
          <time datetime="2019">2019</time>
          <div><strong>RoboMaster National Robotics Competition</strong><span>2nd Prize · China</span></div>
        </li>
        <li>
          <time datetime="2019">2019</time>
          <div><strong>ICRA AI Challenge</strong><span>3rd Prize</span></div>
        </li>
      </ul>
    </section>

    <section class="detail-card teaching-card" aria-labelledby="teaching-experience">
      <h1 id="teaching-experience"><i class="fa-solid fa-graduation-cap" aria-hidden="true"></i>Teaching Experience</h1>
      <div class="course">
        <div class="course-line"><strong>DS 5020 · TA</strong><span>Spring &amp; Fall 2026</span></div>
        <div>Fundamentals of Linear Algebra and Probability</div>
      </div>
      <div class="course">
        <div class="course-line"><strong>DS 5110 · TA</strong><span>Fall 2025</span></div>
        <div>Essentials of Data Science</div>
      </div>
    </section>

    <section class="detail-card contact-card" aria-labelledby="contact">
      <h1 id="contact"><i class="fa-solid fa-envelope" aria-hidden="true"></i>Contact</h1>
      <div class="contact-emails">
        <span><a href="mailto:huang.yiyan@northeastern.edu">huang.yiyan@northeastern.edu</a></span>
        <span><a href="mailto:yiyang.huang.hukcc@gmail.com">yiyang.huang.hukcc@gmail.com</a></span>
      </div>
      <div class="contact-wechat"><strong>WeChat</strong> hukcc369</div>
    </section>
  </div>
</div>

<style>
/* Inter 4.001, Latin subset of rsms/inter (OFL in assets/fonts/inter/). */
@font-face {
  font-family: Inter;
  src: url("/assets/fonts/inter/inter-latin.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

/* Material Theme Lighter and Material Theme (default).
   Source palette: shikijs/textmate-grammars-themes, material-theme[-lighter].
   Light text colors are darkened where needed for contrast on card backgrounds. */
:root {
  color-scheme: light;
  --home-width: 76rem;
  --global-bg-color: #FAFAFA;
  --global-text-color: #37474F;
  --global-text-color-light: #536D79;
  --global-link-color: #267277;
  --global-link-color-hover: #1B5155;
  --global-border-color: #CFD8DC;
  --home-heading: #263238;
  --home-surface: #FFFFFF;
  --home-accent: #E4F4F3;
  --home-wash: #EFF1F2;
  --home-rule: #E0E6E8;
  --home-focus: #339CA3;
  --home-shadow: 0 1px 4px rgba(38,50,56,.04);
  --card-hover: #FAFDFD;
  --card-shadow: rgba(38,50,56,.10);
  --card-line: #39ADB5;
  --topic-agents: #7043A6;
  --topic-training: #3759A9;
  --topic-video: #386938;
  --topic-trust: #905400;
  --link-arxiv: #A33254;
  --link-project: #006B63;
  --link-code: #3D4C61;
  --link-review: #325D98;
  --scroll-thumb: #90A4AE;
  --selection: #80CBC440;
  --material-accent: #39ADB5;

  --callout-bg: #FBF1E2;
  --callout-text: #7A4F10;
  --callout-line: #E2931D;
  --pin-bg: #80CBC4;
  --pin-text: #263238;
  --pin-hover: #DAF0EE;
  --date-bg: #F0F3F8;
  --date-text: #4E6893;
  --badge-bg: #E9EEF5;
  --badge-text: #315E9E;
  --preprint-bg: #F4EAFB;
  --preprint-text: #933ACD;
  --review-bg: #EFF1F2;
  --review-text: #536D79;
  --tldr-line: #9CD6DA;

  --work-bg: #FFE2DC;
  --work-ink: #A42420;
  --work-border: #E57563;
}
html[data-theme="dark"] {
  color-scheme: dark;
  --global-bg-color: #263238;
  --global-text-color: #EEFFFF;
  --global-text-color-light: #BED3DB;
  --global-link-color: #80CBC4;
  --global-link-color-hover: #EEFFFF;
  --global-border-color: #465A64;
  --home-heading: #EEFFFF;
  --home-surface: #303C41;
  --home-accent: #33474C;
  --home-wash: #222D32;
  --home-rule: #424F53;
  --home-focus: #80CBC4;
  --home-shadow: none;
  --card-hover: #344448;
  --card-shadow: rgba(0,0,0,.24);
  --card-line: #80CBC4;
  --topic-agents: #D9B7FF;
  --topic-training: #A8C5FF;
  --topic-video: #B8E69C;
  --topic-trust: #FFD183;
  --link-arxiv: #FFA9BB;
  --link-project: #84E1CE;
  --link-code: #D4DFEF;
  --link-review: #9FD6FF;
  --scroll-thumb: #6c8692;
  --selection: #80CBC420;
  --material-accent: #80CBC4;

  --callout-bg: #3D433E;
  --callout-text: #FFCB6B;
  --callout-line: #FFCB6B;
  --pin-bg: #80CBC4;
  --pin-text: #263238;
  --pin-hover: #374E52;
  --date-bg: #263243;
  --date-text: #82AAFF;
  --badge-bg: #2B394D;
  --badge-text: #9BBEFF;
  --preprint-bg: #393348;
  --preprint-text: #C792EA;
  --review-bg: #3A484E;
  --review-text: #B2CCD6;
  --tldr-line: #6097AD;

  --work-bg: #512A28;
  --work-ink: #FFD0BA;
  --work-border: #F78C6C;
}
html { scrollbar-gutter: stable; }
::selection { color: var(--home-heading); background: var(--selection); }
html[data-theme="dark"] .exp-media img[alt$="University"] {
  background: radial-gradient(circle closest-side, #EEFFFF 97%, transparent 100%);
}

body, .masthead__inner-wrap, #main :is(h1, h2, h3), .sidebar :is(p, li, .author__urls-wrapper) {
  font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "PingFang SC", sans-serif;
}
body {
  -webkit-font-smoothing: antialiased;
  /* Use a normal-flow footer here instead of the theme's sticky-footer spacer. */
  padding-bottom: 0;
  margin-bottom: 0 !important;
}
body [hidden] { display: none !important; }
#main, .masthead__inner-wrap, .page__footer footer {
  max-width: var(--home-width);
  margin-inline: auto;
  padding-inline: 1.4rem;
}
#main { margin-top: 1.5rem; }
.masthead, .greedy-nav, .masthead__menu-item, .greedy-nav .hidden-links {
  background: var(--home-surface);
}
.masthead { box-shadow: var(--home-shadow); }
.masthead::after { display: none; }
.greedy-nav .masthead__menu-item a {
  color: var(--global-text-color);
  font-size: .9rem;
  font-weight: 500;
  margin-inline: .87rem;
}
.greedy-nav .masthead__menu-item--lg a {
  color: var(--home-heading);
  font-size: 1.08rem;
  font-weight: 680;
  letter-spacing: -.026em;
}
.greedy-nav .visible-links a:hover { color: var(--global-link-color); }
.greedy-nav .visible-links a::before { height: 2px; background: var(--material-accent); }
.greedy-nav button { background: transparent; }
.greedy-nav button .navicon, .greedy-nav button .navicon::before,
.greedy-nav button .navicon::after { background: var(--home-heading); height: 2px; }
.greedy-nav button.close .navicon { background: transparent; }
.greedy-nav .hidden-links { border-color: var(--global-border-color); border-radius: 8px; }
.greedy-nav .hidden-links a:hover { background: var(--home-wash); color: var(--global-link-color); }
.greedy-nav .hidden-links::after { border-bottom-color: var(--home-surface); }
.greedy-nav .visible-links #theme-toggle a { margin-right: 0; }
#main a, #main button { text-underline-offset: .16em; }
#main a { text-decoration: none; }
#main a:hover { text-decoration: underline; }
#main :is(.intro-block, .exp-list, .profile-details) a:hover { color: var(--global-link-color-hover); }
#main a:hover img { box-shadow: none; }
#main button { font-family: inherit; cursor: pointer; }
#main :focus-visible, .masthead :focus-visible {
  outline: 2px solid var(--home-focus);
  outline-offset: 3px;
}
#main :is(h1[id], .exp-item[id], .pub-item[id]),
#publications, #publications-google-scholar, #honors-awards, #pub-scout, #adobe-2025 {
  scroll-margin-top: 5rem;
}

.author__name [lang="zh-Hans"] {
  display: inline-block;
  font-size: .79em;
  font-weight: 450;
  letter-spacing: .025em;
  color: var(--global-text-color-light);
}
.sidebar .author__urls li { line-height: 1.55; }
.sidebar .author__urls .icon-pad-right {
  width: 1.25rem;
  padding: 0;
  margin: 0 .56rem 0 0;
  text-align: center;
  font-size: .87rem;
  color: var(--global-link-color);
  vertical-align: -.04em;
}
.sidebar .author__urls .ai-google-scholar { font-size: 1.03rem; }
#main .author__urls a {
  display: inline-flex;
  align-items: center;
  border-radius: 6px;
  padding: .22rem .4rem;
  margin: 0 0 0 -.4rem;
  color: var(--global-text-color);
  transition: background-color .16s ease, color .16s ease;
}
#main .author__urls a:is(:hover, :focus-visible) {
  background: var(--home-accent);
  color: var(--global-link-color-hover);
  text-decoration: none;
}
#main .copy-email {
  display: inline-grid;
  vertical-align: middle;
  place-items: center;
  width: 1.65rem;
  height: 1.65rem;
  padding: 0;
  margin-left: .12rem;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: var(--global-text-color-light);
  transition: background-color .16s ease, color .16s ease;
}
#main .copy-email:is(:hover, :focus-visible, .is-copied) {
  color: var(--global-link-color-hover);
  background: var(--home-accent);
}
.copy-email svg { width: .85rem; height: .85rem; }
.copy-email .copy-check, .copy-email.is-copied .copy-icon { display: none; }
.copy-email.is-copied .copy-check { display: block; }
.copy-status {
  position: fixed;
  bottom: max(1rem, env(safe-area-inset-bottom));
  left: 50%;
  transform: translateX(-50%);
  z-index: 1200;
  max-width: 94vw;
  overflow-wrap: anywhere;
  background: var(--home-heading);
  color: var(--home-surface);
  padding: .56rem .9rem;
  border-radius: 9px;
  box-shadow: var(--home-shadow);
  font-size: 14px;
}
.copy-status:empty { padding: 0; }

@media (min-width: 925px) {
  .greedy-nav .visible-links {
    display: flex;
    align-items: center;
    /* Leave room for the menu until the theme measures the links. */
    width: max-content;
    min-width: calc(100% - 5rem);
  }
  .greedy-nav button.hidden + .visible-links { min-width: calc(100% - 1px); }
  .greedy-nav .visible-links .masthead__menu-item--lg { margin-right: auto; padding-right: .6rem; }
  #main .page {
    box-sizing: border-box;
    width: calc(100% - 14.7rem);
    margin-left: auto;
    margin-right: 0;
    padding: 0;
    float: right;
  }
  #main .sidebar { width: 12.1rem; margin: 0; }
  .sidebar .author__avatar img {
    width: 10.35rem;
    height: 10.35rem;
    object-fit: cover;
    border-radius: 50%;
    border: 1px solid var(--global-border-color);
    padding: 4px;
    background: var(--home-surface);
    box-shadow: 0 3px 14px rgba(38,50,56,.09);
  }
  .sidebar .author__name {
    font-size: 1.15rem;
    font-weight: 680;
    letter-spacing: -.032em;
    line-height: 1.45;
    margin: .78rem 0 .25rem;
    color: var(--home-heading);
  }
  .sidebar .author__bio, .sidebar .author__urls li {
    color: var(--global-text-color-light);
    font-size: .82rem;
    line-height: 1.5;
  }
  .sidebar .author__bio { max-width: 11.1rem; margin: 0 0 .7rem; text-wrap: balance; }
  .sidebar .author__urls {
    width: 100%;
    padding: .5rem 0 0;
    z-index: auto;
  }
  .sidebar .author__urls li { display: block; margin: 0; padding: .04rem 0; }
  .sidebar .author__urls li.author__desktop { padding-block: .18rem; }
  .sidebar .author__urls li.author__desktop + li:not(.author__desktop) { margin-top: .47rem; }
  .sidebar .author__urls a { vertical-align: middle; }
}
@media (min-width: 925px) and (max-width: 1023px) {
  #main .sidebar { padding-top: 0 !important; }
}

/* Headings and introduction */
#main .page__title, #main .page__content h1 {
  display: flex;
  align-items: center;
  gap: .65rem;
  color: var(--home-heading);
  font-weight: 650;
  font-size: clamp(24px, 1.45rem, 26px);
  line-height: 1.3;
  letter-spacing: -.033em;
  margin: 1.22rem 0 .6rem;
}
#main .page__title { margin-top: -.24rem; }
#main .page__content :is(#news, #research, #experience) {
  font-weight: 680;
  font-size: clamp(25px, 1.45rem, 27px);
}
#main .section-link {
  display: inline-flex;
  align-items: center;
  gap: .34rem;
  padding: .22rem .62rem;
  background: var(--home-accent);
  border: 1px solid var(--tldr-line);
  border-radius: 7px;
  color: var(--global-link-color);
  font-size: .85rem;
  font-weight: 650;
  letter-spacing: normal;
  line-height: 1.35;
  white-space: nowrap;
}
#main .section-link:hover {
  background: var(--pin-hover);
  border-color: var(--material-accent);
  color: var(--global-link-color-hover);
  text-decoration: none;
}
.section-link .ai { font-size: 1.25em; }
#main .intro-block p {
  margin: 0 0 .58rem;
  line-height: 1.56;
  font-size: .97rem;
  text-wrap: pretty;
}
.intro-block strong { font-weight: 650; }
#main .intro-block p:last-of-type { margin-bottom: .38rem; }
#main .research-interests {
  margin: 0 0 .6rem;
  padding-left: 1.12rem;
  font-size: .9rem;
  line-height: 1.5;
}
#main .research-interests li { margin: .12rem 0; padding-left: .08rem; text-wrap: pretty; }
#main .research-interests li::marker { color: var(--material-accent); }
.research-interests strong { color: var(--home-heading); }
#main .research-interests a {
  color: var(--global-link-color);
  font-weight: 500;
  white-space: normal;
  font-size: inherit;
  text-decoration: underline dotted var(--material-accent);
  text-decoration-thickness: 1.4px;
  text-underline-offset: .2em;
}
#main .research-interests a:is(:hover, :focus-visible) {
  text-decoration-style: solid;
  text-decoration-color: currentColor;
  color: var(--global-link-color-hover);
}
.paper-peek {
  position: fixed;
  z-index: 1100;
  pointer-events: none;
  box-sizing: border-box;
  width: min(21rem, calc(100vw - 1.4rem));
  padding: .62rem .8rem;
  background: var(--home-surface);
  color: var(--global-text-color);
  border: 1px solid var(--global-border-color);
  border-radius: 9px;
  box-shadow: 0 7px 24px var(--card-shadow);
  font-size: .82rem;
  line-height: 1.38;
}
.paper-peek b { color: var(--global-link-color); display: block; margin-bottom: .23rem; }
@media (max-width: 600px) {
  #main .research-interests { font-size: .93rem; }
  #main .research-interests li { margin-block: .25rem; }
}
.intro-company { white-space: nowrap; }
.intro-company img { width: 1.05em; height: auto; vertical-align: -.1em; }

.intro-callout {
  margin-top: 0.5em;
  margin-bottom: 0.6em;
  padding: 0.5em 0.75em;
  background: var(--callout-bg);
  border-left: 4px solid var(--callout-line);
  border-radius: 0 6px 6px 0;
}

.intro-callout__text {
  display: block;
  text-wrap: balance;
  font-size: 0.9em;
  line-height: 1.5;
  color: var(--callout-text);
}

/* News Styles */
.news-wrapper {
  background: var(--home-wash);
  border: 1px solid var(--home-rule);
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 0.5em;
  box-shadow: var(--home-shadow);
}

.news-item {
  display: flex;
  align-items: center;
  padding: 0.4em 0.7em;
  margin: 0.3em 0.35em;
  background: var(--home-surface);
  border-radius: 8px;
  line-height: 1.4;
  gap: 0.5em;
}

.news-item--pinned {
  background: var(--home-accent);
  margin-bottom: 0.15em;
}

.news-scroll {
  max-height: 150px;
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: var(--scroll-thumb) transparent;
}

.news-scroll::-webkit-scrollbar {
  width: 4px;
}
.news-scroll::-webkit-scrollbar-track {
  background: transparent;
}
.news-scroll::-webkit-scrollbar-thumb {
  background: var(--scroll-thumb);
  border-radius: 4px;
}

a.news-item--link {
  text-decoration: none;
  color: inherit;
  cursor: pointer;
  transition: background 0.15s;
}
#main a.news-item--link:hover { text-decoration: none; }
#main .news-scroll:focus-visible, #main .news-item--link:focus-visible { outline-offset: -2px; }
a.news-item--link:hover {
  background: var(--home-accent);
}
a.news-item--link.news-item--pinned:hover {
  background: var(--pin-hover);
}

.news-item--pinned strong { font-weight: 650; }
.news-item--pinned > i { color: var(--global-link-color); font-size: 1rem; }
.news-item--pinned .news-text { text-wrap: pretty; }
@media (max-width: 720px), (min-width: 925px) and (max-width: 1040px) {
  .news-item--pinned .pin-description { display: none; }
}
.news-item--pinned .news-date {
  background: var(--pin-bg);
  color: var(--pin-text);
}

.news-date {
  flex-shrink: 0;
  font-weight: 700;
  color: var(--date-text);
  background: var(--date-bg);
  padding: 0.12em 0.45em;
  border-radius: 6px;
  font-variant-numeric: tabular-nums;
  font-size: 0.8em;
  white-space: nowrap;
}

.news-scroll .news-date { min-width: 6em; text-align: center; }
.news-text {
  flex: 1;
  min-width: 0;
  white-space: normal;
  overflow-wrap: anywhere;
  font-size: 0.88em;
}

.news-venue {
  font-weight: 600;
  color: var(--global-link-color);
}

@media (max-width: 600px) {
  .news-scroll {
    max-height: 130px;
    -webkit-overflow-scrolling: touch;
  }

  .news-item {
    padding: 0.35em 0.5em;
    gap: 0.4em;
  }

  .news-date {
    font-size: 0.75em;
  }

  .news-text {
    font-size: 0.84em;
  }
}

/* Selected publications */
.pub-heading { margin: 1.22rem 0 .6rem; }
#main .page__content .pub-heading h1 { margin: 0; }
#main .pub-note {
  margin: .22rem 0 0;
  font-size: .84rem;
  line-height: 1.4;
  color: var(--global-text-color-light);
  text-wrap: pretty;
}
#main .pub-note a {
  white-space: nowrap;
  font-weight: 700;
  color: var(--global-link-color);
}

.pub-grid {
  display: grid;
  --pub-min: 18.5rem;
  container: papers / inline-size;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, var(--pub-min)), 1fr));
  gap: clamp(12px, .75rem, 14px);
  align-items: start;
}
.pub-grid.is-packed {
  grid-template-columns: repeat(6, minmax(0, 1fr));
  grid-auto-rows: 2px;
  grid-auto-flow: row dense;
  row-gap: 0;
}
/* Keep each publication in the same column when its abstract opens. */
.pub-grid.is-packed > :nth-child(odd) { grid-column: 1 / span 3; }
.pub-grid.is-packed > :nth-child(even) { grid-column: 4 / span 3; }
@media (min-width: 1308px) {
  /* Give the wide opening figures a little more room on the left. */
  .pub-grid.is-packed {
    grid-template-columns: repeat(2, minmax(0, 1fr)) minmax(0, 1.2fr) minmax(0, .8fr) repeat(2, minmax(0, 1fr));
  }
}
@container papers (max-width: 43rem) {
  .pub-grid.is-packed > .pub-item { padding-inline: .65rem; }
}
@container papers (min-width: 52rem) {
  .pub-grid.is-packed > :nth-child(n+3) { padding-inline: .68rem; }
  .pub-grid.is-packed > :nth-child(3n+3) { grid-column: 1 / span 2; }
  .pub-grid.is-packed > :nth-child(3n+4) { grid-column: 3 / span 2; }
  .pub-grid.is-packed > :nth-child(3n+5) { grid-column: 5 / span 2; }
}
/* The global theme animates all properties on spans and images. Never animate
   type or figure dimensions while the page is finding its final layout. */
.pub-item :is(span, img, strong, i) { transition: none; }
.pub-item {
  min-width: 0;
  box-sizing: border-box;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: .4rem;
  padding: .64rem .84rem;
  border: 1px solid var(--home-rule);
  border-radius: 12px;
  box-shadow: var(--home-shadow);
  background: var(--home-surface);
  color: var(--global-text-color);
  transition: box-shadow .18s ease, border-color .18s ease, background-color .18s ease;
}
.pub-item:is(:hover, :focus-within) {
  background: var(--card-hover);
  border-color: var(--tldr-line);
  box-shadow: 0 2px 5px rgba(38,50,56,.035), 0 7px 20px var(--card-shadow);
}
.pub-item:target {
  border-color: var(--material-accent);
  box-shadow: 0 0 0 3px var(--home-accent), var(--home-shadow);
}
.pub-body { min-width: 0; }
#main .pub-thumb-link {
  display: block;
  position: relative;
  width: 100%;
  min-width: 0;
  box-sizing: border-box;
  margin: 0;
  padding: .12rem;
  appearance: none;
  cursor: zoom-in;
  border: 0;
  background: #fff;
  border-radius: 7px;
  box-shadow: 0 0 0 1px color-mix(in srgb, var(--home-rule) 64%, transparent);
  transition: box-shadow .15s ease;
}
#main .pub-thumb-link:is(:hover, :focus-visible) {
  box-shadow: 0 0 0 1px var(--material-accent);
}
.pub-thumb-img {
  display: block;
  height: auto;
  border-radius: 5px;
}
/* Use the entire card column, preserving each diagram's native proportions. */
.pub-body[data-figure="full"] .pub-thumb-img {
  width: 100%;
  object-fit: contain;
}
/* Split at the original white gutters (source pixels). The viewer uses the whole image. */
#pub-grace { --panel-width: 1280; --upper: 603; --lower: 937; }
#pub-mason { --panel-width: 2134; --upper: 777; --lower: 1023; }
#main .pub-body[data-figure="panels"] .pub-thumb-link {
  display: flex;
  align-items: center;
  gap: .24rem;
}
.pub-body[data-figure="panels"] .pub-thumb-img,
.pub-thumb-panel {
  flex: var(--lower) 1 0px;
  min-width: 0;
  width: auto;
  max-height: none;
  height: auto;
  aspect-ratio: var(--panel-width) / var(--upper);
  object-fit: cover;
  object-position: top;
  border-radius: 3px;
}
.pub-thumb-panel {
  flex-grow: var(--upper);
  aspect-ratio: var(--panel-width) / var(--lower);
  object-position: bottom;
}
.pub-zoom {
  position: absolute;
  top: .35rem;
  right: .35rem;
  display: grid;
  place-items: center;
  width: 1.65rem;
  height: 1.65rem;
  font-size: .77rem;
  color: #fff;
  background: rgba(38,50,56,.88);
  border-radius: 50%;
  box-shadow: 0 1px 5px rgba(38,50,56,.16);
  visibility: hidden;
}
.pub-thumb-link:focus-visible .pub-zoom { visibility: visible; }
@media (hover: hover) {
  .pub-thumb-link:hover .pub-zoom { visibility: visible; }
}
.pub-thumb-preview {
  display: none;
  pointer-events: none;
  position: absolute;
  z-index: 12;
  width: auto;
  height: auto;
  max-height: min(52vh, calc(100vh - 100px));
  background: white;
  border-radius: 5px;
  box-shadow: 0 6px 25px rgba(0,0,0,.22);
}
@media (hover: hover) and (min-width: 901px) {
  .pub-zoom:hover + .pub-thumb-preview { display: block; }
}
.pub-item[data-status="published"] .pub-badge {
  font-weight: 740;
  font-variant-numeric: tabular-nums;
  letter-spacing: .01em;
}
.pub-item[data-status="published"] .pub-badge::before { box-shadow: 0 0 0 .16rem var(--badge-bg); }
.pub-item[data-status="preprint"] .pub-badge {
  --badge-bg: var(--preprint-bg);
  --badge-text: var(--preprint-text);
}
.pub-item[data-status="under-review"] .pub-badge {
  --badge-bg: var(--review-bg);
  --badge-text: var(--review-text);
}
/* Give the status and topics separate rows at every card width. */
.pub-meta {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  row-gap: .2rem;
  container: metadata / inline-size;
}
.pub-labels {
  display: flex;
  justify-content: flex-start;
  align-items: center;
  flex-wrap: wrap;
  gap: .2rem .26rem;
  min-width: 0;
}
.pub-badge {
  justify-self: start;
  display: inline-flex;
  align-items: center;
  gap: .34rem;
  font-size: max(12px, .71rem);
  line-height: 1.5;
  color: var(--badge-text);
  font-weight: 700;
  white-space: nowrap;
}
.pub-badge::before {
  content: "";
  width: .46rem;
  height: .46rem;
  border-radius: 50%;
  background: currentColor;
  box-shadow: 0 0 0 .14rem var(--badge-bg);
  margin-left: .14rem;
}
.pub-term { white-space: nowrap; }
.pub-title {
  font-size: clamp(17px, .97rem, 18px);
  line-height: 1.33;
  font-weight: 620;
  letter-spacing: -.019em;
  color: var(--home-heading);
  overflow-wrap: anywhere;
  text-wrap: balance;
}
.pub-authors {
  margin-top: .18rem;
  font-size: 14px;
  line-height: 1.44;
  letter-spacing: -.016em;
  word-spacing: -.02em;
  color: var(--global-text-color-light);
  color: color-mix(in srgb, var(--global-text-color-light) 94%, var(--home-surface));
  overflow-wrap: anywhere;
  text-wrap: wrap;
}
#main .pub-title a { color: inherit; }
#main .pub-title a:is(:hover, :focus-visible) { color: var(--global-link-color); }
.pub-copy {
  float: right;
  display: grid;
  place-items: center;
  width: 28px;
  height: 28px;
  margin: -4px -4px -2px 4px;
  border-radius: 7px;
  border: 0;
  padding: 0;
  background: transparent;
  color: var(--global-text-color-light);
  font-size: 13px;
}
.pub-copy:is(:focus-visible, :hover, .is-copied) {
  color: var(--global-link-color);
  background: var(--home-accent);
}
@media (hover: hover) and (pointer: fine) and (min-width: 721px) {
  .pub-item:not(:hover, :focus-within) .pub-copy:not(.is-copied) { opacity: 0; }
}
@media (prefers-reduced-motion: no-preference) {
  .pub-summary[open] .pub-tldr { animation: show-summary .16s ease-out; }
  @keyframes show-summary {
    from { opacity: .25; transform: translateY(-2px); }
  }
}
.pub-authors strong { color: var(--global-link-color); font-weight: 700; }
.pub-labels > span, .pub-links a {
  display: inline-flex;
  align-items: center;
  gap: .25rem;
  padding: .12rem .4rem;
  border-radius: 5px;
  font-size: .705rem;
  line-height: 1.5;
  font-weight: 600;
  max-width: 100%;
}
/* Topics use a fine outline. The Adobe badge keeps its stronger coral fill. */
.pub-topic[data-area="agents"]   { color: var(--topic-agents); }
.pub-topic[data-area="training"] { color: var(--topic-training); }
.pub-topic[data-area="video"]    { color: var(--topic-video); }
.pub-topic[data-area="trust"]    { color: var(--topic-trust); }
.pub-labels > span {
  font-size: 12px;
  min-height: 22px;
  box-sizing: border-box;
  text-align: center;
  padding: 2px .4em;
  border-radius: 6px;
  text-wrap: balance;
  background: var(--home-wash);
  background: color-mix(in srgb, currentColor 7%, var(--home-surface));
  box-shadow: inset 0 0 0 1px color-mix(in srgb, currentColor 18%, var(--home-surface));
}
.pub-labels .internship-badge {
  white-space: nowrap;
  color: var(--work-ink);
  background: var(--work-bg);
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--work-border) 64%, var(--work-bg));
  font-weight: 600;
}
.internship-badge img { flex: none; width: 1.15em; height: auto; }
html[data-theme="dark"] .internship-badge img { filter: brightness(0) invert(1); }
/* Keep the summary toggle beside the resources until the reader opens it. */
.pub-actions {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: .4rem;
  container-type: inline-size;
}
.pub-summary { min-width: 0; }
.pub-summary summary {
  display: flex;
  align-items: center;
  gap: .46rem;
  min-height: 1.7rem;
  padding: .12rem .6rem;
  color: var(--global-link-color);
  background: var(--home-accent);
  border-radius: 7px;
  font-size: .75rem;
  font-weight: 700;
  line-height: 1.5;
  white-space: nowrap;
  cursor: pointer;
  list-style: none;
}
.pub-summary summary::-webkit-details-marker { display: none; }
.pub-summary summary::after {
  content: "";
  width: .45em;
  height: .45em;
  border: solid currentColor;
  border-width: 0 1.5px 1.5px 0;
  transform: translateY(-.1em) rotate(45deg);
}
.pub-summary summary:hover { color: var(--global-link-color-hover); background: var(--pin-hover); }
.pub-summary[open] {
  flex-basis: 100%;
  border-radius: 7px;
  background: var(--home-accent);
  background: color-mix(in srgb, var(--global-link-color) 7%, var(--home-surface));
  box-shadow: inset 3px 0 var(--tldr-line), inset 0 0 0 1px var(--home-rule);
}
.pub-summary[open] summary { background: transparent; }
.pub-summary[open] summary::after { transform: translateY(.1em) rotate(225deg); }
.pub-tldr {
  padding: .08rem .68rem .55rem;
  font-size: 14px;
  line-height: 1.47;
  letter-spacing: -.008em;
  text-wrap: pretty;
  font-variant-numeric: tabular-nums;
  text-align: justify;
  text-align-last: left;
  text-justify: inter-word;
  hyphens: auto;
  hyphenate-limit-chars: 9 4 4;
  overflow-wrap: anywhere;
}
.pub-tldr strong { font-weight: 650; color: var(--home-heading); }
/* Tinted pills distinguish clickable resources from the outlined topics. */
.resource-arxiv { --resource-ink: var(--link-arxiv); }
.resource-project, .resource-browser { --resource-ink: var(--link-project); }
.resource-code { --resource-ink: var(--link-code); }
.resource-paper { --resource-ink: var(--link-review); }
.pub-links {
  display: flex;
  margin-inline-start: auto;
  flex-wrap: wrap;
  gap: .36rem .42rem;
}
#main .pub-links a {
  color: var(--resource-ink, var(--global-link-color));
  background: var(--home-wash);
  background: color-mix(in srgb, currentColor 10%, var(--home-surface));
  box-shadow: inset 0 0 0 1px color-mix(in srgb, currentColor 14%, var(--home-surface));
  padding-inline: .66rem;
  border-radius: 999px;
  white-space: nowrap;
  gap: .36rem;
  font-weight: 600;
  min-height: 1.7rem;
  transition: background-color .15s ease, box-shadow .15s ease;
}
.pub-links a i {
  display: inline-grid;
  place-items: center;
  flex: none;
  width: 1em;
  height: 1em;
  font-size: 1.08em;
  line-height: 1;
}
.pub-links a .ai-arxiv::before { font-size: 1.15em; }
#main .pub-links a:is(:hover, :focus-visible) {
  text-decoration: none;
  background: color-mix(in srgb, currentColor 16%, var(--home-surface));
  box-shadow: inset 0 0 0 1px currentColor;
}
@media (max-width: 720px) {
  .pub-grid { --pub-min: 19.5rem; }
  .pub-item { padding: .58rem .7rem; }
  .pub-phrase { white-space: nowrap; }
  .pub-authors { font-size: 14.5px; }
  #main .pub-links a, .pub-summary summary { font-size: 12px; }
  @container (min-width: 330px) {
    #main .pub-links a, .pub-summary summary { font-size: 12.5px; }
  }
  .pub-summary summary, #main .pub-links a { min-height: 2rem; }
}
@media (max-width: 480px) {
  /* On short lines, justification stretches the spaces before model names. */
  .pub-tldr { text-align: start; hyphens: manual; }
  #main .pub-note { text-wrap: balance; }
}
@container (max-width: 455px) {
  .browser-prefix { display: none; }
}
@container (max-width: 390px) {
  .repo-suffix { display: none; }
  .pub-links { gap: .3rem; }
  #main .pub-links a { padding-inline: .46rem; gap: .27rem; }
}
@container (max-width: 320px) {
  .pub-summary summary { padding-inline: .44rem; gap: .35rem; }
  #main .pub-links a { padding-inline: .36rem; }
}
@media (min-width: 721px) {
  @container (max-width: 335px) {
    .pub-summary summary, #main .pub-links a { font-size: 12px; padding-inline: .42rem; }
  }
}
@container (max-width: 292px) {
  .pub-links:has(a:nth-child(3)) .ai-arxiv { display: none; }
}
@container metadata (max-width: 315px) {
  .pub-badge { font-size: 12px; gap: .3rem; }
  .pub-labels { gap: .18rem; }
  .pub-labels > span { padding-inline: .32em; font-size: 11.5px; letter-spacing: -.012em; }
}
@container metadata (max-width: 300px) {
  .pub-labels > span { padding-inline: .25em; letter-spacing: -.02em; }
  #pub-grace .pub-labels .internship-badge { gap: .18rem; }
}
@container metadata (max-width: 275px) {
  .pub-labels > span { font-size: 11px; padding-inline: .22em; letter-spacing: -.028em; }
}

#figure-viewer {
  padding: 0;
  max-width: 95vw;
  max-height: 92vh;
  border: 0;
  border-radius: 10px;
  background: white;
  box-shadow: 0 16px 60px rgba(0,0,0,.22);
}
#figure-viewer:not([open]) { display: none; }
#figure-viewer::backdrop { background: rgba(23,33,37,.78); }
#figure-viewer img { display: block; max-width: 94vw; max-height: 90vh; width: auto; height: auto; object-fit: contain; padding: 2.6rem .75rem .75rem; }
#main #figure-viewer .figure-original {
  position: absolute;
  top: .53rem;
  left: .9rem;
  padding: .2rem 0;
  color: #267277;
  font-size: 14px;
  font-weight: 600;
}
#figure-viewer button {
  position: absolute;
  right: .5rem;
  top: .4rem;
  font-size: 1.3rem;
  width: 1.8rem;
  height: 1.8rem;
  line-height: 1;
  border-radius: 50%;
  color: #263238;
  background: #EEEEEE;
  border: 0;
}
html:has(#figure-viewer[open]) { overflow: hidden; }

/* Experience */
.exp-card { margin-top: clamp(12px, .75rem, 14px); }
.exp-list {
  container: roles / inline-size;
  display: grid;
  gap: .4rem;
}
.exp-item + .exp-item {
  border-top: 1px solid var(--home-rule);
  padding-top: .4rem;
}
.detail-card {
  border: 1px solid var(--home-rule);
  border-radius: 12px;
  background: var(--home-surface);
  box-shadow: var(--home-shadow);
}
.exp-item {
  display: grid;
  grid-template-columns: 2.15rem minmax(0, 1fr);
  grid-template-areas: "logo org" "logo roles";
  align-items: start;
  gap: .1rem .62rem;
}
.exp-item:is(:target, :focus-within) .exp-org { color: var(--global-link-color); }
.exp-media {
  grid-area: logo;
  display: grid;
  place-items: center;
  aspect-ratio: 1;
  margin-top: .12rem;
}
.exp-media img {
  display: block;
  width: 100%;
  height: auto;
  object-fit: contain;
}
.exp-media img[alt="Adobe Research"] { width: 82%; }
.exp-org {
  grid-area: org;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: .08rem .62rem;
  font-size: 15.5px;
  font-weight: 680;
  letter-spacing: -.017em;
  line-height: 1.3;
  color: var(--home-heading);
}
.exp-org > a { color: inherit; }
.exp-location {
  font-size: 13px;
  font-weight: 400;
  letter-spacing: normal;
  color: var(--global-text-color-light);
}
.exp-location i { margin-right: .34em; font-size: .9em; }
.exp-entries { grid-area: roles; }
.exp-role {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: baseline;
  gap: .12rem .7rem;
  font-size: 14.5px;
  line-height: 1.4;
  font-weight: 500;
  color: var(--global-text-color);
}
.exp-expected {
  white-space: nowrap;
  font-size: .93em;
  font-weight: 400;
  color: var(--global-text-color-light);
}
.exp-date {
  color: var(--date-text);
  font-size: 13.5px;
  font-weight: 600;
  font-variant-numeric: lining-nums tabular-nums;
  white-space: nowrap;
  transition: none;
}
#northeastern .exp-date { color: var(--global-link-color); white-space: normal; }
.exp-supervisor {
  margin-top: .06rem;
  font-size: 14px;
  line-height: 1.4;
  color: var(--global-text-color-light);
}
#adobe-2026 .exp-role > span:first-child { color: var(--home-heading); font-weight: 620; }
#adobe-2026 .exp-entry::after { background: var(--global-link-color); }
.exp-supervisor a { color: var(--global-link-color); }
.exp-lab { font-weight: 600; }
.exp-lab::after {
  content: "·";
  margin-inline: .45em;
  color: var(--global-text-color-light);
}
/* Connect consecutive roles only within a shared institution. */
.exp-entry:not(:only-child) {
  position: relative;
  padding-left: .89rem;
}
.exp-entry:not(:last-child) { padding-bottom: .4rem; }
.exp-entry:not(:last-child)::before {
  content: "";
  position: absolute;
  left: .2rem;
  top: .6rem;
  height: 100%;
  width: 1px;
  background: var(--tldr-line);
}
.exp-entry:not(:only-child)::after {
  content: "";
  position: absolute;
  top: .4rem;
  left: 0;
  width: .4rem;
  height: .4rem;
  background: var(--card-line);
  border-radius: 50%;
  box-shadow: 0 0 0 2px var(--home-surface);
}
@container roles (min-width: 760px) {
  .exp-item {
    grid-template-columns: 2.15rem minmax(202px, 23%) minmax(0, 1fr);
    grid-template-areas: "logo org roles";
  }
  .exp-org { flex-direction: column; }
  .exp-media { align-self: center; margin-top: 0; }
}
@container roles (max-width: 580px) {
  .exp-item {
    grid-template-areas: "logo org" "roles roles";
    align-items: center;
    row-gap: .24rem;
  }
  .exp-media { margin: 0; }
  .exp-org { flex-direction: column; }
  .exp-role { font-size: 14px; }
  .exp-date { font-size: 13px; }
  .exp-role > span:first-child, .exp-supervisor { text-wrap: balance; }
  .exp-supervisor a { white-space: nowrap; }
  .exp-entry:not(:last-child) { padding-bottom: .46rem; }
}
@container roles (max-width: 302px) {
  .exp-lab { display: block; }
  .exp-lab::after { content: none; }
}

/* The sidebar changes the usable column width at the desktop breakpoint. */
.profile-details {
  container-type: inline-size;
  margin-top: clamp(12px, .75rem, 14px);
}
.detail-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: clamp(12px, .75rem, 14px);
}
.detail-card {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: .36rem;
  padding: .64rem .86rem;
  font-size: 14px;
  line-height: 1.45;
  color: var(--global-text-color);
  overflow-wrap: anywhere;
}
#main .page__content .detail-card h1 {
  margin: 0 0 .08rem;
  font-size: 18px;
  font-weight: 680;
  line-height: 1.32;
  gap: .46rem;
  letter-spacing: -.025em;
}
#main .page__content .exp-card #experience i { font-size: .78em; }
.detail-card h1 i {
  color: var(--global-link-color);
  font-size: 15px;
  width: 1.2em;
  text-align: center;
}
.detail-card strong { color: var(--home-heading); font-weight: 560; }
.review-journal, .course + .course {
  border-top: 1px solid var(--home-rule);
  padding-top: .33rem;
}
.review-conferences span { display: inline-block; }
.review-conferences div, .course-line + div { margin-top: .08rem; text-wrap: pretty; }
.course-line, .review-journal {
  display: flex;
  align-items: baseline;
  flex-wrap: wrap;
  gap: .05rem .65rem;
}
.course-line { justify-content: space-between; }
.course-line span, .awards-list time {
  font-size: 13px;
  color: var(--date-text);
  font-variant-numeric: tabular-nums;
  font-weight: 580;
  white-space: nowrap;
}
.awards-list {
  flex: 1;
  display: grid;
  align-content: stretch;
  list-style: none;
  padding: 0;
  margin: 0;
}
#main .awards-list li {
  display: grid;
  grid-template-columns: max-content minmax(0, 1fr);
  align-items: baseline;
  gap: .72rem;
  margin: 0;
  padding: .29rem 0;
  align-content: center;
  text-wrap: pretty;
}
#main .awards-list li:first-child { padding-top: 0; }
#main .awards-list li:last-child { padding-bottom: 0; }
.awards-list li + li { border-top: 1px solid var(--home-rule); }
.awards-list strong { display: block; letter-spacing: -.008em; }
.awards-list span { color: var(--global-text-color-light); font-size: 13px; }
.award-rank {
  margin-inline-start: .3rem;
  padding: .06rem .32rem;
  color: var(--global-link-color);
  background: var(--home-accent);
  font-weight: 650;
  font-size: 12px;
  border-radius: 5px;
  white-space: nowrap;
}
.contact-card { gap: .3rem; padding-block: .62rem; }
.contact-emails { display: flex; flex-wrap: wrap; gap: .12rem .65rem; min-width: 0; }
.contact-emails > span { display: inline-flex; align-items: center; min-width: 0; max-width: 100%; }
.contact-emails .copy-email { flex: none; }
.contact-wechat { white-space: nowrap; }
.contact-wechat strong { margin-right: .22rem; }
@container (min-width: 700px) {
  .detail-grid {
    grid-template-columns: minmax(0, 43fr) minmax(0, 57fr);
    grid-template-areas: "service awards" "teaching awards" "contact contact";
  }
  .review-card { grid-area: service; }
  .awards-card { grid-area: awards; }
  .teaching-card { grid-area: teaching; }
  .contact-card { grid-area: contact; }
}
@container (width < 540px) {
  .contact-wechat { border-top: 1px solid var(--home-rule); padding-top: .32rem; }
}
@container (min-width: 540px) {
  .contact-card {
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
  }
}
@container (540px <= width < 810px) {
  .contact-emails {
    grid-area: 2 / 1 / 3 / -1;
    border-top: 1px solid var(--home-rule);
    padding-top: .32rem;
  }
}
@container (min-width: 810px) {
  .contact-card {
    grid-template-columns: auto 1px auto 1px auto;
    justify-content: space-between;
    column-gap: .22rem;
  }
  .contact-card::before, .contact-card::after {
    content: "";
    grid-area: 1 / 2;
    height: 1.24rem;
    background: var(--home-rule);
  }
  .contact-card::after { grid-column: 4; }
  #main .page__content .contact-card h1 { margin-bottom: 0; }
}
@container (max-width: 440px) {
  .detail-card { padding: .59rem .72rem; }
  .contact-emails { flex-direction: column; align-items: start; }
  #main .awards-list li { gap: .55rem; }
  .awards-list strong { text-wrap: balance; }
}
@media (max-width: 475px) {
  .exp-card { padding-inline: .72rem; }
}
@media (max-width: 900px) {
  .intro-callout { padding: .4em .6em; }
  .intro-callout__text { font-size: .88em; }
}
@media (max-width: 600px) {
  .intro-callout { padding: .35em .5em; margin-top: .4em; }
  .intro-callout__text { font-size: .84em; line-height: 1.45; }
}

.page__meta:empty { display: none; }
.page__footer {
  position: static;
  float: none;
  margin-top: .9rem;
  background: var(--home-wash);
  border: 0;
  color: var(--global-text-color-light);
}
.page__footer footer {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: .55rem 1rem;
  padding-block: .6rem;
  margin-top: 0;
  font-size: 13px;
  line-height: 1.5;
}
.page__footer footer::after, .page__footer footer::before,
.page__footer-follow li:has(> strong), .page__footer-follow li::before { display: none; }
.page__footer-copyright {
  font: inherit;
  order: -1;
  margin-right: auto;
}
.page__footer-follow ul { display: flex; gap: 1rem; }
.page__footer-follow li { padding: 0; font: inherit; text-transform: none; }
.page__footer-follow a, .page__footer footer > a { padding: 0; font-weight: 550; }
.page__footer footer .social-icons i { color: inherit; }
.page__footer footer a:hover { color: var(--global-link-color); }
@media (max-width: 860px) {
  .page__footer-copyright { flex-basis: 100%; text-wrap: balance; }
}

@media (max-width: 924px) {
  #main, .masthead__inner-wrap, .page__footer footer { padding-inline: 1.1rem; }
  #main { margin-top: 1.1rem; }
  #main .sidebar { margin: 0 0 1.1rem; }
  .sidebar .author__avatar { width: 3.75rem; }
  .sidebar .author__avatar img { width: 3.75rem; height: 3.75rem; object-fit: cover; border: 1px solid var(--global-border-color); }
  .sidebar .author__content { padding: 0 .7rem; vertical-align: middle; }
  .sidebar .author__name { font-size: 1.06rem; line-height: 1.35; margin-bottom: .18rem; }
  .sidebar .author__bio { font-size: .82rem; line-height: 1.35; }
  .sidebar .author__urls-wrapper > button {
    border: 1px solid var(--global-border-color);
    background: var(--home-surface);
    color: var(--global-link-color);
    border-radius: 6px;
    font-size: .82rem;
  }
  #main .sidebar { position: relative; z-index: 2; }
  .sidebar .author__urls { background: var(--home-surface); border-color: var(--global-border-color); z-index: 2; border-radius: 10px; }
  .sidebar .author__urls::after { border-bottom-color: var(--home-surface); }
  .sidebar .author__urls li { font-size: 14px; }
  #main .author__urls a { padding-block: .42rem; }
  #main .copy-email { height: 2rem; width: 2rem; }
  .greedy-nav .masthead__menu-item--lg { padding-right: .3rem; }
  .greedy-nav .masthead__menu-item--lg a { font-size: 1rem; }
  .greedy-nav .masthead__menu-item a { margin-right: .6rem; }
}
@media (max-width: 720px) {
  #main .page__title, #main .page__content h1 { font-size: 24px; gap: .65rem; }
  #main .page__content :is(#news, #research, #experience) { font-size: 24px; }
  #site-nav .hidden-links {
    width: min(13rem, calc(100vw - 2.4rem));
    max-height: calc(100dvh - 5.5rem);
    overflow-y: auto;
    overscroll-behavior: contain;
    border-radius: 12px;
    border-color: var(--home-rule);
    padding: .32rem;
    margin-top: .48rem;
    box-shadow: 0 6px 24px var(--card-shadow);
  }
  #site-nav .hidden-links::before, #site-nav .hidden-links::after { display: none; }
  #site-nav .hidden-links li { border: 0; padding: 0; }
  #site-nav .hidden-links a {
    margin: 0;
    padding: .6rem .75rem;
    min-height: 44px;
    display: flex;
    align-items: center;
    line-height: 1.35;
    border-radius: 7px;
    font-size: 15px;
  }
  #site-nav .hidden-links a:is(:hover, :focus-visible, [aria-current="location"]) {
    color: var(--global-link-color);
    background: var(--home-accent);
  }
  #main .intro-block p { font-size: 1rem; }
  #main .section-link { font-size: .86rem; }
}
@media (max-width: 404px) {
  #main .page__content #research { font-size: 22px; }
}
@media (max-width: 375px) {
  .greedy-nav .masthead__menu-item--lg a { font-size: .94rem; }
  #main .sidebar .author__avatar, #main .sidebar .author__avatar img { width: 3rem; height: 3rem; }
  .sidebar .author__content { padding-inline: .55rem; }
}
/* Navigation cues use the same accent in both color themes. */
.greedy-nav a[aria-current="location"] { color: var(--global-link-color); }
.greedy-nav .visible-links a[aria-current="location"]:not(:hover)::before {
  transform: scaleX(.56);
  transform-origin: center;
  border-radius: 2px;
}
.sidebar .author__urls .fa-envelope { color: var(--global-link-color); }
.sidebar .author__urls .ai-google-scholar { color: #436fb5; }
.sidebar .author__urls .fa-github { color: #424d55; }
.sidebar .author__urls .fa-linkedin { color: #146fa0; }
html[data-theme="dark"] .sidebar .author__urls .ai-google-scholar { color: #99baff; }
html[data-theme="dark"] .sidebar .author__urls .fa-github { color: #d4dfe4; }
html[data-theme="dark"] .sidebar .author__urls .fa-linkedin { color: #87ccf8; }
.news-wrapper { position: relative; }
.news-wrapper.can-scroll::after {
  content: "";
  position: absolute;
  inset: auto .6rem 0 0;
  height: .95rem;
  background: linear-gradient(transparent, var(--home-wash));
  pointer-events: none;
}
.detail-card, .news-wrapper {
  transition: box-shadow .18s ease, border-color .18s ease;
}
.detail-card:is(:hover, :focus-within), .news-wrapper:is(:hover, :focus-within) {
  border-color: var(--tldr-line);
  box-shadow: 0 2px 5px rgba(38,50,56,.035), 0 7px 20px var(--card-shadow);
}
.page__footer-copyright .site-credit { font-size: 12px; }
.page__footer-copyright .site-updated { color: var(--global-text-color); font-weight: 550; }
#back-to-top {
  position: fixed;
  right: max(.5rem, calc((100vw - 1480px) / 2));
  bottom: calc(.7rem + env(safe-area-inset-bottom));
  transition: color .16s ease, background-color .16s ease;
  z-index: 8;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  padding: 0;
  border: 1px solid var(--home-rule);
  background: var(--home-surface);
  box-shadow: 0 2px 10px var(--card-shadow);
  color: var(--global-link-color);
  cursor: pointer;
  font-size: 16px;
}
#back-to-top[hidden] { display: none; }
#back-to-top:is(:hover, :focus-visible) { background: var(--home-accent); border-color: var(--material-accent); }

@media (max-width: 1428px) and (min-width: 925px) {
  #back-to-top { left: 1.5rem; right: auto; }
}
@media (max-width: 924px) {
  /* Keep the floating control out of the way of narrow cards. */
  #back-to-top {
    width: 30px;
    height: 30px;
    right: 2px;
    bottom: calc(.35rem + env(safe-area-inset-bottom));
    font-size: 14px;
  }
}
@media (prefers-reduced-motion: reduce) {
  #main, .masthead, .pub-item, .news-wrapper, .detail-card, #main .author__urls a, #main .copy-email { animation: none; transition: none; }
}
</style>

<script>
(function () {
  const menu = document.querySelector('#site-nav > button');
  const dropdown = document.querySelector('#site-nav .hidden-links');
  if (menu && dropdown) {
    menu.setAttribute('aria-label', 'Navigation menu');
    dropdown.id = 'mobile-navigation';
    menu.setAttribute('aria-controls', dropdown.id);
    const syncMenu = () => menu.setAttribute('aria-expanded', String(!dropdown.classList.contains('hidden')));
    new MutationObserver(syncMenu).observe(dropdown, { attributes: true, attributeFilter: ['class'] });
    syncMenu();
    document.addEventListener('click', function (e) {
      if (!menu.contains(e.target) && !dropdown.classList.contains('hidden')) menu.click();
    });
    document.addEventListener('keydown', function (e) {
      if (e.key === 'Escape' && !dropdown.classList.contains('hidden')) {
        menu.click();
        menu.focus();
      }
    });
  }
  const theme = document.querySelector('#theme-toggle a');
  if (theme) {
    theme.removeAttribute('aria-labelledby');
    theme.setAttribute('aria-label', 'Toggle dark mode');
    theme.tabIndex = 0;
    theme.addEventListener('keydown', function (e) {
      if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); theme.click(); }
    });
  }

  /* Keep the original mailto links usable even without clipboard permission. */
  const copyStatus = document.createElement('div');
  copyStatus.className = 'copy-status';
  copyStatus.setAttribute('role', 'status');
  document.body.append(copyStatus);
  let statusTimer;
  document.querySelectorAll('.author__urls a[href^="mailto:"], .contact-emails a[href^="mailto:"]').forEach(link => {
    const address = link.href.slice(7);
    const copy = document.createElement('button');
    copy.type = 'button';
    copy.className = 'copy-email';
    copy.title = 'Copy email address';
    copy.setAttribute('aria-label', 'Copy ' + address);
    copy.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><g class="copy-icon"><rect x="8" y="8" width="13" height="13" rx="2"/><path d="M15 5V4a2 2 0 0 0-2-2H4a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h1"/></g><path class="copy-check" d="m4 12 5 5L20 6"/></svg>';
    let reset;
    copy.addEventListener('click', async event => {
      /* The theme also binds its mobile Follow toggle to all sidebar buttons. */
      event.stopImmediatePropagation();
      try {
        await navigator.clipboard.writeText(address);
      } catch {
        window.prompt('Copy email address', address);
        return;
      }
      clearTimeout(reset);
      clearTimeout(statusTimer);
      copy.classList.add('is-copied');
      copyStatus.textContent = 'Email address copied';
      reset = setTimeout(() => copy.classList.remove('is-copied'), 1800);
      statusTimer = setTimeout(() => { copyStatus.textContent = ''; }, 1800);
    });
    link.after(copy);
  });

  const cv = document.querySelector('.page__title a[href*="cv-yiyang.pdf"]');
  if (cv) {
    const title = cv.closest('h1');
    const label = title.textContent.split('[')[0].trim();
    const icon = document.createElement('i');
    icon.className = 'fa-regular fa-file-lines';
    icon.setAttribute('aria-hidden', 'true');
    cv.classList.add('section-link');
    cv.prepend(icon, ' ');
    title.replaceChildren(label, cv);
  }

  document.querySelectorAll('.pub-copy').forEach(button => {
    let reset;
    button.addEventListener('click', async () => {
      const url = new URL(button.dataset.url, location.origin).href;
      try {
        await navigator.clipboard.writeText(url);
      } catch {
        window.prompt('Copy paper link', url);
        return;
      }
      clearTimeout(reset);
      clearTimeout(statusTimer);
      button.classList.add('is-copied');
      const icon = button.querySelector('i');
      icon.classList.replace('fa-link', 'fa-check');
      copyStatus.textContent = 'Paper link copied';
      reset = setTimeout(() => {
        icon.classList.replace('fa-check', 'fa-link');
        button.classList.remove('is-copied');
      }, 1800);
      statusTimer = setTimeout(() => { copyStatus.textContent = ''; }, 1800);
    });
  });

  const news = document.querySelector('.news-scroll');
  if (news) {
    const updateFade = () => news.closest('.news-wrapper').classList.toggle(
      'can-scroll', news.scrollHeight - news.clientHeight - news.scrollTop > 2
    );
    news.addEventListener('scroll', updateFade, { passive: true });
    window.addEventListener('resize', updateFade);
    if (document.fonts) document.fonts.ready.then(updateFade);
    updateFade();
  }

  const topButton = document.createElement('button');
  topButton.id = 'back-to-top';
  topButton.type = 'button';
  topButton.hidden = true;
  topButton.setAttribute('aria-label', 'Back to top');
  topButton.innerHTML = '<i class="fa-solid fa-arrow-up" aria-hidden="true"></i>';
  document.body.append(topButton);
  topButton.addEventListener('click', () => {
    if (location.hash) history.replaceState(null, '', location.pathname + location.search);
    document.querySelector('.masthead__menu-item--lg a')?.focus({ preventScroll: true });
    window.scrollTo({ top: 0, behavior: matchMedia('(prefers-reduced-motion: reduce)').matches ? 'instant' : 'smooth' });
  });

  const sections = Array.from(document.querySelectorAll('#site-nav a[href*="#"]'))
    .map(link => ({ link, heading: document.getElementById(link.hash.slice(1)) }))
    .filter(entry => entry.heading);
  let activeSection, navFrame;
  function updateNav() {
    navFrame = 0;
    const end = window.scrollY + window.innerHeight >= document.documentElement.scrollHeight - 2;
    let current;
    for (const section of sections) {
      const top = section.heading.getBoundingClientRect().top;
      if (top <= 96 || end) current = section;
      if (end && section.link.hash === location.hash && top >= 0) break;
    }
    if (current !== activeSection) {
      if (activeSection) activeSection.link.removeAttribute('aria-current');
      if (current) current.link.setAttribute('aria-current', 'location');
      activeSection = current;
    }
    topButton.hidden = window.scrollY < Math.max(420, window.innerHeight * .75);
  }
  function scheduleNav() {
    if (!navFrame) navFrame = requestAnimationFrame(updateNav);
  }
  ['scroll', 'resize', 'load', 'hashchange'].forEach(event => window.addEventListener(event, scheduleNav, { passive: true }));
  updateNav();

  const peek = document.createElement('div');
  peek.className = 'paper-peek';
  peek.hidden = true;
  peek.setAttribute('aria-hidden', 'true');
  document.body.append(peek);
  let activeKeyword = null;

  function hidePeek() {
    activeKeyword = null;
    peek.hidden = true;
  }

  function positionPeek() {
    const rect = activeKeyword.getBoundingClientRect();
    const { clientWidth, clientHeight } = document.documentElement;
    const { offsetWidth: width, offsetHeight: height } = peek;
    const left = rect.left + (rect.width - width) / 2;
    const top = rect.top - height - 9;
    peek.style.left = Math.max(10, Math.min(left, clientWidth - width - 10)) + 'px';
    peek.style.top = Math.max(8, Math.min(top >= 70 ? top : rect.bottom + 9, clientHeight - height - 8)) + 'px';
  }

  document.querySelectorAll('.research-interests a[data-paper]').forEach(function (link) {
    const card = document.getElementById(link.hash.slice(1));
    if (!card) return;
    const badge = card.querySelector('.pub-badge');
    const title = card.querySelector('.pub-title');
    if (!badge || !title) return;
    link.setAttribute('aria-description', title.textContent.trim());
    /* Expand before the native anchor jump so the browser keeps its history
       and the selected card stays in its original column. */
    link.addEventListener('click', function (event) {
      if (event.defaultPrevented || event.button !== 0 || event.ctrlKey || event.metaKey ||
          event.shiftKey || event.altKey) return;
      const details = card.querySelector('details.pub-summary');
      if (details) details.open = true;
    });

    function showPeek() {
      const heading = document.createElement('b');
      heading.textContent = link.dataset.paper + ' · ' + badge.textContent.trim();
      peek.replaceChildren(heading, title.textContent.trim());
      activeKeyword = link;
      peek.hidden = false;
      positionPeek();
    }

    link.addEventListener('pointerenter', function (e) { if (e.pointerType === 'mouse') showPeek(); });
    link.addEventListener('focus', function () { if (link.matches(':focus-visible')) showPeek(); });
    ['pointerleave', 'blur', 'click'].forEach(function (event) {
      link.addEventListener(event, function () { if (activeKeyword === link) hidePeek(); });
    });
  });

  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') hidePeek(); });
  window.addEventListener('resize', hidePeek);
  window.addEventListener('scroll', function () {
    if (!activeKeyword) return;
    if (activeKeyword.matches(':focus-visible')) {
      const rect = activeKeyword.getBoundingClientRect();
      if (rect.bottom > 65 && rect.top < window.innerHeight) return positionPeek();
    }
    hidePeek();
  }, true);

  /* Reserve grid rows for the natural height of each card. Never change a
     card's width to measure it or feed its measured height back into sizing. */
  const grid = document.querySelector('.pub-grid');
  if (grid) {
    const cards = Array.from(grid.children);
    let frame;
    const pack = () => {
      frame = 0;
      const style = getComputedStyle(grid);
      const gap = parseFloat(style.columnGap);
      const min = parseFloat(style.getPropertyValue('--pub-min')) *
        parseFloat(getComputedStyle(document.documentElement).fontSize);
      const wide = grid.clientWidth >= 2 * min + gap;
      if (wide !== grid.classList.contains('is-packed')) grid.classList.toggle('is-packed', wide);
      const row = wide ? parseFloat(getComputedStyle(grid).gridAutoRows) : 0;
      const spans = cards.map(card => row ? 'span ' + Math.ceil((card.offsetHeight + gap) / row) : '');
      cards.forEach((card, i) => {
        if (card.style.gridRowEnd !== spans[i]) card.style.gridRowEnd = spans[i];
      });
    };
    const schedulePack = () => {
      if (!frame) frame = requestAnimationFrame(pack);
    };
    pack();
    /* Resize before paint. Grid styles cannot retrigger this observer. */
    new MutationObserver(pack).observe(grid, {
      attributes: true, subtree: true, attributeFilter: ['open']
    });
    window.addEventListener('resize', schedulePack, { passive: true });
    window.addEventListener('load', schedulePack, { once: true });
    grid.querySelectorAll('img').forEach(image => {
      if (image.complete) return;
      image.addEventListener('load', schedulePack, { once: true });
      image.addEventListener('error', schedulePack, { once: true });
    });
    if (document.fonts) {
      document.fonts.ready.then(schedulePack);
      document.fonts.addEventListener('loadingdone', schedulePack);
    }
  }

  const viewer = document.getElementById('figure-viewer');
  const figure = viewer.querySelector('img');
  viewer.querySelector('button').addEventListener('click', function () { viewer.close(); });
  viewer.addEventListener('click', function (event) {
    if (event.target === viewer) viewer.close();
  });
  document.querySelectorAll('.pub-thumb-link').forEach(function (button) {
    const image = button.querySelector('.pub-thumb-img');
    button.addEventListener('click', function () {
      if (!viewer.showModal) { window.open(image.src, '_blank', 'noopener'); return; }
      figure.alt = image.alt;
      figure.src = image.src;
      viewer.querySelector('.figure-original').href = image.src;
      viewer.showModal();
    });
    /* Moving across a figure should never obscure the neighboring card. */
    button.querySelector('.pub-zoom').addEventListener('mouseenter', function () {
      const box = button.getBoundingClientRect();
      const preview = button.querySelector('.pub-thumb-preview');
      /* Put the preview on the side with more space, even for the right column. */
      const left = box.left > document.documentElement.clientWidth - box.right;
      const room = left ? box.left : document.documentElement.clientWidth - box.right;
      preview.hidden = room < 280;
      if (preview.hidden) return;
      preview.style.maxWidth = Math.min(room - 24, window.innerWidth * .53) + 'px';
      preview.style.left = left ? 'auto' : 'calc(100% + 10px)';
      preview.style.right = left ? 'calc(100% + 10px)' : 'auto';
      const height = preview.getBoundingClientRect().height;
      const top = Math.max(76, Math.min(box.top + (box.height - height) / 2, window.innerHeight - height - 16));
      preview.style.top = (top - box.top) + 'px';
    });
  });
})();
</script>
