<p align="center">
  <img src="assets/header.svg" alt="Terminal: Deepanshu Satpute. Agentic AI, retrieval systems, video understanding, developer tooling." width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/deepanshu-satpute-20a957376"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0d1117?style=flat-square&logo=linkedin&logoColor=5eead4"></a>
  <a href="https://leetcode.com/u/deepanshu_3286/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-300%2B%20solved-0d1117?style=flat-square&logo=leetcode&logoColor=5eead4"></a>
  <img alt="Location" src="https://img.shields.io/badge/Hannover-Germany-0d1117?style=flat-square&logo=googlemaps&logoColor=5eead4">
</p>

---

### about

```yaml
education:
  - IIT Mandi                       # B.Tech, Materials Science & Engineering
  - IIT Madras                      # B.S., Data Science
  - Leibniz Universität Hannover    # exchange, Oct 2026 - Mar 2027
work:
  - Student Research Assistant (HiWi), Leibniz Universität Hannover, VSS
    # LLM-assisted software engineering, code integration, CI/CD
builds: [agentic systems, retrieval pipelines, video models]
```

### projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/deepanshu8260/SciAgent">SciAgent</a></b><br>
      <sub>Research assistant over arXiv papers. The model picks its own tools in a hand-written loop, retrieves with BM25 + dense search and a cross-encoder rerank, checks claims with NLI, and declines to answer when the evidence is weak.</sub><br><br>
      <code>Python</code> <code>FAISS</code> <code>BGE</code> <code>SQLite</code>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/OrangeRocketeer/CS671-G14">HieraOSG</a></b><br>
      <sub>Extends a 350M-parameter HieraMamba backbone with object-aware cross-attention and shot-level contrastive learning for egocentric video temporal grounding on Ego4D-NLQ.</sub><br><br>
      <code>PyTorch</code> <code>Mamba</code> <code>Computer Vision</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/suhanee-gupta/narc_DL">News recommender</a></b><br>
      <sub>Personalised feed over 4,860+ articles in 24 categories: DistilBERT retrieval, BGE reranker and LinUCB contextual bandits, with a React frontend and a FastAPI backend.</sub><br><br>
      <code>PyTorch</code> <code>FastAPI</code> <code>React</code>
    </td>
    <td width="50%" valign="top">
      <b>Hela PayStream</b><br>
      <sub>Salary streaming dApp. Three Solidity contracts pay wages per second, with employer, HR and employee roles and MetaMask sign-in, deployed on the HeLa testnet.</sub><br><br>
      <code>Solidity</code> <code>Ethers.js</code> <code>React</code>
    </td>
  </tr>
</table>

<br>

<table align="center">
  <tr>
    <td align="center"><b>+15.5%</b><br><sub>R@1, HieraOSG<br>(Ego4D-NLQ, IoU 0.5)</sub></td>
    <td align="center"><b>1.00</b><br><sub>fact coverage, SciAgent<br>(6 held-out questions)</sub></td>
    <td align="center"><b>4,860+</b><br><sub>articles ranked in the<br>news recommender</sub></td>
  </tr>
</table>

### how SciAgent answers

```text
question
  └─ model picks from 5 tools: search_literature · retrieve_evidence · inspect_figure
                               check_evidence_consistency · analyze_corpus
       └─ BM25 top-40 + BGE top-40 ─▶ RRF ─▶ cross-encoder rerank
            └─ relevance gate: weak chunks are withheld, so there is nothing weak to answer from
                 └─ draft ─▶ claims checked against cited passages ─▶ answer, one citation per claim
```

### stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=5eead4">
  <img alt="C++" src="https://img.shields.io/badge/C++-0d1117?style=flat-square&logo=cplusplus&logoColor=5eead4">
  <img alt="Java" src="https://img.shields.io/badge/Java-0d1117?style=flat-square&logo=openjdk&logoColor=5eead4">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-0d1117?style=flat-square&logo=javascript&logoColor=5eead4">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-0d1117?style=flat-square&logo=postgresql&logoColor=5eead4">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-0d1117?style=flat-square&logo=pytorch&logoColor=5eead4">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Transformers-0d1117?style=flat-square&logo=huggingface&logoColor=5eead4">
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-0d1117?style=flat-square&logo=opencv&logoColor=5eead4">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=5eead4">
  <img alt="React" src="https://img.shields.io/badge/React-0d1117?style=flat-square&logo=react&logoColor=5eead4">
  <img alt="Solidity" src="https://img.shields.io/badge/Solidity-0d1117?style=flat-square&logo=solidity&logoColor=5eead4">
  <img alt="Git" src="https://img.shields.io/badge/Git-0d1117?style=flat-square&logo=git&logoColor=5eead4">
</p>
