# Deepanshu Satpute

Student and software developer. I build agentic AI systems, retrieval pipelines and deep learning models, and I care about measuring whether they actually work.

```console
$ cat about.txt
education   B.Tech, Materials Science & Engineering   IIT Mandi
            B.S., Data Science                        IIT Madras
            Exchange semester                         Leibniz Universität Hannover, Oct 2026 - Mar 2027
location    Hannover, Germany
now         Student Research Assistant (HiWi), Leibniz Universität Hannover, VSS
            LLM-assisted software engineering, code integration, CI/CD
interests   agentic AI, retrieval, video understanding, developer tooling
```

## Projects

| Project | What it does | Stack |
| --- | --- | --- |
| [**SciAgent**](https://github.com/deepanshu8260/SciAgent) | Research assistant over arXiv papers. The model picks its own tools in a hand-written loop (no agent framework), retrieves with BM25 + dense search and a cross-encoder rerank, checks claims with NLI, and declines to answer when the evidence is weak. | Python, FAISS, BGE, SQLite |
| [**HieraOSG**](https://github.com/OrangeRocketeer/CS671-G14) | Extends a 350M-parameter HieraMamba backbone with object-aware cross-attention and shot-level contrastive learning for egocentric video temporal grounding on Ego4D-NLQ. R@1 +15.5%, R@5 +23.9% at IoU 0.5. | PyTorch, Mamba |
| [**News recommender**](https://github.com/suhanee-gupta/narc_DL) | Personalised feed over 4,860+ articles in 24 categories: DistilBERT retrieval, BGE reranker, LinUCB contextual bandits, React frontend, FastAPI backend. | PyTorch, FastAPI, React |
| **Hela PayStream** | Salary streaming dApp. Three Solidity contracts pay wages per second, with employer / HR / employee roles and MetaMask sign-in. Runs on the HeLa testnet. | Solidity, Ethers.js, React |

### How SciAgent answers a question

```text
question
  -> model chooses from 5 tools (retrieve, read figure, NLI check, corpus stats, search arXiv)
  -> BM25 top-40 + BGE top-40 -> RRF -> cross-encoder rerank
  -> relevance gate: weak chunks are withheld, so there is nothing weak to answer from
  -> draft answer -> claims checked against cited passages -> answer with a citation per claim
```

On its 6 held-out questions every citation resolved, every abstention was correct, and fact coverage was 1.00. That is a small set, and the repo's evaluation notes say so.

## Stack

| Area | Tools |
| --- | --- |
| Languages | Python, C++, Java, JavaScript, SQL |
| ML | PyTorch, Hugging Face Transformers, OpenCV, FAISS |
| Web | FastAPI, React, REST APIs |
| Web3 | Solidity, Ethers.js, MetaMask |
| Other | Git, VS Code, SOLIDWORKS |

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/deepanshu-satpute-20a957376) · [LeetCode](https://leetcode.com/u/deepanshu_3286/) (300+ problems solved)
