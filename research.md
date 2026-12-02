---
layout: default
title: Projects
description: ML projects by Mohammad Jaminur Islam, covering recommender and learning-to-rank systems, online convex optimization, LLM fine-tuning and benchmarking, machine unlearning, and anomaly detection.
---

<div class="wrap wrap-wide">
  <p class="kicker">Projects</p>
  <h1>ML systems I've built</h1>
  <p class="lede">These projects come from my Ph.D., my M.S., and graduate coursework. They are grouped by ML technique, and each entry says what the system does and what it achieved. Paper titles, venues, and DOIs are on <a href="{{ '/publications/' | relative_url }}">Publications</a>.</p>

  <h2 id="ranking">Recommender systems &amp; learning-to-rank</h2>
  <p>When checking every candidate costs too much, a ranked list of what to check first does most of the work.</p>

  <ul class="project-groups">
    <li>
      <strong class="group-title">Recommending which Internet hosts to probe for malware C2 servers <span class="group-note">(current Ph.D. research with Dr.&nbsp;Michalis Faloutsos)</span></strong>
      <p class="group-desc">Botnets are controlled from hidden command-and-control (C2) servers, and scanning the whole Internet to find them is slow and expensive. I led two systems, BotPrint and DNSMiner, that train learning-to-rank and gradient-boosted (LightGBM) models on years of active and passive DNS records, server fingerprints, and public threat reports. They rank hosts so that active probes reach the most likely C2 infrastructure first, and they record which signals made each host suspicious. On the same scanning budget, the ranked list led to 9× more confirmed C2 detections than the standard approach. This project is ongoing, and the code is private.</p>
    </li>
    <li>
      <strong class="group-title">Search engine with BM25 and TF-IDF ranking <span class="group-note">(graduate course project)</span></strong>
      <p class="group-desc">A search engine built from scratch: tokenizer, inverted index, and three ranking models (BM25, TF-IDF matching score, and TF-IDF cosine similarity), served through a Flask UI. The models are evaluated by precision and recall against the 112 benchmark queries and human relevance judgments in the CISI collection.</p>
      <ul class="resource-links">
        <li><a href="https://github.com/mohammadjaminur/InformationRetrieval" target="_blank" rel="noopener noreferrer">Code</a></li>
      </ul>
    </li>
  </ul>

  <h2 id="optimization">Online convex optimization &amp; forecasting <span style="font-weight:500;color:var(--muted)">(with Dr.&nbsp;Shaolei Ren)</span></h2>
  <p>These algorithms make each allocation or scheduling decision before future demand is known.</p>

  <ul class="project-groups">
    <li>
      <strong class="group-title">Online allocation with replenishable budgets</strong>
      <p class="group-desc">We developed an online algorithm for a limited resource whose budget is replenished over time, with a worst-case guarantee. A learning-augmented version follows a trained predictor when its advice is useful and falls back to the guaranteed algorithm when it is not. Published at ACM SIGMETRICS 2024.</p>
      <ul class="resource-links">
        <li><a href="https://github.com/mohammadjaminur/replenish-opt" target="_blank" rel="noopener noreferrer">Code</a></li>
      </ul>
      <ul class="sub-projects">
        <li>
          <p class="sub-title">Equity-aware workload scheduling for AI data centers</p>
          <p class="sub-note">The scheduler moves flexible AI jobs to the cheapest and cleanest data centers and hours without overloading any one region. In simulation, scheduling cost fell 10.8% and the worst-hit region's footprint fell about 30%. Published at the NeurIPS 2024 Climate Change AI workshop.</p>
          <ul class="resource-links">
            <li><a href="https://github.com/mohammadjaminur/equishift-neurips2024-ccai" target="_blank" rel="noopener noreferrer">Code</a></li>
          </ul>
        </li>
        <li>
          <p class="sub-title">Forecast-guided scheduling with GRU models and model-predictive control</p>
          <p class="sub-note">GRU models forecast demand, electricity price, water use, and carbon intensity. A convex model-predictive-control scheduler (CVXPY) uses those forecasts to place workloads while reducing energy, water, carbon, and public-health costs, and it closes most of the gap with a scheduler that knows the future perfectly. Under review at IEEE Transactions on Sustainable Computing.</p>
          <ul class="resource-links">
            <li><a href="https://github.com/mohammadjaminur/greenload-forecast" target="_blank" rel="noopener noreferrer">Code</a></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>

  <h2 id="llms">LLMs: fine-tuning &amp; benchmarking</h2>

  <ul class="project-groups">
    <li>
      <strong class="group-title">Fine-tuning an LLM to write numerically accurate code</strong>
      <p class="group-desc">AI-written math code often passes its tests yet returns wrong numbers, because the tests compare against imprecise reference values. A third of the base model's "passing" answers were numerically inaccurate. I fine-tuned Qwen3-1.7B with a supervised warm-up followed by GRPO reinforcement learning, rewarding precise answers. Standard pass/fail rewards taught the model to copy formulas instead of fixing them; rewards for numerical precision kept the skill.</p>
    </li>
    <li>
      <strong class="group-title">Benchmarking LLM and generative-AI inference on cloud and edge GPUs <span class="group-note">(with Dr.&nbsp;Shaolei Ren)</span></strong>
      <p class="group-desc">A benchmarking toolkit that runs six generative models (Llama-2-7B, Stable Diffusion v1.5 and v2.1, ControlNet, Riffusion, and TrOCR) through one measurement pipeline. It records latency, GPU power, and energy per prompt, showing when cloud hardware is more efficient and when edge hardware uses less energy. Published in ACM SIGMETRICS Performance Evaluation Review (AI Crossroads), 2025.</p>
      <ul class="resource-links">
        <li><a href="https://github.com/mohammadjaminur/LLM_benchmarking" target="_blank" rel="noopener noreferrer">Code</a></li>
      </ul>
    </li>
  </ul>

  <h2 id="unlearning">Machine unlearning</h2>
  <p>Privacy laws let people ask for their data to be removed. Machine-unlearning methods claim to erase that data's influence from a trained model without retraining it from scratch.</p>

  <ul class="project-groups">
    <li>
      <strong class="group-title">Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining <span class="group-note">(first author; under review at IEEE SaTML 2027)</span></strong>
      <p class="group-desc">I tested published unlearning methods for offline reinforcement-learning agents by comparing "unlearned" agents with agents retrained without the deleted data, using statistical tests and a membership-inference attack. Data removed by published "certified" methods could still be detected. Lowering the value an agent assigns to the deleted data is not the same as deleting the data, so those guarantees do not hold.</p>
    </li>
    <li>
      <strong class="group-title">PALMU: correcting the hidden cost of forgetting in self-training models <span class="group-note">(second author; under review at ICLR 2027)</span></strong>
      <p class="group-desc">Self-training models learn from labels they generate themselves, so removing data can quietly reduce accuracy elsewhere in the model. PALMU measures and corrects that loss.</p>
    </li>
  </ul>

  <h2 id="anomaly">Anomaly detection &amp; data poisoning <span style="font-weight:500;color:var(--muted)">(M.S. research with Dr.&nbsp;Shameek Bhattacharjee, Western Michigan University)</span></h2>
  <p>These detectors separate attacks and operational incidents from normal changes in transportation and power-system data. We also tested whether they stay reliable when an attacker poisons their training data.</p>

  <ul class="project-groups">
    <li>
      <strong class="group-title">Anomaly detection in smart systems <span class="group-note">(smart meters &amp; transportation)</span></strong>
      <p class="group-desc">This work covers two detection settings, transportation networks and power grids, and a shared security problem: whether the detectors still work after an attacker poisons their training data.</p>
      <ul class="sub-projects">
        <li>
          <p class="sub-title">Smart transportation incident detection</p>
          <p class="sub-note">A two-layer detector that clusters similar road segments and learns normal behavior for each cluster with quantile regression. On Nashville's city-wide traffic data, it found incidents with about a 90% true-positive rate and a 3% false-positive rate. The ICCPS 2022 paper was nominated for Best Paper, and a TCPS 2024 follow-up scaled the method to larger city networks.</p>
          <ul class="resource-links">
            <li><a href="https://github.com/mohammadjaminur/ICCPS22" target="_blank" rel="noopener noreferrer">Code</a></li>
          </ul>
        </li>
        <li>
          <p class="sub-title">Smart-grid attack detection under data poisoning</p>
          <p class="sub-note">We designed a detector for smart-grid measurements and tested whether it remained accurate when an attacker deliberately corrupted part of its training data.</p>
          <ul class="resource-links">
            <li><a href="https://github.com/mohammadjaminur/CPSS22" target="_blank" rel="noopener noreferrer">Code</a></li>
          </ul>
        </li>
        <li>
          <p class="sub-title">Poisoning attacks against quantile-regression anomaly detectors</p>
          <p class="sub-note">A data-poisoning attack, solved with Lagrangian optimization, that slips small, hard-to-notice changes into a detector's training data. It skewed the detectors more efficiently than gradient-based attacks, and we evaluated defenses that restored detection accuracy.</p>
          <ul class="resource-links">
            <li><a href="https://github.com/mohammadjaminur/quantile-poison-iwspa25" target="_blank" rel="noopener noreferrer">Code</a></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>

  <h2 id="other">Other projects</h2>

  <ul class="project-groups">
    <li>
      <strong class="group-title">Reinforcement learning from pixels</strong>
      <p class="group-desc">I trained PPO and TD3 agents to drive in CarRacing using only screen images, and fixed bugs that made training look healthy while the car drove badly. The agents beat random driving on all 15 test tracks, and the best lap cleared the environment's "solved" score.</p>
      <ul class="resource-links">
        <li><a href="https://github.com/mohammadjaminur/carracing-ppo-td3" target="_blank" rel="noopener noreferrer">Code</a></li>
      </ul>
    </li>
    <li>
      <strong class="group-title">Blockchain-system security</strong>
      <p class="group-desc">I contributed to two surveys. One connects threats at each layer of a blockchain system with the methods used to detect them. The other compares consensus algorithm families and identifies unresolved deployment problems.</p>
    </li>
  </ul>
  <a class="more-link" href="{{ '/publications/' | relative_url }}">Full papers &amp; venues on Publications →</a>
</div>
