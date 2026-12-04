---
layout: default
title: Home
layout_class: home
description: Mohammad Jaminur Islam is an AI/ML engineer and UC Riverside Ph.D. candidate working on recommender and learning-to-rank systems, online convex optimization, LLM fine-tuning and benchmarking, and machine unlearning.
---

<div class="wrap wrap-wide">
  <section class="intro">
    <img class="intro-photo" src="{{ '/photo.jpg' | relative_url }}" alt="Portrait of Mohammad Jaminur Islam" width="180" height="180">
    <div>
      <h1 class="profile-name">Mohammad Jaminur Islam</h1>
      <p class="profile-role">AI/ML Engineer · Ph.D. Candidate in Computer Science, UC Riverside</p>
      <p class="intro-bio">I'm an AI/ML engineer finishing my Ph.D. in Computer Science at UC Riverside. I build learning-to-rank recommenders, online optimization and forecasting systems, and LLM fine-tuning and benchmarking pipelines. Before my Ph.D., I spent three years as a backend software engineer.</p>
      <p class="status"><span class="status-dot" aria-hidden="true"></span><span>Looking for <strong>AI/ML Engineer</strong> roles starting Summer 2027. Also open to <strong>Applied Scientist</strong> and research roles, including postdoctoral positions.</span></p>
    </div>
  </section>

  <h2>Selected work</h2>
  <ul class="work-list">
    <li>
      <div class="work-head"><h3 class="work-title"><a href="{{ '/research/#ranking' | relative_url }}">Recommender system for threat hunting</a></h3><span class="work-venue">Ph.D. research · Ongoing</span></div>
      <p class="work-desc">Learning-to-rank (LightGBM) models that recommend which Internet hosts to probe for malware C2 servers: <strong>9× more confirmed detections</strong> on the same scanning budget.</p>
    </li>
    <li>
      <div class="work-head"><h3 class="work-title"><a href="{{ '/research/#optimization' | relative_url }}">Online convex optimization for AI data centers</a></h3><span class="work-venue">ACM SIGMETRICS 2024 · NeurIPS 2024 Workshop</span></div>
      <p class="work-desc">Online allocation algorithms with worst-case guarantees and a forecast-driven scheduler that moves AI jobs across data centers: <strong>10.8% lower scheduling cost</strong> in simulation.</p>
    </li>
    <li>
      <div class="work-head"><h3 class="work-title"><a href="{{ '/research/#llms' | relative_url }}">LLM fine-tuning for numerically accurate code</a></h3><span class="work-venue">Academic project</span></div>
      <p class="work-desc">Fine-tuned Qwen3-1.7B with SFT and GRPO. <strong>Precision rewards beat pass/fail rewards</strong>, which taught the model to copy formulas.</p>
    </li>
    <li>
      <div class="work-head"><h3 class="work-title"><a href="{{ '/research/#llms' | relative_url }}">LLM and generative-AI inference benchmark</a></h3><span class="work-venue">ACM SIGMETRICS PER 2025</span></div>
      <p class="work-desc">Latency, GPU power, and energy per prompt for six generative models, including Llama-2-7B: <strong>edge hardware can use less energy than cloud</strong>.</p>
    </li>
    <li>
      <div class="work-head"><h3 class="work-title"><a href="{{ '/research/#unlearning' | relative_url }}">Testing whether machine unlearning really deletes data</a></h3><span class="work-venue">IEEE SaTML 2027 · Under review</span></div>
      <p class="work-desc">First author. <strong>Data removed by published "certified" methods could still be detected</strong> in offline-RL agents. Also second author on PALMU (ICLR 2027, under review).</p>
    </li>
    <li>
      <div class="work-head"><h3 class="work-title"><a href="{{ '/research/#anomaly' | relative_url }}">City-scale traffic incident detection</a></h3><span class="work-venue work-venue-award">ICCPS 2022 · Best Paper Nominee</span></div>
      <p class="work-desc">Clustering and quantile regression on Nashville traffic data: <strong>~90% of incidents caught at a 3% false-positive rate</strong>. M.S. research.</p>
    </li>
  </ul>

  <p class="link-row">
    <a class="more-link" href="{{ '/research/' | relative_url }}">All projects &amp; code →</a>
    <a class="more-link" href="{{ '/publications/' | relative_url }}">Publications →</a>
    <a class="more-link" href="{{ '/about/' | relative_url }}">Experience &amp; skills →</a>
  </p>
</div>
