---
permalink: /
title: "Yuxin Yao"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<!-- This is the front page of a website that is powered by the [academicpages template](https://github.com/academicpages/academicpages.github.io) and hosted on GitHub pages. [GitHub pages](https://pages.github.com) is a free service in which websites are built and hosted from code and data stored in a GitHub repository, automatically updating when a new commit is made to the respository. This template was forked from the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/) created by Michael Rose, and then extended to support the kinds of content that academics have: publications, talks, teaching, a portfolio, blog posts, and a dynamically-generated CV. You can fork [this repository](https://github.com/academicpages/academicpages.github.io) right now, modify the configuration and markdown files, add your own PDFs and other content, and have your own site for free, with no ads! An older version of this template powers my own personal website at [stuartgeiger.com](http://stuartgeiger.com), which uses [this Github repository](https://github.com/staeiou/staeiou.github.io). -->

I’m Yuxin Yao, a PhD student in Information Engineering at the University of Cambridge. I’m supervised by Professor Joan Lasenby and also work with Elliott (Shangzhe) Wu. I previously earned an MEng in Mathematical Computation at University College London.

My research focuses on 3D generation, articulation modelling, and 3D reconstruction. I’m also exploring research opportunities in agentic robot policies and world models.

I welcome collaborations in these areas.

## Project Experience

<style>
.project-pub { display: flex; gap: 1rem; margin-bottom: 2rem; align-items: flex-start; }
.project-pub img, .project-pub video { width: 160px; min-width: 160px; height: 100px; object-fit: cover; border-radius: 4px; }
.project-pub .body { flex: 1; }
.project-pub .title { margin: 0 0 0.25rem 0; font-size: 1.1rem; }
.project-pub .title a { color: #0066cc; }
.project-pub .meta { margin: 0 0 0.35rem 0; color: #333; font-size: 0.95rem; }
.project-pub .links { margin: 0.25rem 0; font-size: 0.9rem; }
.project-pub .links a { color: #0066cc; margin-right: 0.5rem; }
.project-pub .tldr { margin: 0.5rem 0 0 0; font-size: 0.95rem; }
.work-row { display: grid; grid-template-columns: 9.5rem minmax(0, 1fr); gap: 1rem; padding: 1rem 0; }
.work-row + .work-row { border-top: 1px solid #ddd; }
.work-row .work-date { font-size: .85rem; color: #58616a; }
.work-row h3 { margin: 0; font-size: 1.05rem; }
.work-row .work-role { margin: .15rem 0 0; font-size: .93rem; }
.work-row .work-detail { margin: .55rem 0 0; font-size: .93rem; }
@media (max-width: 600px) {
  .work-row { grid-template-columns: 1fr; gap: .2rem; }
  .project-pub { flex-direction: column; gap: .55rem; }
}
</style>

<div class="project-pub">
  <img src="../files/particulatev2.gif" alt="Instruct-Particulate articulated objects" />
  <div class="body">
    <h3 class="title"><a href="https://instruct-particulate.github.io/">Instruct-Particulate: Scaling Feed-Forward 3D Object Articulation with Kinematic Control </a></h3>
    <p class="meta"> Ruining Li*, <strong>Yuxin Yao*</strong>, Matt Zhou, Chuanxia Zheng, Christian Rupprecht, Joan Lasenby, Shangzhe Wu, Andrea Vedaldi </p>
    <p class="meta">NeurIPS 2026</p>
    <p class="links"><a href="https://instruct-particulate.github.io/">Project Page</a> / <a href="https://arxiv.org/abs/2606.14699">Paper</a> / <a href="https://huggingface.co/spaces/rayli/instruct-particulate">Try the Demo</a> / <a href="https://instruct-particulate.github.io/gallery/">3D Gallery</a></p>
    <p class="tldr"><strong>TLDR:</strong> Given a static 3D mesh, Instruct-Particulate predicts its moving parts and how they rotate or slide. Users can guide the prediction with part descriptions, joint types, and optional 3D points. Paired with an image-to-3D generator, it produces articulated objects for Isaac Sim and MuJoCo.</p>
  </div>
</div>

<div class="project-pub">
  <img src="../files/litereality-agent.gif" alt="LiteReality-Agent indoor reconstruction" />
  <div class="body">
    <h3 class="title"><a href="https://litereality.github.io/agent/">LiteReality-Agent: An Agentic System for Interactable 3D Indoor Scene Reconstruction</a></h3>
    <p class="meta">Zhening Huang*, Yueyan Li*, Johnathan Chiu*, Xiaoyang Lyu, Matt Zhou, <strong>Yuxin Yao</strong>, Joan Lasenby, Shangzhe Wu</p>
    <p class="meta">arXiv, 2026</p>
    <p class="links"><a href="https://litereality.github.io/agent/">Project Page</a> / <a href="https://arxiv.org/abs/2610.01863">Paper</a> / <a href="https://litereality.github.io/agent/vr/office-elliott-qc.html">Interactive Viewer</a> / <a href="https://apps.apple.com/gb/app/litereality/id6774158260">Scanner App</a> / <a href="https://github.com/LiteReality/LiteReality-Agent">GitHub</a> / <a href="https://litereality.github.io/agent/litereality-agent-post/">Blog</a></p>
    <p class="tldr"><strong>TLDR:</strong> Starting with an iOS LiDAR scan, a coding agent writes an editable Python model of the room. It renders the scene and checks it against the scan as it refines the geometry, materials, and moving parts.</p>
  </div>
</div>

<div class="project-pub">
  <img src="../files/particulate.gif" alt="Particulate: Feed-Forward 3D Object Articulation" />
  <div class="body">
    <h3 class="title"><a href="https://arxiv.org/abs/2512.11798">Particulate: Feed-Forward 3D Object Articulation </a></h3>
    <p class="meta"> Ruining Li*, <strong>Yuxin Yao*</strong>, Chuanxia Zheng, Christian Rupprecht, Joan Lasenby, Shangzhe Wu, Andrea Vedaldi </p>
    <p class="meta"> CVPR 2026 In Proceeding</p>
    <p class="links"><a href="https://ruiningli.com/particulate">Project Page</a> / <a href="https://arxiv.org/abs/2512.11798">Paper</a> / <a href="https://github.com/RuiningLi/particulate">GitHub</a> / <a href="https://huggingface.co/spaces/rayli/particulate">HuggingFace</a></p>
    <p class="tldr"><strong>TLDR:</strong> Particulate is a feed-forward approach that, given a single static 3D mesh of an everyday object, directly infers all attributes of the underlying articulated structure, including its 3D parts, kinematic structure, and motion constraints.</p>
  </div>
</div>

<div class="project-pub">
  <img src="../files/smallgs.jpg" alt="Gaussian Splatting Camera Pose" />
  <div class="body">
    <h3 class="title"><a href="https://arxiv.org/pdf/2504.17810">Gaussian Splatting based Camera Pose Estimation </a></h3>
    <p class="meta"> <strong>Yuxin Yao</strong>, Yan Zhang, Zhening Huang, Joan Lasenby </p>
    <p class="meta"> CVPR workshop 2025</p>
    <p class="links"><a href="https://yuxinyao620.github.io/SmallGS/">Project Page</a> / <a href="https://arxiv.org/pdf/2504.17810">Paper</a> / <a href="https://github.com/YuxinYao620/SmallGS-release">GitHub</a></p>
    <p class="tldr"><strong>TLDR:</strong> SmallGS processes a dynamic video with small baseline to obtain the camera poses. It leverages Gaussian splatting to optimize camera poses while mitigating dynamic object interference via predicted semantic masks. It does not rely on 3D alignments or triangulation, alleviating the instability in camera pose estimation caused by limited parallax and weak geometric constraints.</p>
  </div>
</div>

<div class="project-pub">
  <img src="../files/autokeyframe.jpg" alt="AutoKeyframe: Autoregressive Keyframe Generation for Human Motion Synthesis and Editing" />
  <div class="body">
    <h3 class="title"><a href="https://dl.acm.org/doi/10.1145/3721238.3730664">AutoKeyframe: Autoregressive Keyframe Generation for Human Motion Synthesis and Editing </a></h3>
    <p class="meta"> Bowen Zheng, Ke Chen, <strong>Yuxin Yao</strong>, Zijiao Zeng, Xinwei Jiang, He Wang, Joan Lasenby, Xiaogang Jin </p>
    <p class="meta"> ACM SIGGRAPH 2025</p>
    <p class="links"> <a href="https://dl.acm.org/doi/10.1145/3721238.3730664">Paper</a> / <a href="https://dl.acm.org/doi/10.1145/3721238.3730664">GitHub</a></p>
    <p class="tldr"><strong>TLDR:</strong> AutoKeyFrame presents a novel framework designed to automate human motion generation while retaining precise artistic control. Unlike methods that generate full sequences at once, this approach generates keyframes (critical poses) sequentially based on a user-defined path (root trajectory) and action labels, which are then connected using motion in-betweening methods.</p>
  </div>
</div>

<div class="project-pub">
  <img src="../files/CGATr-protein.png" alt="CGATr protein structure prediction" />
  <div class="body">
    <h3 class="title"><a href="#">Simplifying and Generalising Equivariant Geometric Algebra Networks</a></h3>
    <p class="meta"> <strong>Yuxin Yao</strong>, Christian Hockey, Joan Lasenby</p>
    <p class="meta">9th Conference on Applied Geometric Algebras in Computer Science and Engineering (Amsterdam, NL). </p>
    <p class="links"><a href="#">Paper</a></p>
    <p class="tldr"><strong>TLDR:</strong> Developed CGATr, a simplified and generalised equivariant Geometric Algebra Transformer with a generalised signature. Applied it to protein structure prediction, N-body dynamics, and camera pose estimation, demonstrating strong potential for geometric deep learning.</p>
  </div>
</div>

<div class="project-pub">
  <img src="../files/unsup.png" alt="Unsupervised visual relocalization" />
  <div class="body">
    <h3 class="title"><a href="https://arxiv.org/abs/2011.00608">Unsupervised Visual Relocalization</a></h3>
    <p class="meta">Final year project · Supervised by Prof. Simon Julier at UCL</p>
    <p class="links"><a href="https://arxiv.org/abs/2011.00608">Paper</a> / <a href="https://github.com/YuxinYao620/unsup_vis_relocal">GitHub</a></p>
    <p class="tldr"><strong>TLDR:</strong> Implemented unsupervised metric relocalization using transform consistency loss. Used direct image alignment and Gauss-Newton optimization on feature maps, a U-Net for feature and saliency maps, and generated training data with CARLA.</p>
  </div>
</div>

<div class="project-pub">
  <img src="../files/ego.gif" alt="Human motion prediction on EgoBody" />
  <div class="body">
    <h3 class="title"><a href="https://github.com/YuxinYao620/Gamma_with_Egobody">Human Motion Prediction on Egocentric Dataset</a></h3>
    <p class="meta">Supervised by Prof. Siyu Tang at ETH Zurich Computer Vision and Learning Group</p>
    <p class="links"><a href="https://github.com/YuxinYao620/Gamma_with_Egobody">GitHub</a></p>
    <p class="tldr"><strong>TLDR:</strong> Trained a motion prior on the egocentric EgoBody dataset to predict 8–9 future frames from 1–2 initial frames. Used SMPL-X/SMPL and the GAMMA model (conditional VAE with DLow and GRU) on AMASS and EgoBody.</p>
  </div>
</div>

## Work Experience

<div class="work-row">
  <div class="work-date">Nov 2026 – Mar 2027<br />Sunnyvale, CA</div>
  <div><h3>Applied Intuition</h3><p class="work-role">Incoming Machine Learning Research Intern</p></div>
</div>
<div class="work-row">
  <div class="work-date">May – Dec 2025<br />London, UK</div>
  <div><h3>Epic Games</h3><p class="work-role">Machine Learning Engineer</p>
  <p class="work-detail">Built a YOLO-World pipeline for IP detection and evaluated it on 100,000+ images. Cut inference time from 13 hours to 30 minutes with distributed processing. Designed a Gemini 2.5 fine-tuning pipeline for procedural scene generation in Unreal Engine.</p></div>
</div>

[Download my CV (PDF)](../files/YuxinYao.pdf)

## Publications

- Li, R.\*, **Yao, Y.\***, Zhou, M., Zheng, C., Rupprecht, C., Lasenby, J., Wu, S., & Vedaldi, A. (2026). [Instruct-Particulate: Scaling Feed-Forward 3D Object Articulation with Kinematic Control](https://arxiv.org/abs/2606.14699). NeurIPS 2026.

- Huang, Z.\*, Li, Y.\*, Chiu, J.\*, Lyu, X., Zhou, M., **Yao, Y.**, Lasenby, J., & Wu, S. (2026). [LiteReality-Agent: An Agentic System for Interactable 3D Indoor Scene Reconstruction](https://arxiv.org/abs/2610.01863). arXiv:2610.01863.

- Li, R.*, **Yao, Y.\***, Zheng, C., Rupprecht, C., Lasenby, J., Wu, S., & Vedaldi, A. (2026). Particulate: Feed-forward 3d object articulation. CVPR 2026.

- **Yao, Y.**, Zhang, Y., Huang, Z., & Lasenby, J. Smallgs: Gaussian splatting-based camera pose estimation for small-baseline videos. In Proceedings of the Computer Vision and Pattern Recognition Conference (pp. 4521-4530).

- Hockey, C., **Yao, Y.**, Lasenby, J. Simplifying and Generalising Equivariant Geometric
Algebra Networks. The 9th conference on Applied Geometric Algebras in Computer Science
and Engineering (Abstract accepted )

- Chen, H., Li, Z., **Yao, Y**. (2022, November). Multi-agent reinforcement learning for fleet
management: a survey. In 2nd International Conference on Artificial Intelligence, Automation,
and High-Performance Computing (AIAHPC 2022) (Vol. 12348, pp. 611-624). SPIE.

- Yan, Y., Schaffter, T., Bergquist, T., ...**Yao, Y**..,... DREAM Challenge Consortium. (2021). A
Continuously Benchmarked and Crowdsourced Challenge for Rapid Development and Evaluation
of Models to Predict COVID-19 Diagnosis and Hospitalization. JAMA network open, 4(10),
e2124946-e2124946.
