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
# 😄 Short Bio
I am currently pursuing my Ph.D. in the School of Automotive
Studies at Tongji University. I am co-supervised by Prof. Zhu Xichan and Prof. BAI JIE. Before joining TongJi, I received my Bachelor’s Degree in School of Automotive Studies, Harbin Institute of Technology.

My research interests include 3D Object Detection, Occupancy Prediction, 4D Radar Perception, Multimodal Fusion, and Data Closed-Loop. My recent research focuses on End-to-End autonomous driving and Vision-Language-Action (VLA) models. I will be joining <a href="https://auto.huawei.com/en/"><img class="inline-logo" width="10" height="10" style="display:inline-block;width:auto;height:1.2em;max-width:4em;margin:0;padding:0;vertical-align:-0.2em;object-fit:contain;box-shadow:none;" src="{{ '/images/logos/huawei.svg' | relative_url }}" alt="Huawei logo"> HUAWEI IAS BU</a>.   <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fzhenglianqing%2Fzhenglianqing.github.io%2Fgoogle-scholar-stats%2Fgs_data_shieldsio.json&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>

# 📖 Educations
- *2019.09 - 2026.12*, Ph.D. (Integrated Master's and Ph.D. Program) in the School of Automotive
Studies, <span class="inline-logo-tongji" style="position:relative;display:inline-block;width:1.5em;height:1.2em;overflow:hidden;vertical-align:-0.2em;"><img width="10" height="10" style="position:absolute;display:block;width:2.56em;height:2.56em;max-width:none;margin:0;padding:0;left:-0.525em;top:-0.75em;clip-path:circle(33.5% at 50% 50%);box-shadow:none;" src="{{ '/images/logos/tongji-emblem.png' | relative_url }}" alt="Tongji University emblem"></span> Tongji University, Shanghai.
- *2015.09 - 2019.07*, B.E. in the School of Automotive
Studies, <img class="inline-logo" width="10" height="10" style="display:inline-block;width:auto;height:1.2em;max-width:4em;margin:0;padding:0;vertical-align:-0.2em;object-fit:contain;box-shadow:none;" src="{{ '/images/logos/hit-emblem.png' | relative_url }}" alt="Harbin Institute of Technology emblem"> Harbin Institute of Technology, Weihai.
 
# 💻 Internships
- 2024.04 - 2025.04,  Algorithm & Data intern, <a href='https://www.molardata.com/'><img class="inline-logo inline-logo--symbol" width="20" height="20" style="display:inline-block;width:1.2em;height:1.2em;max-width:4em;margin:0;padding:0;vertical-align:-0.2em;object-fit:cover;object-position:left;box-shadow:none;" src="{{ '/images/logos/molar.png' | relative_url }}" alt="MOLAR INTELLIGENCE logo"> MOLAR INTELLIGENCE</a>, Hangzhou.
- 2023.07 - 2023.12,  Multimodal fusion intern, <a href='https://www.nio.cn/'><img class="inline-logo" width="21" height="20" style="display:inline-block;width:auto;height:1.2em;max-width:4em;margin:0;padding:0;vertical-align:-0.2em;object-fit:contain;box-shadow:none;" src="{{ '/images/logos/nio-blue.svg' | relative_url }}" alt="NIO logo"> NIO</a>, Shanghai.
- 2020.09 - 2020.12,  Vision algorithm intern, <a href='https://www.hongjingdrive.com/'><img class="inline-logo" width="71" height="20" style="display:inline-block;width:auto;height:1.2em;max-width:4em;margin:0;padding:0;vertical-align:-0.2em;object-fit:contain;box-shadow:none;" src="{{ '/images/logos/hyperview.svg' | relative_url }}" alt="HYPERVIEW logo"> HYPERVIEW</a>, Shanghai.

<!-- # 🔥 News
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

# 📝 Publications

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">arXiv 2026</div>
      <img src='images/RCVLA.webp' alt="RCVLA framework overview" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"RCVLA: 4D Radar-Grounded Semantic Reasoning and Trajectory Arbitration for Autonomous Driving," *arXiv*, 2026. [[Paper]](https://arxiv.org/abs/2609.32681) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:qUcmZB5y_30C.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

**<u>Lianqing Zheng</u>**, Xiaokai Bai\*, Yixuan Luo, Runwei Guan, Minghao Liu et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">TPAMI 2026</div>
      <img src='images/OmniHD-hd.webp' alt="OmniHD-Scenes occupancy annotation pipeline" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"OmniHD-Scenes: A Next-Generation Multimodal Dataset for Autonomous Driving," *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 2026.  [[Paper]](https://arxiv.org/abs/2412.10734) [[Project]](https://www.2077ai.com/datasets/omnihdscenes) [![](https://img.shields.io/github/stars/TJRadarLab/OmniHD-Scenes?style=social&label=Code+Stars)](https://github.com/TJRadarLab/OmniHD-Scenes) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:_FxGoFyzp5QC.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

**<u>Lianqing Zheng</u>**, Long Yang\*, Qunshu Lin\*, Wenjin Ai, Minghao Liu et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">TCSVT 2026</div>
      <img src='images/Doracamom-hd.webp' alt="Doracamom framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"Doracamom: Joint 3D Detection and Occupancy Prediction with Multi-view 4D Radars and Cameras for Omnidirectional Perception," *IEEE Transactions on Circuits and Systems for Video Technology*, 2026.  [[Paper]](https://ieeexplore.ieee.org/abstract/document/11361108)[![](https://img.shields.io/github/stars/TJRadarLab/Doracamom?style=social&label=Code+Stars)](https://github.com/TJRadarLab/Doracamom) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:LkGwnXOMwfcC.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

**<u>Lianqing Zheng</u>**, Jianan Liu\*, Runwei Guan, Long Yang, Shouyi Lu et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">TIM 2023</div>
      <img src='images/RCFusion.webp' alt="RCFusion framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"RCFusion: Fusing 4-D Radar and Camera With Bird’s-Eye View Features for 3-D Object Detection," *IEEE Transactions on Instrumentation and Measurement*, 2023. (⭐ESI Highly Cited Paper)  [[Paper]](https://ieeexplore.ieee.org/abstract/document/10138035) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:IjCSPb-OGe4C.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

**<u>Lianqing Zheng</u>**, Sen Li, Bin Tan, Long Yang, Sihan Chen et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">ITSC 2022</div>
      <img src='images/TJ4DRadSet.webp' alt="TJ4DRadSet overview" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"TJ4DRadSet: A 4D Radar Dataset for Autonomous Driving," IEEE ITSC 2022. [[Paper]](https://ieeexplore.ieee.org/abstract/document/9922539) [![](https://img.shields.io/github/stars/TJRadarLab/TJ4DRadSet?style=social&label=Code+Stars)](https://github.com/TJRadarLab/TJ4DRadSet) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:d1gkVwhDpl0C.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

**<u>Lianqing Zheng</u>**, Zhixiong Ma, Xichan Zhu, Bin Tan, Sen Li et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">T-ITS 2026</div>
      <img src='images/MetaOcc.webp' alt="MetaOcc framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"MetaOcc: Spatio-temporal fusion of surround-view 4D radar and camera for 3D occupancy prediction with dual training strategies," IEEE Transactions on Intelligent Transportation Systems, 2026. [[Paper]](https://arxiv.org/abs/2501.15384)[![](https://img.shields.io/github/stars/LucasYang567/MetaOcc?style=social&label=Code+Stars)](https://github.com/LucasYang567/MetaOcc) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:roLk4NBRz8UC.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

Long Yang, **<u>Lianqing Zheng*</u>**, Wenjin Ai, Minghao Liu, Sen Li et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">TMM 2025</div>
      <img src='images/SIFormer-hd.webp' alt="SIFormer framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
“SIFormer: Scene-Instance Aware Transformer for 3D Object Detection with 4D Radar and Camera”, *IEEE Transactions on Multimedia*, 2025.[[Paper]](https://ieeexplore.ieee.org/document/11482882) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:M3ejUd6NZC8C.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

Xiaokai Bai, **<u>Lianqing Zheng</u>**, Si-Yuan Cao, Xiaohan Zhang, Zhe Wu et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">RAL 2026</div>
      <img src='images/MS-Occ.webp' alt="MS-Occ framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"MS-Occ: Multi-Stage LiDAR-Camera Fusion for 3D Semantic Occupancy Prediction," *IEEE Robotics and Automation Letters*, 2026. [[Paper]](https://ieeexplore.ieee.org/document/11247862) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:hqOjcs7Dif8C.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

Zhiqiang Wei, **<u>Lianqing Zheng</u>**, Jianan Liu, Tao Huang, Qing-Long Han et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">TIV 2024</div>
      <img src='images/UMT-Net.webp' alt="UMT-Net framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"UMT-Net: A Uniform Multi-Task Network With Adaptive Task Weighting," *IEEE Transactions on Intelligent Vehicles*, 2024. [[Paper]](https://ieeexplore.ieee.org/abstract/document/10264163) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:YsMSGLbcyi4C.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

Sihan Chen, **<u>Lianqing Zheng</u>**, Libo Huang, Jie Bai, Xichan Zhu, Zhixiong Ma.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">arXiv 2026</div>
      <img src='images/4DR360.webp' alt="4DR360 framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"4DR360°: State Reasoning for Joint 3D Detection and Occupancy Prediction in 4D Radar-Camera Full-Scene Perception," *arXiv*, 2026. [[Paper]](https://arxiv.org/abs/2607.09629) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:4DMP91E08xMC.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

Xiaokai Bai, **<u>Lianqing Zheng</u>**, Runwei Guan, Songkai Wang, Siyuan Cao, Hui-liang Shen.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">RAL 2025</div>
      <img src='images/SGDet3D-hd.webp' alt="SGDet3D framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"SGDet3D: Semantics and Geometry Fusion for 3D Object Detection Using 4D Radar and Camera," *IEEE Robotics and Automation Letters*, 2025. [[Paper]](https://ieeexplore.ieee.org/abstract/document/10783046) [![](https://img.shields.io/github/stars/shawnnnkb/SGDet3D?style=social&label=Code+Stars)](https://github.com/shawnnnkb/SGDet3D) <a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:ufrVoPGSRksC.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

Xiaokai Bai, Zhu Yu, **<u>Lianqing Zheng</u>**, Xiaohan Zhang, Zili Zhou et al.
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">CVPR 2026</div>
      <img src='images/RaGS-hd.webp' alt="RaGS framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">
"RaGS: Unleashing 3D Gaussian Splatting from 4D Radar and Monocular Cues for 3D Object Detection," Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2026.[[Paper]](https://arxiv.org/abs/2507.19856)<a href='https://scholar.google.cz/citations?user=gZfyMFwAAAAJ'><img src="https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/zhenglianqing/zhenglianqing.github.io/google-scholar-stats/gs_data.json&query=$.publications.gZfyMFwAAAAJ:8k81kl-MbHgC.num_citations&logo=Google%20Scholar&label=citations&color=9cf&labelColor=f6f6f6&style=flat"></a>

Xiaokai Bai, Chenxu Zhou, **<u>Lianqing Zheng</u>**, Si-Yuan Cao, Jianan Liu et al.
  </div>
</div>

  

# 🌟 Honors and Awards
- 2023-2024 Weichai Doctoral Scholarship (top 5%, ￥20,000) 
- 2021-2022 Outstanding Doctoral Freshman Scholarship (top 20%, ￥5,000) 
- 2020-2021 Hydra-vision Scholarship (top 10%, ￥10,000) 
- 2020 Second Prize in the 17th "Huawei Cup" Chinese Postgraduate Mathematical Contest in Modeling 
- 2019 Outstanding Graduate of Shandong Province (top 5%)
- 2017-2018 China National Scholarship (top 1%, ￥8,000) 
- 2016-2017 First-Class Academic Scholarship (top 5%, ￥1,500) 


# ✅ Services
*Reviewer of ICLR, AAAI, ICRA, IROS, ITSC*

*Reviewer of T-PAMI, T-IP, T-NNLS, T-AES, T-ITS, T-IV, T-ETCI, RA-L, PR, KBS*

<script type="text/javascript" id="clustrmaps" src="//clustrmaps.com/map_v2.js?d=-EBfrhoJmR4Y5DO37dfJ6ai50WCrptK2rhIvRrs2FSY&cl=ffffff&w=a"></script>
