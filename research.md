---
layout: default
title: Research
description: Research by Mohammad Jaminur Islam on the security of autonomous and adaptive AI systems, spanning adversarial ML for cyber-physical systems, machine unlearning, online optimization, and security and AI measurement.
---

<div class="wrap wrap-wide">
  <p class="kicker">Research</p>
  <h1>Security of autonomous and adaptive AI systems</h1>
  <p class="lede">My research investigates how adversarial influence propagates through AI decisions and learning. I approach it through security measurement, machine learning, and online optimization, with the goal of building algorithms and systems that limit this propagation and enable recovery.</p>

  <nav class="jump-links" aria-label="Research directions">
    <a href="#security">Securing AI &amp; cyber-physical systems</a>
    <a href="#trustworthy">Trustworthy &amp; responsible AI</a>
    <a href="#measurement">Security &amp; AI measurement</a>
    <a href="#other">Other ML projects</a>
  </nav>

  <section class="direction" id="security">
    <h2><span class="direction-num">1</span>Securing AI and cyber-physical systems</h2>
    <p class="direction-intro">Detectors that learn normal behavior from noisy physical data can be compromised through that same data. I built incident detectors for city-scale sensor networks, then designed poisoning attacks showing how an adversary can shift detection thresholds while keeping changes to the training data small.</p>

    <ul class="oneliners">
      <li>
        <p class="ol-head"><span class="ol-title">City-scale traffic incident detection</span><span class="ol-venue ol-venue-award">ICCPS 2022 · Best Paper Nominee</span></p>
        <p class="ol-desc">Groups correlated road segments and learns the bounds of normal traffic with robust quantile regression: <strong>90% true-positive rate at 3% false positives</strong> across 25 traffic clusters. <a href="https://github.com/mohammadjaminur/ICCPS22" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://doi.org/10.1109/ICCPS54341.2022.00026" target="_blank" rel="noopener noreferrer">Paper</a> · <a href="https://doi.org/10.1145/3603381" target="_blank" rel="noopener noreferrer">Journal version</a></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">Poisoning attacks on quantile-L1 regression detectors</span><span class="ol-venue">ACM IWSPA 2025 · First author</span></p>
        <p class="ol-desc">Optimization-based attacks that shift a detector's thresholds through small, hard-to-notice changes to its training data, plus defenses. <a href="https://github.com/mohammadjaminur/quantile-poison-iwspa25" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://doi.org/10.1145/3716815.3729009" target="_blank" rel="noopener noreferrer">Paper</a></p>
      </li>
      <li>
        <p class="ol-head"><span class="ol-title">Smart-grid attack detection under data poisoning</span><span class="ol-venue">ACM CPSS 2022</span></p>
        <p class="ol-desc">An anomaly-based detector for attacks on smart-grid measurements, designed to stay reliable when its training data is poisoned. <a href="https://github.com/mohammadjaminur/CPSS22" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://doi.org/10.1145/3494107.3522778" target="_blank" rel="noopener noreferrer">Paper</a></p>
      </li>
    </ul>
  </section>

  <section class="direction" id="trustworthy">
    <h2><span class="direction-num">2</span>Trustworthy and responsible AI</h2>
    <p class="direction-intro">AI systems must often decide before the future is known, and a learning algorithm must actually achieve what it claims. I study whether machine unlearning really removes data, and I build online allocation and scheduling methods that revise decisions as new information arrives.</p>

    <h3 class="subhead" id="unlearning">Machine unlearning</h3>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">Testing whether machine unlearning really deletes data</h3>
        <span class="project-badge">IEEE SaTML 2027 · Under review</span>
      </div>
      <p class="project-paper">Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining</p>
      <p class="project-summary">Checks the claims of published unlearning methods for offline reinforcement-learning agents.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>Compares "unlearned" agents with agents retrained without the deleted data, using statistical tests and a membership-inference attack.</dd></div>
        <div><dt>Result</dt><dd class="project-result">Refitting a linear model without the deleted data raised its estimated value in 127 of 352 deletion experiments. In deep RL, a published method lowered value more than retraining did, yet closed only 8–19% of the gap in the agent's actions. Lower value is not evidence of deletion.</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>PyTorch</li><li>d3rlpy</li></ul></dd></div>
      </dl>
      <div class="project-foot">
        <a class="btn btn-sm" href="https://arxiv.org/abs/2612.11626" target="_blank" rel="noopener noreferrer">arXiv</a>
        <span class="project-meta">First author</span>
      </div>
    </article>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">Correcting the hidden cost of forgetting</h3>
        <span class="project-badge">ICLR 2027 · Under review</span>
      </div>
      <p class="project-paper">PALMU: Correcting the Hidden Cost of Forgetting in Self-Training Models</p>
      <p class="project-summary">Removing data from a self-training model, which learns from labels it generates itself, can quietly reduce its accuracy elsewhere.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>PALMU measures that accuracy loss and corrects it.</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>Hugging Face Transformers</li><li>SciPy</li><li>scikit-learn</li></ul></dd></div>
      </dl>
      <div class="project-foot">
        <span class="project-meta">Second author</span>
      </div>
    </article>

    <h3 class="subhead" id="optimization">Online optimization for AI data centers</h3>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">Online allocation with replenishable budgets</h3>
        <span class="project-badge">ACM SIGMETRICS 2024</span>
      </div>
      <p class="project-summary">Allocates a limited resource whose budget is replenished over time, before future demand is known.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>An online algorithm with a worst-case guarantee, plus a learning-augmented version that follows a trained predictor when its advice is useful and falls back to the guaranteed algorithm when it is not.</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>PyTorch</li><li>CVXPY</li><li>NumPy</li><li>SciPy</li></ul></dd></div>
      </dl>
      <div class="project-foot">
        <a class="btn btn-sm" href="https://github.com/mohammadjaminur/replenish-opt" target="_blank" rel="noopener noreferrer">Code</a>
        <a class="btn btn-sm" href="https://doi.org/10.1145/3639030" target="_blank" rel="noopener noreferrer">Paper</a>
      </div>
    </article>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">HealthLS: health-aware workload scheduling</h3>
        <span class="project-badge">IEEE TSUSC · Under review</span>
      </div>
      <p class="project-summary">Schedules data-center workloads using forecasts of demand, electricity price, water use, and carbon intensity.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>GRU models produce the forecasts. A convex model-predictive-control scheduler uses them to place workloads while reducing energy, water, carbon, and public-health costs.</dd></div>
        <div><dt>Result</dt><dd class="project-result">Cut the largest modeled regional health cost by 43% relative to no shifting, and closes most of the gap with a scheduler that knows the future perfectly.</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>PyTorch</li><li>CVXPY</li><li>SciPy</li><li>pandas</li></ul></dd></div>
      </dl>
      <div class="project-foot">
        <a class="btn btn-sm" href="https://github.com/mohammadjaminur/greenload-forecast" target="_blank" rel="noopener noreferrer">Code</a>
      </div>
    </article>

    <ul class="oneliners">
      <li>
        <p class="ol-head"><span class="ol-title">EquiShift: equity-aware workload shifting</span><span class="ol-venue">NeurIPS 2024 · CCAI Workshop</span></p>
        <p class="ol-desc">Moves flexible AI jobs across data centers and hours without overloading any one region: <strong>10.8% lower scheduling cost</strong> and about 30% lower footprint in the worst-hit region, in simulation. <a href="https://github.com/mohammadjaminur/equishift-neurips2024-ccai" target="_blank" rel="noopener noreferrer">Code</a> · <a href="https://www.climatechange.ai/papers/neurips2024/33" target="_blank" rel="noopener noreferrer">Paper</a></p>
      </li>
    </ul>
  </section>

  <section class="direction" id="measurement">
    <h2><span class="direction-num">3</span>Security and AI measurement</h2>
    <p class="direction-intro">Comprehensive measurement is often impractical, so the question becomes what to measure first. I use historical security observations to decide where to look for malicious Internet infrastructure, and I measure what generative-AI inference actually costs.</p>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">BotPrint: recommending where to scan for C2 servers</h3>
        <span class="project-badge">Ph.D. research</span>
      </div>
      <p class="project-summary">Recommends which networks, subnets, and ports to probe first when hunting malware command-and-control (C2) servers.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>Learning-to-rank and gradient-boosted models trained on historical C2 reports rank where to scan next under a fixed budget.</dd></div>
        <div><dt>Result</dt><dd class="project-result">In six live scans with identical budgets, found 45 confirmed Mirai and Gafgyt C2 servers versus 5 for frequency-based selection (9×).</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>LightGBM</li><li>XGBoost</li><li>scikit-learn</li><li>DuckDB</li></ul></dd></div>
      </dl>
      <div class="project-foot">
        <span class="project-private">Code private</span>
      </div>
    </article>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">LLM and generative-AI inference benchmark</h3>
        <span class="project-badge">ACM SIGMETRICS PER 2025</span>
      </div>
      <p class="project-summary">Measures what generative-AI inference costs per prompt, in the cloud and at the edge.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>One measurement pipeline for six generative models, including Llama-2-7B and Stable Diffusion, recording latency, GPU power, and energy per prompt.</dd></div>
        <div><dt>Result</dt><dd class="project-result">Shows when cloud hardware is more efficient and when edge hardware uses less energy.</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>PyTorch</li><li>Hugging Face Transformers</li><li>Diffusers</li><li>CodeCarbon</li></ul></dd></div>
      </dl>
      <div class="project-foot">
        <a class="btn btn-sm" href="https://github.com/mohammadjaminur/LLM_benchmarking" target="_blank" rel="noopener noreferrer">Code</a>
        <a class="btn btn-sm" href="https://doi.org/10.1145/3764944.3764950" target="_blank" rel="noopener noreferrer">Paper</a>
      </div>
    </article>

    <ul class="oneliners">
      <li>
        <p class="ol-head"><span class="ol-title">DNS expansion for discovering C2 servers</span><span class="ol-venue">PAM 2027 · Under review · First author</span></p>
        <p class="ol-desc">Uses domain-to-address relationships to find previously unreported C2 candidates: <strong>the top 20% of its ranking held 85% of the candidates later reported as C2</strong> within 90 days.</p>
      </li>
    </ul>
  </section>

  <section class="direction" id="other">
    <h2>Other ML projects</h2>
    <p class="direction-intro">Course and independent projects in LLM fine-tuning, reinforcement learning, and information retrieval.</p>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">Fine-tuning an LLM to write numerically accurate code</h3>
        <span class="project-badge">Academic project</span>
      </div>
      <p class="project-summary">Teaches a small LLM to write math code that returns accurate numbers, not just code that passes tests.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>Supervised warm-up followed by GRPO reinforcement learning on Qwen3-1.7B, with rewards for numerical precision.</dd></div>
        <div><dt>Result</dt><dd class="project-result">A third of the base model's "passing" answers were numerically wrong. Precision rewards kept the skill; standard pass/fail rewards taught the model to copy formulas instead of fixing them.</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>PyTorch</li><li>Hugging Face Transformers</li><li>TRL</li></ul></dd></div>
      </dl>
    </article>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">Driving agent learned from pixels</h3>
        <span class="project-badge">Academic project</span>
      </div>
      <p class="project-summary">Reinforcement-learning agents that learn to drive in the CarRacing simulator using only screen images.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>Trained PPO and TD3 agents, and fixed bugs that made training look healthy while the car drove badly.</dd></div>
        <div><dt>Result</dt><dd class="project-result">Beat random driving on all 15 test tracks; the best lap cleared the environment's "solved" score.</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>PyTorch</li><li>Gymnasium</li></ul></dd></div>
      </dl>
      <div class="project-foot">
        <a class="btn btn-sm" href="https://github.com/mohammadjaminur/carracing-ppo-td3" target="_blank" rel="noopener noreferrer">Code</a>
      </div>
    </article>

    <article class="project">
      <div class="project-top">
        <h3 class="project-title">Search engine with BM25 and TF-IDF ranking</h3>
        <span class="project-badge">Course project</span>
      </div>
      <p class="project-summary">A search engine built from scratch over the CISI library-science test collection.</p>
      <dl class="project-facts">
        <div><dt>Approach</dt><dd>Tokenizer, inverted index, and three ranking models (BM25, TF-IDF matching score, and TF-IDF cosine similarity), served through a Flask web UI.</dd></div>
        <div><dt>Result</dt><dd class="project-result">Built-in evaluation of precision and recall against 112 benchmark queries with human relevance judgments.</dd></div>
        <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>Flask</li><li>NLTK</li><li>pandas</li><li>scikit-learn</li></ul></dd></div>
      </dl>
      <div class="project-foot">
        <a class="btn btn-sm" href="https://github.com/mohammadjaminur/InformationRetrieval" target="_blank" rel="noopener noreferrer">Code</a>
      </div>
    </article>
  </section>

  <a class="more-link" href="{{ '/publications/' | relative_url }}">Full publication list →</a>
</div>
