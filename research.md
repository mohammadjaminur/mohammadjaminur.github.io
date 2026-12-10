---
layout: default
title: Projects
description: ML projects by Mohammad Jaminur Islam, covering recommender and learning-to-rank systems, online convex optimization, LLM fine-tuning and benchmarking, machine unlearning, and anomaly detection.
---

<div class="wrap wrap-wide">
  <p class="kicker">Projects</p>
  <h1>Projects</h1>
  <p class="lede">ML systems from my Ph.D., M.S., and coursework, grouped by technique.</p>

  <nav class="jump-links" aria-label="Project areas">
    <a href="#ranking">Recommender systems</a>
    <a href="#optimization">Optimization</a>
    <a href="#llms">LLMs</a>
    <a href="#unlearning">Machine unlearning</a>
    <a href="#anomaly">Anomaly detection</a>
    <a href="#rl">Reinforcement learning</a>
  </nav>

  <h2 id="ranking">Recommender systems &amp; learning-to-rank</h2>

  <article class="project">
    <div class="project-top">
      <h3 class="project-title">Recommender system for threat hunting</h3>
      <span class="project-badge">PAM 2027 · Under review</span>
    </div>
    <p class="project-paper">From Seeds to Leads: Identifying C2 Servers through DNS Expansion</p>
    <p class="project-summary">Recommends which Internet hosts to probe first when hunting malware command-and-control (C2) servers.</p>
    <dl class="project-facts">
      <div><dt>Approach</dt><dd>Led two systems, BotPrint and DNSMiner, that train learning-to-rank and gradient-boosted models on years of active and passive DNS records, server fingerprints, and public threat reports. Each recommendation records which signals made the host suspicious.</dd></div>
      <div><dt>Result</dt><dd class="project-result">9× more confirmed C2 detections than the standard approach on the same scanning budget.</dd></div>
      <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>LightGBM</li><li>XGBoost</li><li>scikit-learn</li><li>DuckDB</li><li>dnspython</li></ul></dd></div>
    </dl>
    <div class="project-foot">
      <span class="project-private">Code private</span>
      <span class="project-meta">With Dr.&nbsp;Michalis Faloutsos</span>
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

  <h2 id="optimization">Online convex optimization &amp; forecasting</h2>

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
      <span class="project-meta">With Dr.&nbsp;Shaolei Ren</span>
    </div>
  </article>

  <article class="project">
    <div class="project-top">
      <h3 class="project-title">Equity-aware scheduling for AI data centers</h3>
      <span class="project-badge">NeurIPS 2024 · CCAI Workshop</span>
    </div>
    <p class="project-summary">Moves flexible AI jobs across data centers and hours to cut cost and environmental footprint without overloading any one region.</p>
    <dl class="project-facts">
      <div><dt>Approach</dt><dd>A spatial-temporal scheduler that sends work to the cheapest and cleanest data centers and hours while limiting the burden placed on any single region.</dd></div>
      <div><dt>Result</dt><dd class="project-result">In simulation, scheduling cost fell 10.8% and the worst-hit region's footprint fell about 30%.</dd></div>
      <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>CVXPY</li><li>SciPy</li><li>pandas</li></ul></dd></div>
    </dl>
    <div class="project-foot">
      <a class="btn btn-sm" href="https://github.com/mohammadjaminur/equishift-neurips2024-ccai" target="_blank" rel="noopener noreferrer">Code</a>
      <a class="btn btn-sm" href="https://www.climatechange.ai/papers/neurips2024/33" target="_blank" rel="noopener noreferrer">Paper</a>
      <span class="project-meta">With Dr.&nbsp;Shaolei Ren</span>
    </div>
  </article>

  <article class="project">
    <div class="project-top">
      <h3 class="project-title">Forecast-guided workload scheduling</h3>
      <span class="project-badge">IEEE TSUSC · Under review</span>
    </div>
    <p class="project-summary">Schedules data-center workloads using forecasts of demand, electricity price, water use, and carbon intensity.</p>
    <dl class="project-facts">
      <div><dt>Approach</dt><dd>GRU models produce the forecasts. A convex model-predictive-control scheduler uses them to place workloads while reducing energy, water, carbon, and public-health costs.</dd></div>
      <div><dt>Result</dt><dd class="project-result">Closes most of the gap with a scheduler that knows the future perfectly.</dd></div>
      <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>PyTorch</li><li>CVXPY</li><li>SciPy</li><li>pandas</li></ul></dd></div>
    </dl>
    <div class="project-foot">
      <a class="btn btn-sm" href="https://github.com/mohammadjaminur/greenload-forecast" target="_blank" rel="noopener noreferrer">Code</a>
      <span class="project-meta">With Dr.&nbsp;Shaolei Ren</span>
    </div>
  </article>

  <h2 id="llms">LLM fine-tuning &amp; benchmarking</h2>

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
      <span class="project-meta">With Dr.&nbsp;Shaolei Ren</span>
    </div>
  </article>

  <h2 id="unlearning">Machine unlearning</h2>

  <article class="project">
    <div class="project-top">
      <h3 class="project-title">Testing whether machine unlearning really deletes data</h3>
      <span class="project-badge">IEEE SaTML 2027 · Under review</span>
    </div>
    <p class="project-paper">Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining</p>
    <p class="project-summary">Checks the claims of published unlearning methods for offline reinforcement-learning agents.</p>
    <dl class="project-facts">
      <div><dt>Approach</dt><dd>Compares "unlearned" agents with agents retrained without the deleted data, using statistical tests and a membership-inference attack.</dd></div>
      <div><dt>Result</dt><dd class="project-result">Data removed by published "certified" methods could still be detected. Lowering the value an agent assigns to deleted data is not the same as deleting it.</dd></div>
      <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>PyTorch</li><li>d3rlpy</li></ul></dd></div>
    </dl>
    <div class="project-foot">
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

  <h2 id="anomaly">Anomaly detection &amp; data poisoning</h2>

  <article class="project">
    <div class="project-top">
      <h3 class="project-title">City-scale traffic incident detection</h3>
      <span class="project-badge project-badge-award">ICCPS 2022 · Best Paper Nominee</span>
    </div>
    <p class="project-summary">Detects accidents and other incidents in city-wide road-traffic sensor data.</p>
    <dl class="project-facts">
      <div><dt>Approach</dt><dd>A two-layer detector that clusters similar road segments and learns normal behavior for each cluster with quantile regression.</dd></div>
      <div><dt>Result</dt><dd class="project-result">About 90% of incidents caught at a 3% false-positive rate on Nashville's city-wide traffic data. A 2024 journal follow-up (ACM TCPS) scaled the method to larger city networks.</dd></div>
      <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>pandas</li><li>SciPy</li><li>NetworkX</li><li>Shapely</li></ul></dd></div>
    </dl>
    <div class="project-foot">
      <a class="btn btn-sm" href="https://github.com/mohammadjaminur/ICCPS22" target="_blank" rel="noopener noreferrer">Code</a>
      <a class="btn btn-sm" href="https://doi.org/10.1109/ICCPS54341.2022.00026" target="_blank" rel="noopener noreferrer">Paper</a>
      <a class="btn btn-sm" href="https://doi.org/10.1145/3603381" target="_blank" rel="noopener noreferrer">Journal version</a>
      <span class="project-meta">M.S. research with Dr.&nbsp;Shameek Bhattacharjee</span>
    </div>
  </article>

  <article class="project">
    <div class="project-top">
      <h3 class="project-title">Smart-grid attack detection under data poisoning</h3>
      <span class="project-badge">ACM CPSS 2022</span>
    </div>
    <p class="project-summary">An anomaly-based detector for attacks on smart-grid measurements, designed to stay reliable when its training data is poisoned.</p>
    <dl class="project-facts">
      <div><dt>Approach</dt><dd>Tested the detector against an attacker who deliberately corrupts part of its training data.</dd></div>
      <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>pandas</li><li>NumPy</li></ul></dd></div>
    </dl>
    <div class="project-foot">
      <a class="btn btn-sm" href="https://github.com/mohammadjaminur/CPSS22" target="_blank" rel="noopener noreferrer">Code</a>
      <a class="btn btn-sm" href="https://doi.org/10.1145/3494107.3522778" target="_blank" rel="noopener noreferrer">Paper</a>
      <span class="project-meta">M.S. research with Dr.&nbsp;Shameek Bhattacharjee</span>
    </div>
  </article>

  <article class="project">
    <div class="project-top">
      <h3 class="project-title">Poisoning attacks on quantile-regression detectors</h3>
      <span class="project-badge">ACM IWSPA 2025</span>
    </div>
    <p class="project-summary">Shows how an attacker can quietly skew anomaly detectors by tampering with their training data, and how to defend against it.</p>
    <dl class="project-facts">
      <div><dt>Approach</dt><dd>A data-poisoning attack, solved with Lagrangian optimization, that slips small, hard-to-notice changes into a detector's training data, plus defenses.</dd></div>
      <div><dt>Result</dt><dd class="project-result">Skewed the detectors more efficiently than gradient-based attacks; the defenses restored detection accuracy.</dd></div>
      <div><dt>Stack</dt><dd><ul class="stack"><li>Python</li><li>scikit-learn</li><li>SciPy</li><li>pandas</li></ul></dd></div>
    </dl>
    <div class="project-foot">
      <a class="btn btn-sm" href="https://github.com/mohammadjaminur/quantile-poison-iwspa25" target="_blank" rel="noopener noreferrer">Code</a>
      <a class="btn btn-sm" href="https://doi.org/10.1145/3716815.3729009" target="_blank" rel="noopener noreferrer">Paper</a>
      <span class="project-meta">With Dr.&nbsp;Shameek Bhattacharjee</span>
    </div>
  </article>

  <h2 id="rl">Reinforcement learning</h2>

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

  <a class="more-link" href="{{ '/publications/' | relative_url }}">Full publication list →</a>
</div>
