---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html



---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hello👋! I am Mingzhe Li(李明哲), a second-year Ph.D student at [University of Massachusetts, Amherst](https://www.umass.edu), advised by Prof. [Shiqing Ma](https://people.cs.umass.edu/~shiqingma/).

I received my B.Eng in Cyberspace Security from [Wuhan University](https://cse.whu.edu.cn) in 2025. Before my time at WHU, I completed three years of study at the No.1 Middle School Affiliated to Central China Normal University [（华中师大一附中）](https://www.hzsdyfz.com.cn). 

My research focuses on **artificial intelligence security and privacy, Responsible Generative AI, and Agentic AI.**

You can find my [CV here](https://drive.google.com/file/d/1Jf5hgSD3TvGQ8l3M5ivik7ywHAGN_0vZ/view?usp=sharing).

<small>I am actively looking for a research internship for Summer 2027. Feel free to reach out!</small>



# 🔥 News
- *2026.10* &nbsp;&nbsp;🎉🎉 **[Learning What to Keep](https://openreview.net/forum?id=CrbncXxj6j)** was accepted to the ***NeurIPS 2026 TTCL Workshop***.
- *2026.10* &nbsp;🚀🚀 **[TAILOR](https://arxiv.org/abs/2610.00780)** released: [code](https://github.com/aaFrostnova/Tailor) is now open-sourced.
- *2026.09* &nbsp;&nbsp;🎉🎉 **[Latent Barrier Steering](https://arxiv.org/abs/2611.13227)** was accepted to ***NeurIPS 2026***.
- *2026.08* &nbsp;&nbsp;🎉🎉 **[Disappearing Ink: Obfuscation Breaks N-gram Code Watermarks in Theory and Practice](https://aclanthology.org/2026.findings-emnlp.1372/)** was accepted to ***EMNLP 2026***.
- *2026.07* &nbsp;&nbsp;🎉🎉 **[MetaState: Persistent Working Memory Enhances Reasoning in Discrete Diffusion Language Models](https://proceedings.colm.cc/paper_files/paper/2026/hash/d5a655b8b373737b4f2aea8f78e5e754-Abstract-Conference.html)** was accepted to ***COLM 2026***.
- *2026.05* &nbsp;🚀🚀 **[CiteTracer](https://github.com/aaFrostnova/CiteTracer)** released — code and dataset are now open-sourced.
- *2026.02* &nbsp;&nbsp;🎉🎉 **PROMPTMINER** is accepted to ***CVPR 2026***. See you in Denver!
- *2025.11* &nbsp;🚀🚀 **[PROMPTMINER](https://github.com/aaFrostnova/PromptMiner)** released — code is now open-sourced.
- *2025.04* &nbsp;🏆🏆  I am selected as an outstanding undergraduate graduate.
- *2025.01*: &nbsp;🎉🎉  **[PAPILLON](https://github.com/aaFrostnova/Papillon)** is accepted to ***Usenix Security 2025***.
- *2024.12*: &nbsp;🎉🎉  1 paper is accepted to ***IEEE TIFS 2025***.

# 📝 Selected Publications

For the full publication list, please see my [CV](https://drive.google.com/file/d/1Jf5hgSD3TvGQ8l3M5ivik7ywHAGN_0vZ/view?usp=sharing).

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/overview/Tailor.png' alt="tailor" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Made to Measure: Designing Image Watermarks to Specification**](https://arxiv.org/abs/2610.00780)

**Mingzhe Li**, Yuefeng Peng, Kejing Xia, Pranav Jeyakumar, Ruolan Leslie Famularo, Shiqing Ma

***Preprint***

[**Code**](https://github.com/aaFrostnova/Tailor)
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/overview/citetracer.png' alt="citetracer" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Source or It Didn't Happen: A Multi-Agent Framework for Citation Hallucination Detection**](https://arxiv.org/abs/2605.08583)

**Mingzhe Li**, Zhiqiang Lin, Shiqing Ma

***Preprint***

[**Code**](https://github.com/aaFrostnova/CiteTracer)
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/overview/illus_small.jpg' alt="membership-inference" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Membership Inference Attacks on Vision-Language-Action Models**](https://arxiv.org/abs/2605.07088)

Yuefeng Peng\*, **Mingzhe Li\***, Kejing Xia, Renhao Zhang, Amir Houmansadr

***Preprint,*** **\* indicates equal contribution**
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026</div><img src='images/overview/DisappearingInk.png' alt="disappearing-ink" width="65%"></div></div>
<div class='paper-box-text' markdown="1">

[**Disappearing Ink: Obfuscation Breaks N-gram Code Watermarks in Theory and Practice**](https://arxiv.org/abs/2507.05512)

Gehao Zhang, **Mingzhe Li**, Eugene Bagdasarian, Shiqing Ma, Juan Zhai

***Conference on Empirical Methods in Natural Language Processing (EMNLP 2026, Findings)***

[**Code**](https://github.com/zhang-ge-hao/CodeWM)
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/overview/PromptMiner.png' alt="promptminer" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**PROMPTMINER: Black-Box Prompt Stealing against Text-to-Image Generative Models via Reinforcement Learning and Fuzz Optimization**](https://www.arxiv.org/abs/2511.22119)

**Mingzhe Li**, Renhao Zhang, Zhiyang Wen, Siqi Pan, Bruno Castro da Silva, Juan Zhai, Shiqing Ma

***Conference on Computer Vision and Pattern Recognition (CVPR 2026, main)***

[**Code**](https://github.com/aaFrostnova/PromptMiner)
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/overview/EDITOR_small.jpg' alt="editor" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**EDITOR: Effective and Interpretable Prompt Inversion for Text-to-Image Diffusion Models**](https://arxiv.org/abs/2506.03067)

**Mingzhe Li**, Kejing Xia, Gehao Zhang, Zhenting Wang, Guanhong Tao, Siqi Pan, Juan Zhai, Shiqing Ma

***Preprint***

[**Code**](https://github.com/aaFrostnova/EDITOR)
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">USENIX Security 2025</div><img src='images/overview/Papillon.png' alt="papillon" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**PAPILLON: Efficient and Stealthy Fuzz Testing-Powered Jailbreaks for LLMs**](https://arxiv.org/abs/2409.14866)

Xueluan Gong\*, **Mingzhe Li\***, Yilin Zhang, Fengyuan Ran, Chen Chen, Yanjiao Chen, Qian Wang, Kwok-Yan Lam

***34th Usenix Security Symposium (USENIX Security 2025)***, **\* indicates equal contribution**

[**Code**](https://github.com/aaFrostnova/Papillon)
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TIFS 2025</div><img src='images/overview/Augument_small.jpg' alt="augmenting" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Augmenting Model Extraction Attacks against Disruption-Based Defenses**](https://ieeexplore.ieee.org/document/10793405)

Xueluan Gong, Shuaike Li, Yanjiao Chen, **Mingzhe Li**, Rubin Wei, Qian Wang and Kwok Yan Lam

***IEEE Transactions on Information Forensics & Security (TIFS 2025)***
</div></div>

# 🎖 Honors and Awards
- Outstanding Undergraduate Graduate, WHU    Apr. 2025
- National Second Prize in Contemporary Undergraduate Math Contest in Modeling, **Top 2% nationwide**    Nov. 2023
- Second Prize in the Chinese Collegiate Computing Competition    Jun. 2023
- Second Prize in the “Huazhong Cup” College Student Mathematics Modeling Challenge    May 2023
- Third Prize in the Hubei Province College Student Mathematics Competition    Mar. 2023
- “Merit Student” Honorary Title, Twice    Sept. 2023 & Sept. 2022
- “Active Participant in Social Activities” Honorary Title     Jun. 2022

# 📖 Educations
- *2025.09 - Present*, Ph.D Student, [University of Massachusetts, Amherst](https://www.umass.edu)
- *2021.09 - 2025.06*, Undergraduate, [School of Cyber Science and Engineering, Wuhan University](https://cse.whu.edu.cn)  
- *2018.09 - 2021.06*, Senior Middle School Student, [the No.1 Middle School Affiliated to Central China Normal University](https://www.hzsdyfz.com.cn)


# 💻 Internships
- *2025.02 - 2025.06*, Research & Development Intern, [ByteDance](https://www.bytedance.com/zh/), Shenzhen, China. Worked on AI security.

# 📚 Teaching
- *2026 Summer*, Teaching Assistant, COMPSCI 683: Artificial Intelligence, UMass Amherst
- *2026 Summer*, Teaching Assistant, COMPSCI 426: Scalable Web Systems, UMass Amherst
- *2025 Fall*, Teaching Assistant, COMPSCI 520: Theory and Practice of Software Engineering, UMass Amherst

# 🤝 Service
- Reviewer, International Conference on Learning Representations (ICLR 2027)
- Sub-reviewer, USENIX Security Symposium 2026 (Cycle 1)
