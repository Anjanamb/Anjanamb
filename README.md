<h1 align="center">Hi, I'm Anjana 👋</h1>

<p align="center">
  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1000&color=7DD3FC&center=true&vCenter=true&width=720&lines=AI%2FML+Researcher+%C2%B7+MSc+AI+%26+Data+Science%2C+HHU+D%C3%BCsseldorf;Reducing+hallucinations+in+task-oriented+dialogue;Industrial+IoT+%C2%B7+Time-series+ML+%C2%B7+Embedded+systems;Network+Engineer+%E2%86%92+IoT+Automation+%E2%86%92+AI%2FML+Researcher" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://anjanamb.github.io/"><img src="https://img.shields.io/badge/Portfolio-anjanamb.github.io-7DD3FC?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/anjana-b-"><img src="https://img.shields.io/badge/LinkedIn-anjana--b--%20-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:anjana4mb@gmail.com"><img src="https://img.shields.io/badge/Email-anjana4mb%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Munich-Germany-555?style=flat-square&logo=googlemaps&logoColor=white" alt="Location">
  <img src="https://komarev.com/ghpvc/?username=Anjanamb&label=Profile+views&color=7dd3fc&style=flat-square" alt="Profile views">
</p>

---

I build intelligent systems that bridge hardware and software. Currently focused on **reducing hallucinations in task-oriented dialogue** via preference-based optimisation, **industrial IoT automation**, and applied ML for **time-series** problems.

### 🎯 Availability

**Currently available for new roles**: Master's thesis, internships, or workstudent positions in ML/DL. Based in Germany, open to relocation.

### ✅ Recently wrapped

- 🕸️ **hn-knowledge-graph**: Public-facing knowledge graph of the HN AI/ML landscape. Typed NER via local llama3.1:8b (Ollama + LangChain) over ~240 stories, alias normalisation, NetworkX co-mention graph (172 entity nodes / 244 edges after pruning), Louvain communities (top-8 coloured), cytoscape.js viewer at [anjanamb.github.io/hn-knowledge-graph](https://anjanamb.github.io/hn-knowledge-graph/). Click any entity to jump to its source HN threads.
- 🤖 **hn-ml-trends**: LangGraph agent for Hacker News AI/ML trend tracking. Silver labels via qwen2.5:14b (Ollama) + Claude spot-check for the ceiling estimate; TF-IDF baseline 43.3% vs llama3.1:8b classifier 62.7% test accuracy; sentence-transformer clustering; conditional drill-down node fires on real category spikes (research +13.3 pp this window). All eight notebooks executed with baked-in outputs.
- ⚡ **electricity-demand-kalman**: Classical state-space walkthrough on PJME hourly load. Hand-written Kalman filter + Ornstein-Uhlenbeck residual fit + LightGBM overlay, stacked over a per-month additive decomposition. Full-stack MAPE 0.59% vs persistence 3.27% on the held-out 2016-Q4 test window.
- 🧠 **Lab Rotation 2 @ HHU (submitted August 2026)**: DPO for hallucination reduction on task-oriented dialogue NLG. LR1-labelled preferences beat gold/random baselines by 13-24x on faithfulness at matched hyperparameters. E2E transfer arm cuts DK-NLI unfaithfulness by 45% relative on top of a reproduced DataTuner SFT.
- 🔧 **sensor-anomaly-detection**: Onset-of-degradation detection on NASA C-MAPSS FD004. Isolation Forest + DBSCAN over 20 hypothesis-driven features across seven executed notebooks; 99.5% cycle-level agreement between the two detectors.
- 🏭 **RIF Institut, Dortmund** (Jul 2025 - Jun 2026): Containerised brewery process control. PLC over MQTT, time-series replay via FastAPI + InfluxDB, Streamlit ops dashboards.
- 🎓 **Student Teaching Assistant, HHU Düsseldorf** (Oct 2025 - Apr 2026): Evaluated and graded deep-learning course assignments; supported exam preparation, proctoring, and student guidance.

### ⭐ Featured work

| | |
|---|---|
| 🕸️ **[hn-knowledge-graph](https://github.com/Anjanamb/hn-knowledge-graph)** | Interactive knowledge graph of the Hacker News AI/ML landscape, live at [anjanamb.github.io/hn-knowledge-graph](https://anjanamb.github.io/hn-knowledge-graph/). Typed NER (org / model / tool / concept) via local llama3.1:8b (Ollama + LangChain) over ~240 stories, alias normalisation, NetworkX co-mention graph, Louvain community detection with a top-8 palette, cytoscape.js viewer with search + click-to-see-stories sidebar. Five executed notebooks. |
| 🤖 **[hn-ml-trends](https://github.com/Anjanamb/hn-ml-trends)** | LangGraph agent that ingests Hacker News AI/ML stories, classifies them into 7 subtopics, embeds and clusters, and produces a trend report with a conditional drill-down node. Silver labels via qwen2.5:14b (Ollama) with Claude spot-check; TF-IDF baseline 43.3% vs local llama3.1:8b classifier 62.7% test accuracy. LangChain + LangGraph + sentence-transformers, entirely offline on Ollama. |
| ⚡ **[electricity-demand-kalman](https://github.com/Anjanamb/electricity-demand-kalman)** | Classical state-space forecast on PJME hourly load: hand-written Kalman filter + Ornstein-Uhlenbeck residual + LightGBM overlay, stacked over a per-month additive decomposition. Full-stack MAPE 0.59% vs persistence 3.27% on the held-out 2016-Q4 test window (about 5x better). Seven executed Jupyter notebooks. |
| 🧠 **hallucination-preference-lr2** *(private)* | Lab Rotation 2, HHU Düsseldorf. DPO on task-oriented dialogue NLG. LR1-labelled preferences beat gold/random baselines by 13-24x on faithfulness. E2E transfer arm reproduces DataTuner SFT then applies DPO on top: DK-NLI unfaithfulness 3.38% vs 6.12% (-45% rel). Submitted Aug 2026. |
| 🔧 **[sensor-anomaly-detection](https://github.com/Anjanamb/sensor-anomaly-detection)** | Onset-of-degradation detection on NASA C-MAPSS FD004, done as a learning-first walkthrough. Seven executed Jupyter notebooks; Isolation Forest (flags all 249 engines, median 75-cycle lead time after the feature warm-up) + DBSCAN (strict late confirmer, 99.5% agreement with IF on flagged cycles) over 20 hypothesis-driven features. |
| 🔬 **[Digital-IC-NN-Duplication](https://github.com/Anjanamb/Digital-IC-Functionality-Duplication-Using-NN)** | NN-based digital twin for sequential circuits. Published at IEEE 2023. |
| 🖼️ **[image-downsampling-processor](https://github.com/Anjanamb/custom-image-downsampling-processor)** | Verilog low-pass + downsample-by-2 processor, validated against Python reference via SSD. |

### 🛠️ Tech I reach for

**ML / Deep Learning**

![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/-HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![spaCy](https://img.shields.io/badge/-spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white)
![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Verilog](https://img.shields.io/badge/-Verilog-1F2937?style=flat-square)
![MATLAB](https://img.shields.io/badge/-MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white)

**Data & Infrastructure**

![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![InfluxDB](https://img.shields.io/badge/-InfluxDB-22ADF6?style=flat-square&logo=influxdb&logoColor=white)
![DuckDB](https://img.shields.io/badge/-DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**IoT · Embedded · Networking**

![Node-RED](https://img.shields.io/badge/-Node--RED-8F0000?style=flat-square&logo=nodered&logoColor=white)
![MQTT](https://img.shields.io/badge/-MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/-Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Cisco](https://img.shields.io/badge/-Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white)

**Cloud · Tools**

![Azure](https://img.shields.io/badge/-Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

### 📊 GitHub stats

<p align="center">
  <img src="https://anjanamb-streak.vercel.app?user=Anjanamb&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://anjanamb-activity.vercel.app/graph?username=Anjanamb&theme=tokyo-night&bg_color=1a1b27&color=7dd3fc&line=7dd3fc&point=ffffff&area=true&hide_border=true&custom_title=Contribution%20activity" alt="Activity graph" />
</p>

<p align="center">
  <sub>💡 Curious devs: poke around <a href="https://anjanamb.github.io/">the portfolio</a>, toggle <code>▮ terminal</code> mode and try <code>help</code>. There are easter eggs.</sub>
</p>
