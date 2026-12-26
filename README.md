## Hi, I'm Rahul

Full-stack and applied AI engineer with 4.5 years of experience. I build the boring parts of AI systems: the control plane, the measurement, and the tooling that tells you whether a change actually helped.

**Portfolio, with live demos of each project:** [rahulk098.github.io](https://rahulk098.github.io)

Open to AI engineer and software engineer II roles.

### Projects

| Project | What it does | Proof |
|---|---|---|
| [Groundtruth](https://github.com/rahulK098/groundtruth) | Regression-gated evaluation harness for retrieval: fails the build when quality drops | Hybrid retrieval +0.096 nDCG@10 over dense; the gate caught a reranker that made ranking worse |
| [Doorman](https://github.com/rahulK098/doorman) | Layered prompt-injection defense that checks an agent's next action against the user's intent. `pip install doorman-guard` ([PyPI](https://pypi.org/project/doorman-guard/)) | 0 of 68 attacks executed; its weekly red-team CI found and closed 8 real bypasses |
| [Veil](https://github.com/rahulK098/Veil) | Policy-driven PII and secrets scrubber in front of every LLM call and log write | 16 of 18 entity types at 1.00 precision and recall; 5 upstream detector gaps found and closed |
| [ClaimGuard](https://github.com/rahulK098/claimguard) | Bounded, replayable multi-agent claims triage (LangGraph) that never pays out without a human. [v0.1.0](https://github.com/rahulK098/claimguard/releases/tag/v0.1.0) | 29 of 30 claims triaged correctly in a live graded run, at $0.0022 per claim; 6 of 6 adversarial attacks held by guards in code |
| [Route Memory](https://github.com/rahulK098/route-memory) | Offline-first PWA that records the path you actually walked and guides you back along it | Unit tests plus a Playwright run that drives the app through a simulated GPS walk, including with no internet |

### What I work with

- **AI and retrieval:** hybrid retrieval (BM25, RRF, pgvector), reranking, IR metrics, LLM-as-judge, prompt-injection defense, PII detection, Anthropic SDK, LangGraph, Ollama, Whisper
- **Backend:** Python, FastAPI, Pydantic, Postgres, SQLite, Celery, Redis, Docker, OpenTelemetry
- **Quality:** pytest, mypy --strict, ruff, GitHub Actions eval gates
- **Frontend:** TypeScript, Next.js, JavaScript, MapLibre, Playwright

### Contact

[Portfolio](https://rahulk098.github.io) · [LinkedIn](https://www.linkedin.com/in/rahul-kumar-64a389179/) · [Résumé](https://drive.google.com/file/d/1xpbsFlnKWjM8LWLAjVYdzOgKRs6vnPAk/view?usp=sharing) · rk406424@gmail.com
