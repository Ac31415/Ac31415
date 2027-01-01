<h1 align="center">Hi 👋, I'm Wen-Chung (Andy) Cheng, Ph.D.</h1>
<h3 align="center">Robotics &amp; Autonomous Systems Researcher — Computer Science, Multi-Robot Systems &amp; Embodied AI</h3>

<p align="center">
  <a href="https://spaceappmissionstimeline.cloud" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Portfolio-spaceappmissionstimeline.cloud-f4623a?style=flat&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://ac31415.github.io" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/IDE%20Portfolio-ac31415.github.io-282A36?style=flat&logo=githubpages&logoColor=white" alt="IDE Portfolio" />
  </a>
  <a href="https://scholar.google.com/citations?user=TOBczPQAAAAJ&hl=en&oi=ao" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Google%20Scholar-Publications-4285F4?style=flat&logo=googlescholar&logoColor=white" alt="Google Scholar" />
  </a>
  <a href="https://www.linkedin.com/in/wen-chung-cheng-10960278" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/LinkedIn-Wen--Chung%20Cheng-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:andy.jehng@gmail.com">
    <img src="https://img.shields.io/badge/Email-andy.jehng%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white" alt="Personal Email" />
  </a>
  <a href="mailto:wcheng3@fau.edu">
    <img src="https://img.shields.io/badge/Academic-wcheng3%40fau.edu-003366?style=flat&logo=maildotru&logoColor=white" alt="FAU Email" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=ac31415&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
</p>

<p align="center">
  <a href="https://github.com/ryo-ma/github-profile-trophy">
    <img src="https://trophygithubreadmelang.cybee.dpdns.org/?username=ac31415&theme=onedark" alt="GitHub Trophies" />
  </a>
</p>

---

### About Me

- 🎓 **Ph.D. in Computer Science**, Florida Atlantic University (`2022 – 2026`, Boca Raton / Delray Beach, FL) — Dissertation: [*Robust, Scalable, and Multimodal Learning Frameworks for Autonomous Robot Navigation and Interaction*](https://ac31415.github.io/papers/dissertation.pdf) (Advisors: Dr. Xiangnan Zhong, Dr. Zhen Ni)
- 🔭 **Currently working on:**
  - [**FAU TAC Active Airbrake 3D 6-DOF GNC & ESP32 HIL Flight Software**](https://github.com/Ac31415/fau-tac-active-airbrake-design-comparisons) — sub-meter rocket apogee control, comparative airbrake architectures, and standalone C++ flight software
  - [**ReMEmbR / EchoNav Multimodal & Multi-Robot Memory**](https://github.com/Ac31415/remembr) — offline edge audio-visual RAG, heterogeneous aerial-ground coordination, and Apple Silicon (MLX) acceleration
- 🧠 **Research focus:** Multi-robot coordination, offline edge multimodal RAG, Vision-Language-Action (VLA) models (`smolVLA`, `π₀`, `π₀.₅`), sim-to-real reinforcement learning, contraction metric learning, and agentic AI evaluation
- 👯 **Open to collaborating on:** Embodied AI, edge VLM/VLA deployment, safe autonomous robotics control, and multi-robot systems
- 💬 **Ask me about:** ROS / ROS 2, Webots, Gazebo, Isaac Sim, MuJoCo, Reinforcement Learning, Offline Edge SLMs/VLMs, MATLAB/Simulink GNC, and Agentic AI Evaluation
- ⚡ **Fun fact:** I play drums 🥁 and piano 🎹

---

### 🚀 Currently Working On

#### 1. [FAU TAC Active Airbrake 3D 6-DOF Simulation, Sub-Meter GNC & ESP32 HIL](https://github.com/Ac31415/fau-tac-active-airbrake-design-comparisons)
> `MATLAB` · `Simulink` · `C++` · `ESP32` · `6-DOF RK4` · `Kalman Filter` · `Hardware-in-the-Loop (HIL)`
- Full **3D 6-DOF sounding rocket simulation** integrated via 4th-order Runge-Kutta (RK4) at 500 Hz with unit quaternions, US Standard Atmosphere 1976, wind shear/gusts, and Mach compressibility drag rise.
- Evaluates **downward-opening hinged flaps** (Savöx SC-1258TG servo) vs. **radially sliding flaps** (Actuonix L16-R linear actuator) under aerodynamic hinge-load and guide-rail friction dynamics, achieving **sub-meter apogee precision (`< 0.25 m` error)**.
- Implements a **16-step RK4 velocity-domain apogee predictor**, exact drag-inversion solver, on-pad Bayesian MAP barometer tare, **3-state bias-estimating Kalman filter**, and **standalone ESP32 C++ flight software (FSW)** with 14-bit PWM actuation, parity tests, and live HIL IMU telemetry.

#### 2. [ReMEmbR: Multimodal & Multi-Robot Long-Horizon Spatio-Temporal Memory (EchoNav)](https://github.com/Ac31415/remembr)
> `Python` · `ROS 2` · `Webots` · `Apple Silicon (MLX / MPS)` · `MilvusDB / ChromaDB` · `Phi-3-Vision` · `Gemma 3n` · `ACT`
- Extends NVIDIA ReMEmbR into a **fully offline, privacy-first audio-visual and heterogeneous multi-robot memory platform** for Webots simulations and ROS 2 robots.
- Synchronizes visual captions and `YOLO` / `YOLO-OBB` detections with environmental audio captioning/tagging (`ACT`, `PANN-CNN14`), 3D poses, headings, and Unix timestamps across both single-robot (**Pioneer 3-AT**) and aerial-ground teams (**DJI Mavic 2 Pro + Boston Dynamics Spot / Clearpath Moose**).
- Features native **Apple Silicon (`mlx-vlm` / `mlx-lm`)** inference, an interactive QA dataset generation GUI, and automated spatial/temporal/descriptive LLM-judge benchmarking—powering [**EchoNav (IEEE ICTAI 2026)**](https://ac31415.github.io/papers/echonav.pdf) (`> 60%` localization accuracy under heavy acoustic interference) and edge Pareto profiling across **Apple M3 Max, NVIDIA Jetson Orin, and Raspberry Pi 5** (`1.3 GB` footprint, up to 10K memories).

---

### 📚 Selected Research, Projects & Publications

| Period | Project / Publication | Highlights | Links |
| :--- | :--- | :--- | :--- |
| **05/2025 – Present** | **EchoNav & Heterogeneous Multi-Robot Multimodal Memory** *(FAU EECS)* | Offline edge audio-visual RAG (**IEEE ICTAI 2026**, `>60%` localization accuracy), aerial-ground shared memory with semantic deduplication and active verification, and M3 Max / Jetson Orin / RPi 5 edge Pareto benchmarking (`1.3 GB` footprint, up to 10K memories). | [EchoNav PDF](https://ac31415.github.io/papers/echonav.pdf) · [Dissertation](https://ac31415.github.io/papers/dissertation.pdf) · [Repo](https://github.com/Ac31415/remembr) |
| **2026** | **Active Airbrake 3D 6-DOF GNC & ESP32 HIL** *(FAU TAC)* | `< 0.25 m` apogee precision across hinged & sliding airbrakes, 3-state Kalman filter, 16-step RK4 apogee predictor, and standalone ESP32 C++ FSW with live HIL testing. | [Repo](https://github.com/Ac31415/fau-tac-active-airbrake-design-comparisons) |
| **03/2026 – 05/2026** | **AI for Industry Challenge — Dexterous Cable Handling** *(FAU × Intrinsic)* | Multi-machine data collection (`intrinsic-dev/aic`), ROS sim-to-real domain randomization, and finetuned **smolVLA, π₀, π₀.₅** models across Gazebo, Isaac Sim, and MuJoCo. | [Repo](https://github.com/Ac31415/aic) |
| **2025** | **Multi-Robot Leader-Follower Synchronization via Contraction Metric Learning** | Applied CML & `neural_clbf` with CasADi nonlinear MPC across 1,000 randomized 30 s trajectories (guaranteed convergence `M < 0.2`). Published in *SPIE Unmanned Systems Technology XXVII* (vol. 13477, 2025). | [Google Scholar](https://scholar.google.com/citations?user=TOBczPQAAAAJ&hl=en&oi=ao) |
| **01/2024 – 11/2024** | **Automated Learning & Evaluation Framework for Autonomous Navigation** | Automated Gazebo PPO pipeline (`5,000 episodes × 100 runs` with 95% CI) deployed to physical TurtleBot3: **95.2%** (empty), **72.4%** (walled), **88.1%** (unseen maze). Published in *Applied Sciences (MDPI)* (vol. 14, no. 23, 2024). | [Paper](https://www.mdpi.com/2076-3417/14/23/11020) · [Repo](https://github.com/Ac31415/RL-Auto-Eval-Framework) |
| **01/2023 – 06/2023** | **Dynamic Epsilon Deep Q-Learning & Path Planner Assisted Navigation** | Integrated DWA + GMapping SLAM + adaptive epsilon on physical TurtleBot3, boosting real-world navigation success **14×** across 77 hardware trials while eliminating circling violations. Published in *SPIE Proceedings / NSF PAR* (2023). | [Paper](https://par.nsf.gov/biblio/10490404) |
| **01/2022 – 08/2022** | **Automated Statistical Evaluation Framework of RRT Frontier Detector** | Fully automated ROS/Gazebo RRT + A* evaluation across 100 multi-map trials without human intervention. Awarded **Best Oral Presentation at IEEE ICCR 2022**. | [Paper](https://ieeexplore.ieee.org/abstract/document/10053918) |

---

### 🛠️ Technical Stack

- **Robotics & Middleware:** ROS 2 (Humble), ROS (Noetic), Webots, Gazebo, NVIDIA Isaac Sim, MuJoCo, Navigation Stack (`Nav2`/`move_base`), CasADi
- **Autonomous Systems & Control:** Multi-Robot Coordination, Contraction Metric Learning (CCM/CML), Nonlinear MPC, RL (PPO, DQN), VLA Models (`π₀`, `π₀.₅`, `smolVLA`), DWA, RRT / RRT*, A*, SLAM (GMapping, Cartographer), Sim-to-Real Transfer, 6-DOF Rocket GNC & Kalman Filtering
- **Embodied AI & Edge Systems:** Offline Multimodal RAG, Quantized SLMs/VLMs/ALMs (Phi-3-Vision, Gemma 3n, SmolVLM, ACT, PANN-CNN14), ChromaDB, MilvusDB, Agentic Evaluation, NVIDIA Jetson Orin, Apple Silicon (MLX), ESP32, Raspberry Pi, Arduino
- **Sensors, Languages & Frameworks:** Python, C++ / C, MATLAB / Simulink, PyTorch, OpenCV, NumPy / SciPy, TurtleBot3/4, 2D/3D LiDAR (LDS-01, SICK LMS 291), RGB-D Cameras, IMU, Wheel Odometry

---

### 💼 Experience, 🎓 Education & 📜 Certifications

**Work Experience**
- **Research & Teaching Assistant** — *FAU EECS Department* (`12/2019 – Present`, Boca Raton, FL): Doctoral research in autonomous mobile robotics spanning RL/sim-to-real navigation, contraction-based multi-robot synchronization, and offline edge multimodal RAG; authored peer-reviewed publications across IEEE, SPIE, and MDPI; mentored students and proctored/graded EECS courses.
- **Computer Science Expert + AI Behavior Specialist** — *Handshake AI (Freelancer)* (`09/2025 – Present`, Remote): Improved model reasoning across CS subfields and ran automated task evaluation to detect rogue behavior and enforce safety compliance for scalable data pipelines.
- **LLM Coding Specialist** — *Alignerr (Freelancer)* (`09/2024 – Present`, Remote): Engineered agentic AI tooling for automated task generation (refactoring, debugging, feature additions) across production GitHub repositories and built structured agentic evaluation pipelines.
- **Assistant Software Engineer** — *Golden Hour Medical Inc. (Contractor)* (`12/2023 – 01/2024`, Boca Raton, FL): Co-developed AutoTQ medical device software, low-level C++ Arduino firmware for real-time reliability, and a prototyped Python / Raspberry Pi smart charging station.

**Education**
- **Ph.D. in Computer Science**, Florida Atlantic University (`01/2022 – 12/2026`, Boca Raton, FL) — Advisors: Dr. Xiangnan Zhong, Dr. Zhen Ni
- **B.S. in Computer Science**, Florida Atlantic University (`06/2020 – 05/2021`, Boca Raton, FL)
- **Dual B.S. in Physics and Mathematics**, Florida Atlantic University (`06/2012 – 05/2017`, Boca Raton, FL)

**Certifications**
- National Association of Rocketry (NAR): [High Power Rocketry Certification — Level 1](https://ac31415.github.io/certificates/nar_card.jpg) (`Dec. 2026`, NAR #128374 · Valid thru `11/2027`)
- CodePath Certificate: [Intro to Android Development](https://www.linkedin.com/in/wen-chung-cheng-10960278/details/certifications/1760774269463/single-media-viewer/?type=DOCUMENT&profileId=ACoAABB2lhkB3nSqKyYRBhXqira-vZnhE15h00k) (`Sep. 2025`)
- CodePath Certificate: [Intro to iOS Development](https://www.linkedin.com/in/wen-chung-cheng-10960278/details/certifications/1760774089613/single-media-viewer/?type=DOCUMENT&profileId=ACoAABB2lhkB3nSqKyYRBhXqira-vZnhE15h00k) (`May 2025`)
- CodePath Certificate: [Intro to Web Development](https://www.linkedin.com/in/wen-chung-cheng-10960278/details/certifications/1760773703297/single-media-viewer/?type=DOCUMENT&profileId=ACoAABB2lhkB3nSqKyYRBhXqira-vZnhE15h00k) (`May 2025`)
- FAU Certificate: [Data Science — Computer Science Analytic Track](https://www.fau.edu/engineering/eecs/undergraduate/certificates/data-science/) (`Dec. 2021`)

---

### 📊 GitHub Stats

<p align="center">
  <a href="https://github.com/stats-organization/github-stats-extended">
    <img src="https://github-stats-extended.vercel.app/api/?username=ac31415&show_icons=true&theme=calm&rank_icon=github&include_all_commits=true&custom_title=Ac31415's+Stats&disable_animations=true&number_format=long&show=prs_merged_percentage,prs_reviewed" alt="Ac31415's GitHub stats" />
  </a>
  <a href="https://github.com/stats-organization/github-stats-extended">
    <img src="https://github-stats-extended.vercel.app/api/top-langs?username=ac31415" alt="Ac31415's Top Languages" />
  </a>
</p>
