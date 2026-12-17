# Hi, I'm Angel Silvar

Data analyst with an M.S. in Mathematics, now building applied ML and automation projects: audio and OCR detection, local LLMs and AI video generation, all running on my own AMD GPUs.

## What I'm working on

- **Content automation pipeline (Python, Flask).** Three pipelines that turn raw gameplay and commentary recordings into finished YouTube videos and Shorts. It detects highlights from audio fingerprints and OCR, transcribes with Whisper, writes titles with a local LLM (Qwen via Ollama) and handles editing, effects and export. Weekly views on my gameplay channel grew from a low of about 400 to over 37,000 after it went live. The code is private.
- **Clip selection model.** Logistic regression trained on my own approve and reject decisions, to cut down how many clips I review by hand. Early results: high precision, about 50% recall.
- **RAG over channel analytics.** Local embeddings (nomic-embed-text via Ollama) with cosine-similarity retrieval to answer questions about video performance, with no vector database.
- **AI video generation.** Wan 2.2 image-to-video through ComfyUI on an RX 9070 XT, chaining short clips into stories, with image editing on a second GPU through stable-diffusion.cpp (Vulkan).
- **Planned: RDNA2 vs. RDNA4 benchmark study.** A controlled comparison of local LLM and Whisper inference on an RX 6750 XT and an RX 9070 XT, with the goal of publishing a paper.

I build these with heavy AI coding assistance. I design the features, test them on real footage and make the product decisions.

## Tools
Python, Flask, Ollama, Whisper, OCR, ComfyUI, Tableau, Power BI, R

## Earlier analytics work
| Project | What it is |
|---|---|
| [supply-chain-tableau-dashboard](https://github.com/angelsilvar/supply-chain-tableau-dashboard) | Tableau dashboard of revenue, shipping cost and order patterns across suppliers, carriers and countries |
| [financial-status-tableau-dashboard](https://github.com/angelsilvar/financial-status-tableau-dashboard) | Interactive Tableau dashboard on income, credit score, employment and car ownership |
| [british-airways-bookings-tableau-dashboard](https://github.com/angelsilvar/british-airways-bookings-tableau-dashboard) | Tableau analysis of 50,000 airline bookings by day, origin and sales channel |
| [cod-player-stats-tableau-dashboard](https://github.com/angelsilvar/cod-player-stats-tableau-dashboard) | Tableau dashboard of player kills, deaths and K/D across teams, modes and maps |
| [garment-productivity-ml-r](https://github.com/angelsilvar/garment-productivity-ml-r) | R project comparing logistic regression, lasso, tree models, random forest, boosting and SVM |
| [heart-failure-regression-analysis](https://github.com/angelsilvar/heart-failure-regression-analysis) | Linear and logistic regression on heart failure patient records |
