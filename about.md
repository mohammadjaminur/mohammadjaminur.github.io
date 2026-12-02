---
layout: default
title: About
description: Mohammad Jaminur Islam's background as an AI/ML engineer, with technical skills, experience, education, and awards.
---

<div class="wrap">
  <p class="kicker">About</p>
  <h1>About me</h1>
  <p class="lede">I'm an AI/ML engineer and a Computer Science Ph.D. candidate at UC Riverside, finishing in June 2027. I build machine-learning systems that make costly decisions cheaper and more trustworthy: learning-to-rank recommenders, online convex optimization and forecasting for resource allocation, LLM fine-tuning and inference benchmarking, and tests of whether machine unlearning actually deletes data.</p>

  <p>With my Ph.D. advisor, Dr.&nbsp;Michalis Faloutsos, I build ranking systems that recommend which Internet hosts to probe for malware command-and-control (C2) servers. With Dr.&nbsp;Shaolei Ren, I worked on online optimization and forecast-driven scheduling for AI data centers and benchmarked the energy cost of LLM and generative-AI inference. During my M.S. at Western Michigan University (2021), I built anomaly detectors for transportation and smart-grid data with Dr.&nbsp;Shameek Bhattacharjee. I earned my B.Sc. from BUET in 2016, then spent three years as a backend software engineer at Reve Systems in Dhaka.</p>

  <p>I'm looking for AI/ML Engineer roles starting Summer 2027. I'm also open to Applied Scientist and research positions, including postdoctoral roles, that focus on building and shipping ML systems.</p>

  <h2>Technical skills</h2>
  <ul class="highlight-list">
    <li>
      <strong>Machine learning</strong>
      <p>PyTorch, Hugging Face (Transformers, TRL), LoRA fine-tuning, reinforcement learning (PPO, TD3, GRPO), learning-to-rank, LightGBM, scikit-learn, d3rlpy</p>
    </li>
    <li>
      <strong>Optimization &amp; systems</strong>
      <p>Online convex optimization, model-predictive control, CVXPY, SciPy; GPU energy profiling on NVIDIA A100 and L4; OpenMP, MPI</p>
    </li>
    <li>
      <strong>Languages</strong>
      <p>Python, Java, C/C++, SQL, CUDA C</p>
    </li>
    <li>
      <strong>Backend &amp; data</strong>
      <p>Spring, REST APIs, Flask, MySQL, Apache Tomcat; pandas, NumPy, PySpark, Dask</p>
    </li>
  </ul>

  <h2>Experience</h2>
  <ul class="timeline">
    <li>
      <span class="when">Fall 2022 – Present</span>
      <p class="what">Graduate Research Assistant · UC Riverside</p>
      <p class="detail">Built learning-to-rank (LightGBM) models that recommend which hosts to probe for C2 servers, leading to 9× more confirmed detections on the same scanning budget. Built online allocation algorithms and GRU-plus-MPC schedulers for AI data centers, an LLM inference energy benchmark on A100 and L4 GPUs, and statistical and membership-inference tests of machine unlearning. I have also been a teaching assistant for six courses; see <a href="{{ '/teaching/' | relative_url }}">Teaching</a>.</p>
    </li>
    <li>
      <span class="when">Fall 2019 – Spring 2021</span>
      <p class="what">Graduate Research Assistant · Western Michigan University</p>
      <p class="detail">Built anomaly detectors for traffic and smart-grid sensor data using clustering and quantile regression, then designed data-poisoning attacks against them and defenses.</p>
    </li>
    <li>
      <span class="when">Aug 2016 – July 2019</span>
      <p class="what">Software Engineer · Reve Systems, Dhaka</p>
      <p class="detail">Backend engineer on business (ERP) and telecom products, from design to deployment. Built Java/Spring backends and REST APIs for inventory and electronic billing, which cut processing time by about 40% and billing errors by about 80%. Built a C/C++ packet-capture tool that decodes obfuscated VoIP traffic.</p>
    </li>
  </ul>

  <h2>Education</h2>
  <ul class="timeline">
    <li>
      <span class="when">2022 – 2027 (expected June)</span>
      <p class="what">Ph.D. in Computer Science</p>
      <p class="detail">University of California, Riverside · Advisor: Dr.&nbsp;Michalis Faloutsos · Dean's Distinguished Fellowship</p>
    </li>
    <li>
      <span class="when">2019 – 2021</span>
      <p class="what">M.S. in Computer Science (AI &amp; Security)</p>
      <p class="detail">Western Michigan University · Advisor: Dr.&nbsp;Shameek Bhattacharjee</p>
    </li>
    <li>
      <span class="when">2011 – 2016</span>
      <p class="what">B.Sc. in Computer Science and Engineering</p>
      <p class="detail">Bangladesh University of Engineering and Technology (BUET)</p>
    </li>
  </ul>

  <h2>Awards</h2>
  <ul class="timeline">
    <li>
      <span class="when">2022</span>
      <p class="what">ICCPS 2022 Best Paper Nominee</p>
      <p class="detail">Anomaly-based incident detection in large-scale smart transportation systems.</p>
    </li>
    <li>
      <span class="when">2016</span>
      <p class="what">Best Undergraduate Thesis Award <span class="badge">Top 10</span></p>
      <p class="detail">Placed 9th out of 60 groups in the undergraduate thesis competition at BUET.</p>
    </li>
  </ul>

  <h2>Contact</h2>
  <p><a href="mailto:{{ site.email }}">{{ site.email }}</a></p>
</div>
