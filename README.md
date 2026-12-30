# Habibul Rahman Qalbi (Habi)

**AI Engineer and Python Backend Engineer** in Surabaya, Indonesia (UTC+7), working remotely since 2023 for Airconcur, the Taipei company behind Growise.

I build AI agents and the backends behind them. Most of my time goes into TAM AI, a Growise platform that finds buyers for companies that export. I'm the main engineer of its AI service.

**[Portfolio and case studies](https://habibulrahman.com/)**, **[CV (PDF)](https://habibulrahman.com/Habibul_Rahman_Qalbi_CV.pdf)**, **[LinkedIn](https://www.linkedin.com/in/upchunk/)**, **[Contact](https://habibulrahman.com/#contact)**

## Measured results

| What changed | Result | How it was measured |
|---|---|---|
| Agent run time, TAM AI | 42% less, at 27% lower cost | 18 eval runs; correct runs rose from 16 to 18 |
| Prompt size in long chats, TAM AI | 49% smaller | 21 of 21 eval checks passing before and after |
| Right companies found by search over stored data, TAM AI | 82% to 98% | recall on 12 labelled searches, with a third fewer results sent to the AI agent |
| Requests to change a map of possible buyers understood correctly, TAM AI | 38 of 41 | labelled requests in English, Traditional and Simplified Chinese, Japanese and Korean |
| Spreadsheet search memory, AI Workflow | 655 MB to 82 MB | benchmark on 20,000 chunks |

The code behind these is private. The [case studies](https://habibulrahman.com/#projects) explain how I got there.

## Merged open-source pull requests

Two fixes I would show first: [#19413](https://github.com/run-llama/llama_index/pull/19413) stops agents that kept running after a tool had given the final answer, and [#17556](https://github.com/run-llama/llama_index/pull/17556) fixes OpenAI requests that failed on empty messages.

<!-- OSS:START -->
- **[run-llama/llama_index](https://github.com/run-llama/llama_index)** — 9 merged PRs · latest: [#21065 feat(llms/openai): Add support for Mini and Nano variants of GPT 5.4](https://github.com/run-llama/llama_index/pull/21065)
- **[run-llama/llama-agents](https://github.com/run-llama/llama-agents)** — 1 merged PR · latest: [#200 fix: :bug: Fix remove task functionality on _execute_task, specially when the task has gone missing](https://github.com/run-llama/llama-agents/pull/200)
- **[pengxiaoo/llama-index-fastapi](https://github.com/pengxiaoo/llama-index-fastapi)** — 1 merged PR · latest: [#2 fix: Fix relative import and win error 10049](https://github.com/pengxiaoo/llama-index-fastapi/pull/2)
<!-- OSS:END -->

## Public projects

- [office-word-count](https://github.com/upchunk/office-word-count): drop-in replacement for a discontinued Python package, published on PyPI as [word-counter-upchunk](https://pypi.org/project/word-counter-upchunk/)
- [3dvt-backend](https://github.com/upchunk/3dvt-backend) and [3dvt-frontend](https://github.com/upchunk/3dvt-frontend): Django and React research prototype that segments veins in ultrasound images and shows them in 3D (the research team developed most of the model)
- [HandWashMotionCNN](https://github.com/upchunk/HandWashMotionCNN): code for my [published paper](https://www.neliti.com/publications/501150/klasifikasi-gerakan-cuci-tangan-berbasis-convolutional-neural-network-cnn) on recognizing handwashing steps with a CNN
- [web-selector-annotator](https://github.com/upchunk/web-selector-annotator): browser extension that finds and annotates unique page elements

## Tools I use most

- **AI:** LlamaIndex, Pydantic AI, OpenAI, Anthropic Claude, Google Gemini, embeddings, rerankers, LLM and agent evaluation
- **Backend:** Python, FastAPI, Django, Celery, RabbitMQ, WebSockets
- **Data:** MongoDB, PostgreSQL, Redis, Pinecone, Apache Airflow, Playwright
- **Cloud:** Docker, AWS, GCP, OCI, GitHub Actions

## Recent activity

<!--START_SECTION:activity-->
1. 🎉 Merged PR [#12](https://github.com/upchunk/upchunk.github.io/pull/12) in [upchunk/upchunk.github.io](https://github.com/upchunk/upchunk.github.io)
2. 🎉 Merged PR [#11](https://github.com/upchunk/upchunk.github.io/pull/11) in [upchunk/upchunk.github.io](https://github.com/upchunk/upchunk.github.io)
3. 💪 Opened PR [#12](https://github.com/upchunk/upchunk.github.io/pull/12) in [upchunk/upchunk.github.io](https://github.com/upchunk/upchunk.github.io)
4. 💪 Opened PR [#11](https://github.com/upchunk/upchunk.github.io/pull/11) in [upchunk/upchunk.github.io](https://github.com/upchunk/upchunk.github.io)
5. 🎉 Merged PR [#10](https://github.com/upchunk/upchunk.github.io/pull/10) in [upchunk/upchunk.github.io](https://github.com/upchunk/upchunk.github.io)
<!--END_SECTION:activity-->

<img src="https://raw.githubusercontent.com/upchunk/upchunk/output/github-contribution-grid-snake-dark.svg" alt="Animated GitHub contribution graph" width="100%" />
