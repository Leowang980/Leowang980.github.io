---
layout: single
title: "CV"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

<main class="cv-page">
  <section class="cv-hero">
    <div>
      <p class="section-kicker">Curriculum Vitae</p>
      <h1>Xiuying Wang</h1>
      <p>BSc Engineering student researching structured decision-making, efficient learning, and egocentric AI. Based in Beijing and available for an internship through June 2027.</p>
    </div>
    <div class="cv-hero__links">
      <a href="mailto:leowang980@outlook.com">leowang980@outlook.com</a>
      <a href="https://scholar.google.com/citations?user=wIUgjFoAAAAJ&hl=zh-CN&oi=ao">Google Scholar</a>
      <a href="https://www.linkedin.com/in/xiuying-wang-727428337/">LinkedIn</a>
      <a href="https://leowang980.github.io/">Website</a>
      <a class="cv-hero__download" href="/files/XiuyingWang.pdf" target="_blank" rel="noopener">
        <i class="fa-solid fa-file-arrow-down" aria-hidden="true"></i>
        Download CV as PDF
      </a>
    </div>
  </section>

  <section class="cv-section" id="education">
    <h2 class="cv-section__title">Education</h2>
    <div class="cv-section__body">
      <article class="cv-item">
        <div class="cv-item__topline">
          <h3>Beijing University of Posts and Telecommunications</h3>
          <span class="cv-item__meta">Sep 2023 - July 2027</span>
        </div>
        <p>Bachelor of Science (Engineering) in Internet of Things Engineering</p>
        <ul class="cv-list">
          <li>Average mark of 91/100 and GPA of 3.78/4.0 (top 10%)</li>
          <li>Expected classification: First-Class Honours</li>
        </ul>
      </article>
    </div>
  </section>

  <section class="cv-section" id="publications">
    <h2 class="cv-section__title">Publications</h2>
    <div class="cv-section__body publication-list">
      {% for paper in site.data.cv_papers.published %}
      <article class="publication" id="{{ paper.id }}">
        <div class="publication__venue">{{ paper.venue }}</div>
        <div class="publication__content">
          <h3>{{ paper.title | escape }}</h3>
          <p class="publication__authors">{{ paper.authors | escape | replace: 'Xiuying Wang', '<strong class="author-self">Xiuying Wang</strong>' }}</p>
        </div>
      </article>
      {% endfor %}
    </div>
  </section>

  <section class="cv-section" id="under-review">
    <h2 class="cv-section__title">Under Review</h2>
    <div class="cv-section__body publication-list">
      {% for paper in site.data.cv_papers.under_review %}
      <article class="publication" id="{{ paper.id }}">
        <div class="publication__venue">{{ paper.venue }}</div>
        <div class="publication__content">
          <h3>{{ paper.title | escape }}</h3>
          <p class="publication__authors">{{ paper.authors | escape | replace: 'Xiuying Wang', '<strong class="author-self">Xiuying Wang</strong>' }}</p>
        </div>
      </article>
      {% endfor %}
    </div>
  </section>

  <section class="cv-section" id="research">
    <h2 class="cv-section__title">Research Experience</h2>
    <div class="cv-section__body">
      <article class="cv-item">
        <div class="cv-item__topline">
          <h3>Queen Mary University of London</h3>
          <span class="cv-item__meta">Aug 2026 – Present</span>
        </div>
        <p>Working with Dr. Changjae Oh on egocentric audio-visual understanding. I lead research on reference-aware speaker diarization and transcription, and develop audio-based memory systems that trigger video capture on demand.</p>
      </article>

      <article class="cv-item">
        <div class="cv-item__topline">
          <h3>Multimedia Lab, Nanyang Technological University (MMLab-NTU)</h3>
          <span class="cv-item__meta">Oct 2024 - Mar 2026</span>
        </div>
        <p>Undergraduate Research Intern with Dr. Jingkang Yang in Ziwei Liu’s team · Singapore</p>
        <ul class="cv-list">
          <li><strong>EgoLife:</strong> supported the construction and annotation of the EgoLife dataset, and helped develop EgoRAG, a retrieval-augmented generation system for long-form egocentric video understanding.</li>
          <li><strong>Ego-R1:</strong> helped develop a reasoning agent and a benchmark for long egocentric videos, focusing on tool use and evaluation design.</li>
          <li><strong>Evaluation for Generation:</strong> surveyed how evaluators guide image and video generation through reinforcement learning, preference optimization, data selection, prompt refinement, and inference optimization.</li>
        </ul>
      </article>

      <article class="cv-item">
        <div class="cv-item__topline">
          <h3>Intelligent and Distributed Computing Lab, HUST & GenMI Research Lab, MBZUAI</h3>
          <span class="cv-item__meta">Mar 2024 - Present</span>
        </div>
        <p>Working closely with Yichen Li (Ph.D. Student) · Wuhan, China</p>
        <ul class="cv-list">
          <li><strong>Heterogeneous Federated Learning:</strong> developed a feature-distillation framework for clients with different model architectures.</li>
          <li><strong>Federated Continual Learning:</strong> led research on decoupled replay and statistical prototype regularization to mitigate catastrophic forgetting.</li>
        </ul>
      </article>
    </div>
  </section>

  <section class="cv-section" id="experience">
    <h2 class="cv-section__title">Working Experience</h2>
    <div class="cv-section__body">
      <article class="cv-item">
        <h3>Research Engineering Internships</h3>
        <ul class="cv-list">
          <li><strong>Action Intelligence</strong> (Shanghai, May–Aug 2026) — worked with Dr. Jingkang Yang on egocentric data collection and processed multimodal recordings from Project Aria smart glasses.</li>
          <li><strong>Synvo.ai &amp; MMLab-NTU</strong> (Singapore, Aug 2025 – Mar 2026) — led development of a vision-language copilot for retail in Chen Change Loy's team.</li>
        </ul>
      </article>
    </div>
  </section>

  <section class="cv-section" id="awards">
    <h2 class="cv-section__title">Awards</h2>
    <div class="cv-section__body">
      <ul class="skills-list">
        <li>Undergraduate Merit Scholarship (Third Class), Beijing University of Posts and Telecommunications</li>
        <li>Second Prize, Lanqiao Cup C++ Programming Competition</li>
      </ul>
    </div>
  </section>

  <section class="cv-section" id="interests">
    <h2 class="cv-section__title">Research Interests</h2>
    <div class="cv-section__body tag-grid">
      <article class="tag-block">
        <h3>Structured Decision-Making</h3>
        <p>Discriminative foundation models, probabilistic option selection, and reusable decision capabilities for agents.</p>
      </article>
      <article class="tag-block">
        <h3>Efficient Learning &amp; Inference</h3>
        <p>Knowledge distillation, lightweight adaptation, training-free routing, and LoRA composition.</p>
      </article>
      <article class="tag-block">
        <h3>Evaluation &amp; Reliability</h3>
        <p>Cross-task generalization, robustness, probability calibration, and uncertainty estimation.</p>
      </article>
      <article class="tag-block">
        <h3>Continual &amp; Reinforcement Learning</h3>
        <p>Learning from interaction, mitigating catastrophic forgetting, and improving decision quality.</p>
      </article>
    </div>
  </section>

  <section class="cv-section" id="skills">
    <h2 class="cv-section__title">Skills</h2>
    <div class="cv-section__body">
      <ul class="skills-list">
        <li><strong>Programming:</strong> Python, C/C++, Java, MATLAB</li>
        <li><strong>Deep Learning & Multimodal AI:</strong> PyTorch, Transformers, LLMs/VLMs, RAG, agentic multimodal systems</li>
        <li><strong>Computer Vision & Egocentric Systems:</strong> Detection, segmentation, ReID, hand-pose estimation, AprilTag calibration, smart glasses/IMU data collection</li>
        <li><strong>Decision Models &amp; Adaptation:</strong> System One models, structured probabilistic routing, and LoRA composition</li>
        <li><strong>Learning Methods:</strong> Knowledge distillation, reinforcement learning, continual learning, and federated learning</li>
        <li><strong>Generative Modeling:</strong> Diffusion models and flow matching</li>
        <li><strong>Tools:</strong> Model deployment, distributed training, vector databases, Linux, Git, Docker</li>
      </ul>
    </div>
  </section>

  <section class="cv-section" id="language">
    <h2 class="cv-section__title">Language</h2>
    <div class="cv-section__body">
      <div class="language-row">
        <span><strong>English:</strong> CEFR C1 (IELTS 7.0)</span>
        <span><strong>Chinese:</strong> Native</span>
      </div>
    </div>
  </section>
</main>
