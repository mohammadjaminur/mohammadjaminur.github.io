---
layout: default
title: Home
layout_class: home
description: Mohammad Jaminur Islam is an AI/ML engineer and UC Riverside Ph.D. candidate working on recommender and learning-to-rank systems, online convex optimization, LLM fine-tuning and benchmarking, and machine unlearning.
---

<div class="wrap wrap-wide">
  <section class="hero">
    <div class="hero-text">
      <h1 class="profile-name">Mohammad Jaminur Islam</h1>
      <p class="profile-role">AI/ML Engineer · Ph.D. Candidate in Computer Science, UC Riverside</p>
      <p class="status"><span class="status-dot" aria-hidden="true"></span><span>Looking for <strong>AI/ML Engineer</strong> roles starting Summer 2027. Also open to <strong>Applied Scientist</strong> and research roles, including postdoctoral positions.</span></p>
      <p class="cta-row">
        <a class="btn btn-primary" href="{{ '/Mohammad_Jaminur_Islam_Resume.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Resume (PDF)</a>
        <a class="btn" href="mailto:{{ site.email }}">Email</a>
        <a class="btn" href="{{ site.linkedin_url }}" target="_blank" rel="noopener noreferrer">LinkedIn</a>
        <a class="btn" href="{{ site.github_url }}" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a class="btn" href="{{ site.scholar_url }}" target="_blank" rel="noopener noreferrer">Google Scholar</a>
      </p>
      <p class="tools"><span class="tools-label">Tools</span>Python · PyTorch · Hugging Face (Transformers, TRL) · LightGBM · scikit-learn · CVXPY · Java/Spring</p>
    </div>
    <img class="hero-photo" src="{{ '/photo.jpg' | relative_url }}" alt="Portrait of Mohammad Jaminur Islam" width="168" height="168">
  </section>

  <h2>Selected work</h2>
  <ul class="card-grid">
    <li class="card">
      <span class="card-venue">Ph.D. research · Ongoing</span>
      <p class="card-result">9× more confirmed C2 detections</p>
      <h3 class="card-title"><a href="{{ '/research/#ranking' | relative_url }}">Recommender system</a></h3>
      <p class="card-text">Learning-to-rank (LightGBM) models recommend which Internet hosts to probe first when hunting malware command-and-control servers, on the same scanning budget as the standard approach.</p>
    </li>
    <li class="card">
      <span class="card-venue">ACM SIGMETRICS 2024</span>
      <p class="card-result">10.8% lower scheduling cost</p>
      <h3 class="card-title"><a href="{{ '/research/#optimization' | relative_url }}">Online convex optimization</a></h3>
      <p class="card-text">Online allocation algorithms with worst-case guarantees and a learning-augmented variant, plus a forecast-driven scheduler that moves AI jobs across data centers (NeurIPS 2024 workshop; simulation).</p>
    </li>
    <li class="card">
      <span class="card-venue">Academic project</span>
      <p class="card-result">Precision rewards beat pass/fail rewards</p>
      <h3 class="card-title"><a href="{{ '/research/#llms' | relative_url }}">LLM fine-tuning</a></h3>
      <p class="card-text">Fine-tuned Qwen3-1.7B with SFT and GRPO to write numerically accurate code. A third of the base model's "passing" answers were numerically wrong.</p>
    </li>
    <li class="card">
      <span class="card-venue">ACM SIGMETRICS PER 2025</span>
      <p class="card-result">Edge can use less energy than cloud</p>
      <h3 class="card-title"><a href="{{ '/research/#llms' | relative_url }}">LLM inference benchmarking</a></h3>
      <p class="card-text">A toolkit that measures latency, GPU power, and energy per prompt for six generative models, including Llama-2-7B and Stable Diffusion.</p>
    </li>
    <li class="card">
      <span class="card-venue">IEEE SaTML 2027 · Under review</span>
      <p class="card-result">"Deleted" data still detectable</p>
      <h3 class="card-title"><a href="{{ '/research/#unlearning' | relative_url }}">Machine unlearning</a></h3>
      <p class="card-text">First-author study of published "certified" unlearning methods for offline-RL agents. Also second author on PALMU (ICLR 2027, under review).</p>
    </li>
    <li class="card">
      <span class="card-venue card-venue-award">ICCPS 2022 · Best Paper Nominee</span>
      <p class="card-result">~90% caught, 3% false alarms</p>
      <h3 class="card-title"><a href="{{ '/research/#anomaly' | relative_url }}">Anomaly detection</a></h3>
      <p class="card-text">A city-scale traffic incident detector built with clustering and quantile regression, tested on Nashville data. M.S. research.</p>
    </li>
  </ul>

  <p class="link-row">
    <a class="more-link" href="{{ '/research/' | relative_url }}">All projects &amp; code →</a>
    <a class="more-link" href="{{ '/publications/' | relative_url }}">Publications →</a>
    <a class="more-link" href="{{ '/about/' | relative_url }}">Experience &amp; skills →</a>
  </p>
</div>
