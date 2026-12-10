<div align="center">

<img src="./hero-banner-v2.png" width="100%" alt="Muthukkumaran B, applied AI engineer. I build ML systems you can verify, and the backends that run them."/>

**[Portfolio](https://muthukkumaranb.is-a.dev)** &nbsp;·&nbsp; [Résumé](https://muthukkumaranb.is-a.dev/Muthukkumaran_B_Resume.pdf) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/muthukkumaranb/) &nbsp;·&nbsp; [Email](mailto:mailtomuthukkumaranb@gmail.com)

`Applied AI Engineer` · `Machine Learning` · `LLM Engineering` · `Trustworthy AI`

</div>

## About

Second-year B.Tech Information Technology student at Sri Krishna College of Engineering and Technology, Coimbatore (CGPA 9.05). I build reliable machine learning systems, LLM applications and the backend services that run them, and I care about proving they work: clear baselines, held-out evaluation and results that reproduce from a single command.

- **3 merged fixes in deepset Haystack**, plus 3 open pull requests to LlamaIndex, Django Ninja and Django Ninja Extra
- **Independent research** in conformal prediction under temporal shift, and generative normative modelling for MRI-negative epilepsy
- **Team lead, Smart India Hackathon 2026**: one team of 6 working on two problem statements
- **5x hackathon finalist**
- Looking for backend, ML, applied AI or AI engineering internships, and research internships: remote part-time now, full-time for Summer 2027

## Open Source

### Merged

| Project | Contribution | Status |
|---|---|---|
| **deepset Haystack**<br/><sub>HuggingFaceAPIChatGenerator</sub> | An explicit `run(tools=[])` override was replaced by the tools given at initialisation. The fallback now distinguishes `None` from an intentionally empty list in both `run()` and `run_async()`, with sync and async regression tests.<br/><sub>[Issue #4181](https://github.com/deepset-ai/haystack-core-integrations/issues/4181) · [PR #4247](https://github.com/deepset-ai/haystack-core-integrations/pull/4247)</sub> | Merged · Nov 2026 |
| **deepset Haystack**<br/><sub>TransformersExtractiveReader</sub> | A truthiness-based fallback ignored `stride=0`, so users could not turn off overlap between split sequences. Corrected the fallback and added a regression test.<br/><sub>[Issue #4176](https://github.com/deepset-ai/haystack-core-integrations/issues/4176) · [PR #4177](https://github.com/deepset-ai/haystack-core-integrations/pull/4177)</sub> | Merged · Nov 2026 |
| **deepset Haystack**<br/><sub>LaraDocumentTranslator</sub> | `run(reasoning=False)` still sent `reasoning=True` because overrides used `x or self.x`. Switched all eight run-time parameters to `x if x is not None else self.x`, with a mocked regression test.<br/><sub>[Issue #4168](https://github.com/deepset-ai/haystack-core-integrations/issues/4168) · [PR #4169](https://github.com/deepset-ai/haystack-core-integrations/pull/4169) · [Write-up](https://muthukkumaranb.is-a.dev/notes-x-or-default.html)</sub> | Merged · Oct 2026 |

### Open, not yet merged

| Project | Contribution | Status |
|---|---|---|
| **LlamaIndex**<br/><sub>SimpleDirectoryReader</sub> | Crashed on an fsspec `DirFileSystem` (`'PurePosixPath' object is not iterable`). Passed string paths at the three `fs.open()` call sites, with three regression tests; all 34 reader tests pass.<br/><sub>[Issue #23663](https://github.com/run-llama/llama_index/issues/23663) · [PR #23664](https://github.com/run-llama/llama_index/pull/23664)</sub> | Under review |
| **Django Ninja Extra**<br/><sub>Async operation cloning</sub> | Regression tests that a cloned async operation keeps its custom `is_coroutine` attribute under Django Ninja 1.6.0's operation cloning.<br/><sub>[PR #397](https://github.com/eadwinCode/django-ninja-extra/pull/397)</sub> | Open |
| **Django Ninja**<br/><sub>ModelSchema docs</sub> | Documented why auto-generated primary keys and `blank=True` / `null=True` fields appear as optional or nullable in a `ModelSchema`.<br/><sub>[PR #1835](https://github.com/vitalik/django-ninja/pull/1835)</sub> | Open |

## Research

Two sole-author projects at different stages. Neither has been published, posted as a preprint or peer reviewed.

**Research interests:** Conformal prediction · Adaptive conformal inference · Uncertainty quantification · Trustworthy and reliable ML · Distribution shift and online calibration · Time-series analysis · Predictive maintenance · Biomedical machine learning · Generative normative modelling

### [Conformal prediction under temporal shift](https://github.com/muthukkumaranb/conformal-drive-shift)
<sub>Independent study · Sole author · Oct 2026 – present · **Experiments complete, manuscript in preparation**</sub>

- Fixed conformal calibration vs Adaptive Conformal Inference (ACI) for drive-failure prediction on 19.7M drive-days of real Backblaze Drive Stats (three years, all 1,532 failures kept).
- **Finding:** Month-to-month coverage std of 0.002 under ACI at ~90% average coverage, vs 0.034 for split and 0.029 for Mondrian conformal. Empirical results for this dataset and period, not a theoretical guarantee.
- **Status:** Draft shared with an independent researcher for feedback; not yet submitted or posted as a preprint. Code is public for reproducibility.
- **Stack:** Python, LightGBM, conformal prediction, adaptive conformal inference

### Hidden epileptogenic lesions in MRI-negative epilepsy
<sub>Independent research · Sole author · Jul 2026 – present · **Protocol development, ethics approval pending**</sub>

- Can generative normative modelling help localise focal cortical dysplasia? Proposed design: a 3D VAE trained only on healthy scans, multivariate normative modelling on 34 MELD features, a three-arm comparison against a non-learned baseline, three-way blinding and surgical outcome as the reference standard.
- **Done so far:** Technical pilots only, on synthetic phantoms (planted anomaly recovered in 4 of 8) and the public, de-identified Bonn FCD MRI dataset. No patient data collected and no clinical results.
- **Stack:** Python, PyTorch, 3D VAE, SimpleITK, nibabel

## Selected Projects

All are team projects; each entry states the team size and my contribution.

### [SHIKRA](https://github.com/muthukkumaranb/shikra) — Predicting engine removals for a 54-aircraft fleet
<sub>Smart India Hackathon 2026 · SIH26249 (Ministry of Defence) · Team of 6 · Team lead</sub>

- **Model (mine):** LightGBM quantile ensemble with conformal 80% prediction intervals. 11.64 RMSE on NASA C-MAPSS FD001 vs an 18.45 published CNN baseline; 81% held-out coverage of 80% intervals.
- **System (team):** Fleet simulation cut unscheduled removals from 72.7 to 0 per year; OR-Tools CP-SAT scheduling; 140 tests and bitwise-reproducible runs.
- **My contribution:** Remaining-useful-life model, data-quality quarantine and the HMAC-SHA-256 audit log.
- **Stack:** Python, LightGBM, OR-Tools, Streamlit, SQLite, pytest · [Case study](https://muthukkumaranb.is-a.dev/shikra.html)

### [ShadowCat](https://github.com/muthukkumaranb/ShadowCat) — Early attack warning with a tamper-evident log
<sub>Smart India Hackathon 2026 · SIH26153 (NTRO) · Same team of 6 · Team lead</sub>

- **Model (team):** 0.907 five-minute onset F1 under 37-fold leave-one-episode-out validation; 0.990 detection F1; 75-test suite.
- **System (mine):** Ed25519-signed SHA-256 hash chain with a Merkle root, giving an O(log n) inclusion proof for any forecast and offline tamper detection.
- **My contribution:** The pipeline turning flow records and raw PCAP into a 406-feature per-minute network state, and the cryptographic audit chain.
- **Stack:** Python, PyTorch, scikit-learn, Ed25519 · [Case study](https://muthukkumaranb.is-a.dev/shadowcat.html)

### [SENTINEL](https://github.com/muthukkumaranb/vitcsiorigins) — Insider threat detection
<sub>CSI Origins 2026, VIT Chennai · Finalist · Team of 4</sub>

- Detects valid users performing valid actions in invalid patterns by fusing behaviour (45%), sequence (30%) and Random Forest (25%) scores, scaled by operational context. 47 tests.
- **My contribution:** Most of the React and TypeScript investigation console; contributions to the Flask API, event processing, the ML dataset builder and model registry; the API and architecture docs.
- **Stack:** Python, Flask, scikit-learn, React, TypeScript

### [Mini ERP](https://github.com/muthukkumaranb/minierp) — 14 business modules in one Django codebase
<sub>Odoo x KAHE Hackathon · Finalist · Team of 2</sub>

- **My contribution:** Inventory, purchasing and procurement with Celery background tasks, an audit log built on Django signals, and the local-LLM (Ollama) voice assistant API that maps requests to 8 allowlisted ERP actions.
- **Stack:** Django, DRF, HTMX, Celery, Ollama, pytest · [Case study](https://muthukkumaranb.is-a.dev/minierp.html)

<details>
<summary><b>Other projects</b></summary>
<br/>

| Project | Description | Team |
|---|---|---|
| [HoloTwin](https://github.com/muthukkumaranb/HoloTwin-AeroThon) | Physics-informed digital twin of a turbojet (Aerothon 2026, HAL x IIT Indore). Built the PINN surrogate in PyTorch with physical constraints in the loss, exported to ONNX and compared against a Random Forest. | 2 |
| [ASHA Health Voice Agent](https://github.com/muthukkumaranb/murf-voice-ai) | Multilingual voice assistant for community health workers (Murf AI "10 Days of Voice Agents for Bharat") with consent-based memory, health centre lookup and outbound calls over LiveKit SIP. | — |
| [Document RAG Chatbot](https://github.com/muthukkumaranb/rag-pdf) | Ask questions about a PDF: LangChain, local sentence-transformer embeddings, ChromaDB, top-4 retrieval and Gemini answers grounded in the retrieved context. Streamlit UI and CLI. | — |
| [Platter to Purpose](https://github.com/muthukkumaranb/platter_to_purpose) | Surplus-food rescue platform connecting hotels with orphanages (Sparkathon finalist). Django, email OTP sign-up. [Live demo](https://muthukkumaranb.pythonanywhere.com) | Team |
| [Air Canva](https://github.com/muthukkumaranb/aircanva) | Draw in the air with a webcam: MediaPipe Hands tracks landmarks and OpenCV renders strokes, with a gesture palette and eraser. | Solo |

</details>

## Experience

**Android Development Intern** · Pensive · Remote · *Nov 2026 – Present*
- Building native Android features with Kotlin, Jetpack Compose and Coroutines alongside the iOS and backend teams.

**Student Hackathon Coordinator** · B.Tech IT, SKCET · *Present*
- Coordinate hackathon participation for the department; led the team that conducted the [Tech-Escape](https://www.hackerrank.com/contests/tech-escape/challenges) coding contest.

**Team Lead, Smart India Hackathon 2026** · Team of 6 · *Aug 2026 – Oct 2026*
- Led one team through two problem statements in parallel (SHIKRA and ShadowCat), splitting work into data, ML, backend and front-end tracks and reviewing every merge.
- Both projects were shortlisted at the college level and submitted for the national level.

**Technical Trainer Intern** · CSC Computer Education, Erode · *Apr 2026 – May 2026*
- Taught Python, C and C++ to 50+ students; received a certificate of excellence for communication and technical delivery.

## Hackathons

**Team lead:** Smart India Hackathon 2026 (shortlisted at college level, submitted for national level)

**Finalist:** Odoo x KAHE (Karpagam) · Samhita (MIT Chennai) · Hydro Hackathon (IIT Madras) · Sparkathon (CIT) · CSI Origins (VIT Chennai)

**Participant:** Aerothon 2026 (HAL x IIT Indore) · Murf AI 10 Days of Voice Agents · UIDAI Data Hackathon · Road Safety Hackathon (IIT Madras) · Bharatiya Antariksh Hackathon (ISRO) · Samsung Solve for Tomorrow · Tally CodeBrewers · Snapdragon Multiverse · Flipkart GRiD 8.0

## Technical Skills

| Area | Tools |
|---|---|
| **Languages** | Python (primary), Java, C++, C, Kotlin, TypeScript |
| **ML / DL** | PyTorch, scikit-learn, LightGBM, quantile regression, VAEs (incl. 3D VAE), physics-informed neural networks, normative modelling |
| **Trustworthy ML** | Conformal prediction, adaptive conformal inference, uncertainty quantification, distribution-shift evaluation, baseline benchmarking, Monte Carlo power analysis |
| **GenAI / LLMs** | RAG, ChromaDB, embeddings, semantic retrieval, Haystack, LlamaIndex, LangChain, Ollama |
| **Vision / Imaging** | OpenCV, MediaPipe, SimpleITK, nibabel |
| **Backend** | Django, DRF, Flask, Celery, REST APIs, React, Streamlit, HTMX |
| **Data** | pandas, NumPy, SciPy, SQLite, PCAP processing, OR-Tools CP-SAT |
| **Engineering** | Git, pytest, Ruff, uv, Hatch, reproducible pipelines, open-source code review; SHA-256 / HMAC / Ed25519 audit logs, Merkle trees |

## Education

**B.Tech, Information Technology** · Sri Krishna College of Engineering and Technology, Coimbatore · *2025 – 2029* · CGPA 9.05 / 10

<sub>Coursework: Data structures & algorithms · OOP with C++ · Discrete mathematics · Computer organization & architecture · Operating systems · RDBMS · Finite automata & formal language theory</sub>

---

<div align="center">
<sub>Open to applied AI, ML and backend internships, and research internships · <a href="mailto:mailtomuthukkumaranb@gmail.com">mailtomuthukkumaranb@gmail.com</a></sub>
</div>
