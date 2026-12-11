---
layout: default
title: Home
layout_class: home
description: Mohammad Jaminur Islam is a Ph.D. candidate at UC Riverside researching the security of autonomous and adaptive AI systems: securing AI and cyber-physical systems, machine unlearning, online workload allocation for AI data centers, and security and AI measurement.
---

<div class="wrap">
  <section class="intro">
    <img class="intro-photo" src="{{ '/photo.jpg' | relative_url }}" alt="Portrait of Mohammad Jaminur Islam" width="150" height="150">
    <div>
      <h1 class="profile-name">Mohammad Jaminur Islam</h1>
      <p class="profile-role">Ph.D. Candidate in Computer Science, UC Riverside</p>
      <p class="profile-focus">Security of autonomous and adaptive AI systems</p>
      <p class="profile-seeking">Seeking <strong>AI/ML engineering</strong>, <strong>industry research</strong>, and <strong>academic research</strong> positions starting Summer 2027.</p>
    </div>
  </section>

  <h2>About me</h2>
  <div class="bio">
    <p>I'm a Ph.D. candidate in Computer Science at UC Riverside, graduating in June 2027. I'm fortunate to be advised by Dr.&nbsp;Michalis Faloutsos, Dr.&nbsp;Zhaowei Tan, and Dr.&nbsp;Shaolei Ren. I study how attackers and bad data can steer the decisions of AI systems, and how to detect, limit, and recover from that influence.</p>
    <p>I earned my B.Sc. in Computer Science and Engineering from BUET, then spent three years as a backend software engineer at Reve Systems, building inventory and billing services and a decoder for VoIP traffic. During my M.S. at Western Michigan University, I was fortunate to work with Dr.&nbsp;Shameek Bhattacharjee on anomaly detection and data poisoning, work that earned a Best Paper nomination at ICCPS 2022. At UC Riverside, I joined Dr.&nbsp;Ren's lab to work on AI data centers, and I work with Dr.&nbsp;Faloutsos and Dr.&nbsp;Tan on finding malicious Internet infrastructure.</p>
    <p>Alongside research, I have been a teaching assistant for six courses at UC Riverside, given guest lectures on deep neural networks and generative models, and coached 15 student startup teams. I'm a recipient of the Dean's Distinguished Fellowship.</p>
  </div>

  <h2>Research</h2>
  <ul class="oneliners home-research">
    <li>
      <p class="ol-title"><a href="{{ '/research/#security' | relative_url }}">Securing AI and cyber-physical systems</a></p>
      <p class="ol-desc">I build anomaly detectors for city-scale sensor networks, then attack them. My traffic incident detector reached a <strong>90% true-positive rate at 3% false positives</strong> across 25 traffic clusters (ICCPS 2022 Best Paper Nominee; ACM TCPS), and my poisoning attacks show how small changes to training data shift a detector's thresholds (ACM IWSPA 2025).</p>
    </li>
    <li>
      <p class="ol-title"><a href="{{ '/research/#unlearning' | relative_url }}">Machine unlearning</a></p>
      <p class="ol-desc">I test whether deleting data from a trained model really removes it. Auditing unlearning for offline reinforcement-learning agents against retraining without the data, I found that a published method <strong>closed only 8–19% of the gap</strong> (IEEE SaTML 2027, under review). I also co-authored PALMU, which restores the accuracy self-training models lose when they forget (ICLR 2027, under review).</p>
    </li>
    <li>
      <p class="ol-title"><a href="{{ '/research/#optimization' | relative_url }}">Online workload allocation for AI data centers</a></p>
      <p class="ol-desc">I design online decision-making algorithms that choose where and when AI data centers run their workloads as demand, electricity prices, water use, and carbon intensity change, reducing the cost and environmental and public-health impact of data-center operation. My health-aware scheduler <strong>cut the worst regional health cost by 43%</strong> versus no shifting (IEEE TSUSC, under review), and equity-aware shifting <strong>lowered scheduling cost by 10.8%</strong> while easing the burden on the worst-hit region (NeurIPS 2024 CCAI workshop). I also contributed to online allocation with worst-case guarantees that uses ML predictions when they are reliable (ACM SIGMETRICS 2024).</p>
    </li>
    <li>
      <p class="ol-title"><a href="{{ '/research/#measurement' | relative_url }}">Security and AI measurement</a></p>
      <p class="ol-desc">I use past security reports to decide where to look for malicious Internet infrastructure. With the same scan budget, my learning-to-rank recommender BotPrint found <strong>45 confirmed Mirai and Gafgyt C2 servers versus 5</strong> for frequency-based selection. My DNS-expansion method put <strong>85% of later-reported C2 candidates in the top 20%</strong> of its ranking (PAM 2027, under review). I also measured the energy of generative-AI inference on cloud and edge GPUs (ACM SIGMETRICS PER 2025).</p>
    </li>
  </ul>
  <p><a class="more-link" href="{{ '/research/' | relative_url }}">Projects, code, and tools →</a></p>

  <h2>News</h2>
  <ul class="news">
    <li><span class="news-when">Dec 2026</span><p><em>Value Suppression Is Not Evidence of Deletion</em> is now on <a href="https://arxiv.org/abs/2612.11626" target="_blank" rel="noopener noreferrer">arXiv</a>.</p></li>
    <li><span class="news-when">Nov 2026</span><p>Passed my dissertation proposal defense, and submitted <em>From Seeds to Leads</em> (C2 discovery through DNS expansion) to <strong>PAM 2027</strong>.</p></li>
    <li><span class="news-when">Sep 2026</span><p>Submitted two machine-unlearning papers: <em>Value Suppression</em> to <strong>IEEE SaTML 2027</strong> and <em>PALMU</em> to <strong>ICLR 2027</strong>.</p></li>
    <li><span class="news-when">Fall 2026</span><p>Coached 15 student startup teams (75 students) in CS 175, Entrepreneurship in Computing.</p></li>
    <li><span class="news-when">Jan 2026</span><p>Submitted <em>HealthLS</em>, on the public-health impact of data centers, to <strong>IEEE Transactions on Sustainable Computing</strong>.</p></li>
    <li><span class="news-when">Sep 2025</span><p>Passed my written and oral qualifying exams.</p></li>
    <li><span class="news-when">May 2025</span><p>Three publications through August: <strong>ACM SIGMETRICS PER</strong> (generative-AI inference), <strong>ACM IWSPA</strong> (poisoning attacks), and <strong>Future Internet</strong> (blockchain security).</p></li>
    <li><span class="news-when">Dec 2024</span><p>Equity-aware workload shifting for AI data centers published at the <strong>NeurIPS</strong> workshop on Tackling Climate Change with Machine Learning.</p></li>
    <li><span class="news-when">Feb 2024</span><p>Published online allocation work at <strong>ACM SIGMETRICS</strong>, then incident detection in <strong>ACM Transactions on Cyber-Physical Systems</strong> (May).</p></li>
    <li><span class="news-when">Apr 2023</span><p>Blockchain consensus survey accepted at <strong>IEEE Access</strong>.</p></li>
    <li><span class="news-when">Jul 2022</span><p>Joined Dr.&nbsp;Ren's lab, and started my Ph.D. at UC Riverside in September.</p></li>
    <li><span class="news-when">May 2022</span><p>Published at <strong>ACM CPSS</strong>, then at <strong>ICCPS</strong> (June) as a <strong>Best Paper Nominee</strong>.</p></li>
    <li><span class="news-when">2021</span><p>Completed my M.S. at Western Michigan University and continued there as a Ph.D. student until June 2022.</p></li>
    <li><span class="news-when">Aug 2019</span><p>Left Reve Systems (July) and joined Western Michigan University.</p></li>
    <li><span class="news-when">Aug 2016</span><p>Graduated from BUET (March) and joined Reve Systems.</p></li>
    <li><span class="news-when">Dec 2015</span><p>Undergraduate thesis poster placed 9th of 60 groups (Best Undergraduate Thesis Award).</p></li>
  </ul>
</div>
