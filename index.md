---
layout: default
title: Home
layout_class: home
description: Mohammad Jaminur Islam is an AI/ML engineer and UC Riverside Ph.D. candidate working on recommender and learning-to-rank systems, online convex optimization, LLM fine-tuning and benchmarking, and machine unlearning.
---

<div class="wrap wrap-wide">
  <section class="hero-card">
    <div class="profile">
    <img class="avatar avatar-lg" src="{{ '/photo.jpg' | relative_url }}" alt="Portrait of Mohammad Jaminur Islam" width="160" height="160">
    <div>
      <h1 class="profile-name">Mohammad Jaminur Islam</h1>
      <p class="profile-role">AI/ML Engineer · Ph.D. Candidate in Computer Science, UC Riverside · Available Summer 2027</p>
      <p class="open-to">I am looking for <strong>AI/ML Engineer</strong> roles starting Summer 2027. I am also open to <strong>Applied Scientist</strong> and research roles, including postdoctoral positions.</p>
      <p class="cta-row">
        <a class="btn btn-primary" href="{{ '/Mohammad_Jaminur_Islam_Resume.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Resume (PDF)</a>
        <a class="btn" href="mailto:{{ site.email }}">Email</a>
        <a class="btn" href="{{ site.linkedin_url }}" target="_blank" rel="noopener noreferrer">LinkedIn</a>
        <a class="btn" href="{{ site.github_url }}" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a class="btn" href="{{ site.scholar_url }}" target="_blank" rel="noopener noreferrer">Google Scholar</a>
      </p>
      <p class="tag-row">
        <span class="tag">Recommender Systems &amp; Learning-to-Rank</span>
        <span class="tag">Online Convex Optimization</span>
        <span class="tag">LLM Fine-Tuning (SFT, GRPO)</span>
        <span class="tag">LLM Benchmarking</span>
        <span class="tag">Machine Unlearning</span>
        <span class="tag">Anomaly Detection</span>
      </p>
      <p class="tools"><span class="tools-label">Tools</span>Python · PyTorch · Hugging Face (Transformers, TRL) · LightGBM · scikit-learn · CVXPY · Java/Spring</p>
    </div>
    </div>
  </section>

  <h2>Highlights</h2>
  <ul class="card-grid">
    <li class="card">
      <span class="card-venue">Ph.D. research · Ongoing</span>
      <h3 class="card-title"><a href="{{ '/research/#ranking' | relative_url }}">Recommender system</a></h3>
      <p class="card-metric">9× more confirmed C2 detections</p>
      <p class="card-text">Learning-to-rank (LightGBM) models recommend which Internet hosts to probe first when hunting malware command-and-control servers, compared with the standard approach on the same scanning budget.</p>
    </li>
    <li class="card">
      <span class="card-venue">ACM SIGMETRICS 2024</span>
      <h3 class="card-title"><a href="{{ '/research/#optimization' | relative_url }}">Online convex optimization</a></h3>
      <p class="card-metric">10.8% lower scheduling cost</p>
      <p class="card-text">Online allocation algorithms with worst-case guarantees and a learning-augmented variant, plus a forecast-driven scheduler that moves AI jobs across data centers (NeurIPS 2024 workshop; simulation).</p>
    </li>
    <li class="card">
      <span class="card-venue">Academic project</span>
      <h3 class="card-title"><a href="{{ '/research/#llms' | relative_url }}">LLM fine-tuning</a></h3>
      <p class="card-metric">Qwen3-1.7B · SFT + GRPO</p>
      <p class="card-text">Fine-tuned an LLM to write numerically accurate code. Rewards for numerical precision kept the skill; standard pass/fail rewards taught the model to copy formulas.</p>
    </li>
    <li class="card">
      <span class="card-venue">ACM SIGMETRICS PER 2025</span>
      <h3 class="card-title"><a href="{{ '/research/#llms' | relative_url }}">LLM inference benchmarking</a></h3>
      <p class="card-metric">6 generative models benchmarked</p>
      <p class="card-text">A toolkit that measures latency, GPU power, and energy per prompt for models including Llama-2-7B and Stable Diffusion, showing when cloud hardware is more efficient and when edge hardware uses less energy.</p>
    </li>
    <li class="card">
      <span class="card-venue">IEEE SaTML 2027 · Under review</span>
      <h3 class="card-title"><a href="{{ '/research/#unlearning' | relative_url }}">Machine unlearning</a></h3>
      <p class="card-metric">"Deleted" data still detectable</p>
      <p class="card-text">First-author study showing that data removed from offline-RL agents by published "certified" unlearning methods can still be detected. Also second author on PALMU (ICLR 2027, under review).</p>
    </li>
    <li class="card">
      <span class="card-venue">ICCPS 2022 · Best Paper Nominee</span>
      <h3 class="card-title"><a href="{{ '/research/#anomaly' | relative_url }}">Anomaly detection</a></h3>
      <p class="card-metric">~90% caught, 3% false alarms</p>
      <p class="card-text">A city-scale traffic incident detector built with clustering and quantile regression, tested on Nashville data. M.S. research.</p>
    </li>
  </ul>

  <p class="link-row">
    <a class="more-link" href="{{ '/research/' | relative_url }}">All projects &amp; code →</a>
    <a class="more-link" href="{{ '/publications/' | relative_url }}">Publications →</a>
    <a class="more-link" href="{{ '/about/' | relative_url }}">Experience &amp; skills →</a>
  </p>
</div>
