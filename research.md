---
layout: default
title: Research
description: Research by Mohammad Jaminur Islam on the security of autonomous and adaptive AI systems, spanning adversarial ML for cyber-physical systems, machine unlearning, online optimization, and security and AI measurement.
---

<div class="wrap">
  <h1>Research</h1>
  <p class="lede">My research is on the <strong>security of autonomous and adaptive AI systems</strong>: how adversarial influence propagates through AI decisions and learning, and how to limit it and recover from it. I approach it through security measurement, machine learning, and online optimization.</p>

  <section class="direction" id="security">
    <h2>Securing AI and cyber-physical systems</h2>
    <p class="direction-intro">Detectors that learn normal behavior from noisy physical data can be compromised through that same data. I built incident detectors for city-scale sensor networks, then designed poisoning attacks showing how an adversary can shift detection thresholds while keeping changes to the training data small.</p>
    <ul class="oneliners">
      <li>
        <p class="ol-head"><span class="ol-title">City-scale traffic incident detection</span><span class="ol-venue ol-venue-award">ICCPS 2022 · Best Paper Nominee</span></p>
        <p class="ol-desc">Groups correlated road segments and learns the bounds of normal traffic with robust quantile regression: <strong>90% true-positive rate at 3% false positives</strong> across 25 traffic clusters.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://github.com/mohammadjaminur/ICCPS22" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://doi.org/10.1109/ICCPS54341.2022.00026" target="_blank" rel="noopener noreferrer">Paper</a> · <a href="https://doi.org/10.1145/3603381" target="_blank" rel="noopener noreferrer">Journal version</a></span><span class="ol-tools">Python · pandas · SciPy · NetworkX</span></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">Poisoning attacks on quantile-L1 regression detectors</span><span class="ol-venue">ACM IWSPA 2025 · First author</span></p>
        <p class="ol-desc">Optimization-based attacks that shift a detector's thresholds through small, hard-to-notice changes to its training data, plus defenses that restore detection accuracy.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://github.com/mohammadjaminur/quantile-poison-iwspa25" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://doi.org/10.1145/3716815.3729009" target="_blank" rel="noopener noreferrer">Paper</a></span><span class="ol-tools">Python · scikit-learn · SciPy</span></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">Smart-grid attack detection under data poisoning</span><span class="ol-venue">ACM CPSS 2022</span></p>
        <p class="ol-desc">An anomaly-based detector for attacks on smart-grid measurements, designed to stay reliable when its training data is poisoned.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://github.com/mohammadjaminur/CPSS22" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://doi.org/10.1145/3494107.3522778" target="_blank" rel="noopener noreferrer">Paper</a></span><span class="ol-tools">Python · pandas · NumPy</span></p>
      </li>
    </ul>
  </section>

  <section class="direction" id="trustworthy">
    <h2>Trustworthy and responsible AI</h2>
    <p class="direction-intro">AI systems must often decide before the future is known, and a learning algorithm must actually achieve what it claims. I study whether machine unlearning really removes data, and I build online algorithms that decide where and when AI data centers run their workloads, reducing the cost and environmental and public-health impact of data-center operation.</p>
    <h3 class="subhead" id="unlearning">Machine unlearning</h3>
    <ul class="oneliners">
      <li>
        <p class="ol-head"><span class="ol-title">Testing whether machine unlearning really deletes data</span><span class="ol-venue">IEEE SaTML 2027 · Under review · First author</span></p>
        <p class="ol-desc">Audits unlearning methods for offline-RL agents against retraining without the deleted data. Refitting without the data raised the estimated value in 127 of 352 deletion experiments, and a published method <strong>closed only 8–19% of the gap</strong> in the agent's actions: lower value is not evidence of deletion.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://arxiv.org/abs/2612.11626" target="_blank" rel="noopener noreferrer">arXiv</a></span><span class="ol-tools">Python · PyTorch · d3rlpy</span></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">PALMU: correcting the hidden cost of forgetting</span><span class="ol-venue">ICLR 2027 · Under review · Second author</span></p>
        <p class="ol-desc">Removing data from a self-training model, which learns from labels it generates itself, can quietly reduce its accuracy elsewhere. PALMU measures that loss and corrects it.</p>
        <p class="ol-meta"><span class="ol-tools">Python · Hugging Face Transformers · SciPy · scikit-learn</span></p>
      </li>
    </ul>
    <h3 class="subhead" id="optimization">Online workload allocation for AI data centers</h3>
    <ul class="oneliners">
      <li>
        <p class="ol-head"><span class="ol-title">Online allocation with replenishable budgets</span><span class="ol-venue">ACM SIGMETRICS 2024</span></p>
        <p class="ol-desc">An online algorithm with a worst-case guarantee for budgets that refill over time, plus a learning-augmented version that follows ML predictions when they help and falls back when they do not.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://github.com/mohammadjaminur/replenish-opt" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://doi.org/10.1145/3639030" target="_blank" rel="noopener noreferrer">Paper</a></span><span class="ol-tools">Python · PyTorch · CVXPY · SciPy</span></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">HealthLS: health-aware workload scheduling</span><span class="ol-venue">IEEE TSUSC · Under review · First author</span></p>
        <p class="ol-desc">GRU forecasts of demand, electricity price, water use, and carbon intensity drive a convex model-predictive-control scheduler: <strong>43% lower worst regional health cost</strong> than no shifting, close to a scheduler that knows the future.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://github.com/mohammadjaminur/greenload-forecast" target="_blank" rel="noopener noreferrer">Code</a></span><span class="ol-tools">Python · PyTorch · CVXPY · pandas</span></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">EquiShift: equity-aware workload shifting</span><span class="ol-venue">NeurIPS 2024 · CCAI Workshop</span></p>
        <p class="ol-desc">Moves flexible AI jobs across data centers and hours without overloading any one region: <strong>10.8% lower scheduling cost</strong> and about 30% lower footprint in the worst-hit region, in simulation.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://github.com/mohammadjaminur/equishift-neurips2024-ccai" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://www.climatechange.ai/papers/neurips2024/33" target="_blank" rel="noopener noreferrer">Paper</a></span><span class="ol-tools">Python · CVXPY · SciPy · pandas</span></p>
      </li>
    </ul>
  </section>

  <section class="direction" id="measurement">
    <h2>Security and AI measurement</h2>
    <p class="direction-intro">Comprehensive measurement is often impractical, so the question becomes what to measure first. I use historical security observations to decide where to look for malicious Internet infrastructure, and I measure what generative-AI inference actually costs.</p>
    <ul class="oneliners">
      <li>
        <p class="ol-head"><span class="ol-title">BotPrint: recommending where to scan for C2 servers</span><span class="ol-venue">Ph.D. research</span></p>
        <p class="ol-desc">Learning-to-rank and gradient-boosted models trained on historical command-and-control (C2) reports decide which networks, subnets, and ports to probe first. In six live scans with identical budgets: <strong>45 confirmed Mirai and Gafgyt C2 servers versus 5</strong> for frequency-based selection.</p>
        <p class="ol-meta"><span class="ol-links ol-private">Code private</span><span class="ol-tools">Python · LightGBM · XGBoost · scikit-learn · DuckDB</span></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">DNS expansion for discovering C2 servers</span><span class="ol-venue">PAM 2027 · Under review · First author</span></p>
        <p class="ol-desc">Uses domain-to-address relationships to find previously unreported C2 candidates: <strong>the top 20% of its ranking held 85% of the candidates later reported as C2</strong> within 90 days.</p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">LLM and generative-AI inference benchmark</span><span class="ol-venue">ACM SIGMETRICS PER 2025</span></p>
        <p class="ol-desc">One pipeline measuring latency, GPU power, and energy per prompt for six generative models, including Llama-2-7B and Stable Diffusion, in the cloud and at the edge. Shows <strong>when edge hardware uses less energy than cloud</strong>.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://github.com/mohammadjaminur/LLM_benchmarking" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://doi.org/10.1145/3764944.3764950" target="_blank" rel="noopener noreferrer">Paper</a></span><span class="ol-tools">Python · PyTorch · Hugging Face Transformers · Diffusers · CodeCarbon</span></p>
      </li>
    </ul>
  </section>

  <section class="direction" id="other">
    <h2>Other ML projects</h2>
    <p class="direction-intro">Academic projects in LLM fine-tuning and reinforcement learning.</p>
    <ul class="oneliners">
      <li>
        <p class="ol-head"><span class="ol-title">Fine-tuning an LLM to write numerically accurate code</span><span class="ol-venue">Academic project</span></p>
        <p class="ol-desc">Supervised warm-up, then GRPO on Qwen3-1.7B with rewards for numerical precision. A third of the base model's "passing" answers were numerically wrong; <strong>precision rewards kept the skill</strong>, while pass/fail rewards taught the model to copy formulas.</p>
        <p class="ol-meta"><span class="ol-tools">Python · PyTorch · Hugging Face Transformers · TRL</span></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">Driving agent learned from pixels</span><span class="ol-venue">Academic project</span></p>
        <p class="ol-desc">PPO and TD3 agents that learn to drive in the CarRacing simulator from screen images alone. Beat random driving on all 15 test tracks; the best lap cleared the environment's "solved" score.</p>
        <p class="ol-meta"><span class="ol-links"><a href="https://github.com/mohammadjaminur/carracing-ppo-td3" target="_blank" rel="noopener noreferrer">Code</a></span><span class="ol-tools">Python · PyTorch · Gymnasium</span></p>
      </li>
    </ul>
  </section>

  <p><a class="more-link" href="{{ '/publications/' | relative_url }}">Full publication list →</a></p>
</div>
