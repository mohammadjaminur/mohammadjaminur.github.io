---
layout: default
title: About
description: Mohammad Jaminur Islam's background as an AI/ML engineer, with experience, technical skills, education, and awards.
---

<div class="wrap wrap-wide">
  <h1>About</h1>

  <div class="about-grid">
    <aside class="facts-card" aria-label="Quick facts">
      <dl>
        <div><dt>Based in</dt><dd>Riverside, CA</dd></div>
        <div><dt>Available</dt><dd>Full-time from Summer 2027</dd></div>
        <div><dt>Roles</dt><dd>AI/ML Engineer · Applied Scientist · Research</dd></div>
        <div><dt>Degree</dt><dd>Ph.D. in Computer Science, UC Riverside (June 2027)</dd></div>
        <div><dt>Industry</dt><dd>3 years as a backend software engineer</dd></div>
      </dl>
      <p class="facts-links">
        <a class="btn btn-primary btn-sm" href="{{ '/Mohammad_Jaminur_Islam_Resume.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Resume (PDF)</a>
        <a class="btn btn-sm" href="mailto:{{ site.email }}">Email</a>
      </p>
    </aside>

    <div class="about-main">
      <p class="lede">I'm an AI/ML engineer finishing my Ph.D. in Computer Science at UC Riverside. I build learning-to-rank recommenders, online optimization and forecasting systems, and LLM fine-tuning and benchmarking pipelines. Before my Ph.D., I spent three years as a backend software engineer.</p>

      <h2>Experience</h2>
      <ul class="xp">
        <li>
          <div class="xp-head"><p class="xp-role">Graduate Research Assistant · UC Riverside</p><span class="xp-when">2022 – Present</span></div>
          <ul class="xp-points">
            <li>Built learning-to-rank (LightGBM) recommenders that choose which Internet hosts to probe for malware C2 servers: <strong>9× more confirmed detections</strong> on the same scanning budget.</li>
            <li>Built online allocation algorithms and GRU-plus-MPC schedulers for AI data centers: <strong>10.8% lower scheduling cost</strong> in simulation.</li>
            <li>Built an energy and latency benchmark for LLM and generative-AI inference, and statistical and membership-inference tests showing that data removed by published unlearning methods can still be detected.</li>
            <li>Teaching assistant for six courses, mostly Introduction to AI. See <a href="{{ '/teaching/' | relative_url }}">Teaching</a>.</li>
          </ul>
        </li>
        <li>
          <div class="xp-head"><p class="xp-role">Graduate Research Assistant · Western Michigan University</p><span class="xp-when">2019 – 2021</span></div>
          <ul class="xp-points">
            <li>Built anomaly detectors for traffic and smart-grid sensor data with clustering and quantile regression: <strong>~90% of incidents caught at a 3% false-positive rate</strong> (ICCPS 2022 Best Paper nominee).</li>
            <li>Designed data-poisoning attacks against these detectors, and defenses.</li>
          </ul>
        </li>
        <li>
          <div class="xp-head"><p class="xp-role">Software Engineer · Reve Systems, Dhaka</p><span class="xp-when">2016 – 2019</span></div>
          <ul class="xp-points">
            <li>Built Java/Spring backends and REST APIs for inventory and electronic billing: <strong>~40% faster processing and ~80% fewer billing errors</strong>.</li>
            <li>Built a C/C++ packet-capture tool that decodes obfuscated VoIP traffic: <strong>40% fewer unauthorized VoIP calls</strong>.</li>
          </ul>
        </li>
      </ul>

      <h2>Skills</h2>
      <div class="skill-groups">
        <div><p class="skill-label">Machine learning</p><ul class="stack"><li>PyTorch</li><li>Hugging Face Transformers</li><li>TRL</li><li>LoRA fine-tuning</li><li>Reinforcement learning (PPO, TD3, GRPO)</li><li>Learning-to-rank</li><li>LightGBM</li><li>scikit-learn</li><li>d3rlpy</li></ul></div>
        <div><p class="skill-label">Optimization</p><ul class="stack"><li>Online convex optimization</li><li>Model-predictive control</li><li>CVXPY</li><li>SciPy</li></ul></div>
        <div><p class="skill-label">Languages</p><ul class="stack"><li>Python</li><li>Java</li><li>C/C++</li><li>SQL</li><li>CUDA C</li></ul></div>
        <div><p class="skill-label">Backend &amp; data</p><ul class="stack"><li>Spring</li><li>REST APIs</li><li>Flask</li><li>MySQL</li><li>Apache Tomcat</li><li>pandas</li><li>NumPy</li><li>PySpark</li><li>Dask</li></ul></div>
        <div><p class="skill-label">Systems</p><ul class="stack"><li>GPU energy profiling</li><li>OpenMP</li><li>MPI</li></ul></div>
      </div>

      <h2>Education</h2>
      <ul class="compact-list">
        <li><div><p class="cl-title">Ph.D. in Computer Science</p><p class="cl-detail">University of California, Riverside · Advisor: Dr.&nbsp;Michalis Faloutsos</p></div><span class="cl-when">2022 – 2027</span></li>
        <li><div><p class="cl-title">M.S. in Computer Science (AI &amp; Security)</p><p class="cl-detail">Western Michigan University · Advisor: Dr.&nbsp;Shameek Bhattacharjee</p></div><span class="cl-when">2019 – 2021</span></li>
        <li><div><p class="cl-title">B.Sc. in Computer Science and Engineering</p><p class="cl-detail">Bangladesh University of Engineering and Technology (BUET)</p></div><span class="cl-when">2011 – 2016</span></li>
      </ul>

      <h2>Awards</h2>
      <ul class="compact-list">
        <li><div><p class="cl-title">Dean's Distinguished Fellowship</p><p class="cl-detail">University of California, Riverside</p></div></li>
        <li><div><p class="cl-title">Best Paper Nominee, ICCPS 2022</p><p class="cl-detail">Anomaly-based incident detection in large-scale smart transportation systems</p></div><span class="cl-when">2022</span></li>
        <li><div><p class="cl-title">Best Undergraduate Thesis Award</p><p class="cl-detail">Placed 9th of 60 groups at BUET</p></div><span class="cl-when">2016</span></li>
      </ul>
    </div>
  </div>
</div>
