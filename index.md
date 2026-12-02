---
layout: default
title: Home
layout_class: home
description: Mohammad Jaminur Islam is an AI/ML engineer and UC Riverside Ph.D. candidate working on recommender and learning-to-rank systems, online convex optimization, LLM fine-tuning and benchmarking, and machine unlearning.
---

<div class="wrap wrap-wide">
  <section class="hero-card">
    <p class="job-banner">I am looking for <strong>AI/ML Engineer</strong> roles starting Summer 2027. I am also open to <strong>Applied Scientist</strong> and research roles, including postdoctoral positions, where the work centers on building and shipping ML systems. <a href="mailto:{{ site.email }}">Get in touch</a></p>

    <div class="profile">
    <img class="avatar avatar-lg" src="{{ '/profile.jpg' | relative_url }}" alt="Portrait of Mohammad Jaminur Islam" width="160" height="160">
    <div>
      <h1 class="profile-name">Mohammad Jaminur Islam</h1>
      <p class="profile-pitch">I build machine-learning systems that make costly decisions cheaper and more trustworthy: what to rank first, where and when to run workloads, and how to fine-tune and measure LLMs.</p>
      <p class="profile-role">AI/ML Engineer · Ph.D. Candidate in Computer Science, UC Riverside · Available Summer 2027</p>

      <p class="profile-bio">I have built learning-to-rank recommenders that decide which Internet hosts to probe first for malware servers, online convex optimization algorithms and forecast-driven schedulers for AI data centers, an energy and latency benchmark for LLM and generative-AI inference on NVIDIA A100 and L4 GPUs, and an LLM fine-tuned with SFT and GRPO to write numerically accurate code. I also test whether machine-unlearning methods actually delete data from trained models. Before my Ph.D., I spent three years as a backend software engineer shipping Java/Spring systems.</p>
      <p class="tag-row">
        <span class="tag">Recommender Systems &amp; Learning-to-Rank</span>
        <span class="tag">Online Convex Optimization</span>
        <span class="tag">LLM Fine-Tuning (SFT, GRPO)</span>
        <span class="tag">LLM Benchmarking</span>
        <span class="tag">Machine Unlearning</span>
        <span class="tag">Anomaly Detection</span>
      </p>
    </div>
    </div>
  </section>

  <h2>What I've built</h2>
  <ul class="highlight-list">
    <li>
      <strong>Recommender system for threat hunting (learning-to-rank)</strong>
      <p>Scanning the whole Internet for malware command-and-control (C2) servers is slow and expensive. I built learning-to-rank and gradient-boosted (LightGBM) models, trained on years of DNS records, server fingerprints, and public threat reports, that recommend which hosts to probe first. On the same scanning budget, the ranked list led to 9× more confirmed C2 detections than the standard approach.</p>
    </li>
    <li>
      <strong>Online convex optimization &amp; forecasting</strong>
      <p>Online allocation algorithms for a budget that replenishes over time when future demand is unknown, including a learning-augmented version that follows an ML predictor when it helps and keeps a worst-case guarantee when it does not (ACM SIGMETRICS 2024). I also built GRU forecasters that feed a model-predictive-control scheduler for AI data centers; in simulation, cost fell 10.8% and the worst-hit region's footprint fell about 30%.</p>
    </li>
    <li>
      <strong>LLM fine-tuning</strong>
      <p>Fine-tuned Qwen3-1.7B with supervised warm-up and GRPO reinforcement learning to write numerically accurate code. A third of the base model's "passing" answers returned wrong numbers. Standard pass/fail rewards taught the model to copy formulas; rewards for numerical precision kept the skill.</p>
    </li>
    <li>
      <strong>LLM &amp; generative-AI inference benchmarking</strong>
      <p>Built a benchmarking toolkit that measures latency, GPU power, and energy per prompt for six generative models, including Llama-2-7B and Stable Diffusion, on NVIDIA A100 and L4 GPUs, showing when cloud hardware is more efficient and when edge hardware uses less energy (ACM SIGMETRICS PER 2025).</p>
    </li>
    <li>
      <strong>Machine unlearning</strong>
      <p>Unlearning methods claim to erase data from a trained model without retraining. I compared "unlearned" reinforcement-learning agents with agents retrained without the data, using statistical tests and a membership-inference attack, and showed that data removed by published methods could still be detected (<em>Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining</em>, under review at IEEE SaTML 2027). I am also second author on PALMU, unlearning for self-training models (under review at ICLR 2027).</p>
    </li>
    <li>
      <strong>Anomaly detection <span style="font-weight:500;color:var(--muted)">(M.S. research)</span></strong>
      <p>A city-scale traffic incident detector that clusters similar road segments and learns normal behavior with quantile regression. It caught about 90% of incidents at a 3% false-positive rate on Nashville data (ICCPS 2022 Best Paper nominee). I also designed data-poisoning attacks against these detectors, along with defenses.</p>
    </li>
  </ul>
  <a class="more-link" href="{{ '/research/' | relative_url }}">All projects &amp; code →</a>

  <h2>Selected publications</h2>
  <ul class="featured-list">
    <li>
      <span class="venue-tag">ACM SIGMETRICS 2024</span>
      <p class="pub-title">Online Allocation with Replenishable Budgets: Worst Case and Beyond</p>
      <p class="pub-note">Online optimization with worst-case guarantees, plus a learning-augmented variant that uses ML predictions when they are reliable.</p>
    </li>
    <li>
      <span class="venue-tag">ACM SIGMETRICS PER 2025 · AI Crossroads</span>
      <p class="pub-title">A Case Study of Environmental Footprints for Generative AI Inference: Cloud versus Edge</p>
      <p class="pub-note">An inference benchmark of latency, power, and energy for six generative models, including Llama-2-7B, on cloud and edge GPUs.</p>
    </li>
    <li>
      <span class="venue-tag">NeurIPS 2024 · CCAI Workshop</span>
      <p class="pub-title">Equity-Aware Spatial-Temporal Workload Shifting for Sustainable AI Data Centers</p>
      <p class="pub-note">A scheduler that shifts AI workloads across time and location without placing most of the environmental burden on one region.</p>
    </li>
    <li>
      <span class="venue-tag">ICCPS 2022 · Best Paper Nominee</span>
      <p class="pub-title">Anomaly-based Incident Detection in Large Scale Smart Transportation Systems</p>
      <p class="pub-note">A city-scale traffic detector that achieved about a 90% true-positive rate with a 3% false-positive rate.</p>
    </li>
  </ul>
  <a class="more-link" href="{{ '/publications/' | relative_url }}">All publications →</a>

  <h2>News</h2>
  <table class="news-table">
    <tbody>
      <tr>
        <td class="news-date">2026</td>
        <td class="news-body"><em>Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining</em>, our test of whether machine-unlearning methods actually delete data from reinforcement-learning agents, is under review at IEEE SaTML 2027.</td>
      </tr>
      <tr>
        <td class="news-date">2026</td>
        <td class="news-body"><em>PALMU</em>, on machine unlearning for self-training models, is under review at ICLR 2027. I am the second author.</td>
      </tr>
      <tr>
        <td class="news-date">2026</td>
        <td class="news-body">Our paper on the public-health cost of data-center load shifting is under review at IEEE Transactions on Sustainable Computing.</td>
      </tr>
      <tr>
        <td class="news-date">2025</td>
        <td class="news-body">Our benchmark of generative-AI inference in cloud and edge settings was accepted at the ACM SIGMETRICS AI Crossroads workshop.</td>
      </tr>
      <tr>
        <td class="news-date">2024</td>
        <td class="news-body">Our paper <em>Online Allocation with Replenishable Budgets</em> was published at ACM SIGMETRICS 2024.</td>
      </tr>
    </tbody>
  </table>
  <a class="more-link" href="{{ '/news/' | relative_url }}">All news &amp; timeline →</a>

  <h2>Teaching</h2>
  <ul class="highlight-list">
    <li>
      <strong>Graduate Teaching Assistant, six courses at UC Riverside</strong>
      <p>Mostly <span class="course-code">CS 170</span> (Introduction to Artificial Intelligence), with guest lectures on deep neural networks and generative models (GANs and autoencoders).</p>
    </li>
  </ul>
  <a class="more-link" href="{{ '/teaching/' | relative_url }}">Teaching experience →</a>
</div>
