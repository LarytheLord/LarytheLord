# Abid Khan

I make scientific Python fast on CPUs and GPUs, and I build and evaluate LLM tools.
GSoC 2026 at **NumFOCUS / scikit-bio**, where I replaced Cython hot paths with Numba and wrote GPU kernels that run from one source on NVIDIA (CUDA) and AMD (ROCm).

### GSoC 2026: scikit-bio

**36 merged PRs** in [scikit-bio](https://github.com/scikit-bio/scikit-bio/pulls?q=is%3Apr+author%3ALarytheLord+is%3Amerged). The main ones:

| PR | What |
|---|---|
| [#2511](https://github.com/scikit-bio/scikit-bio/pull/2511) | Numba GPU backend for PERMANOVA and Mantel |
| [#2597](https://github.com/scikit-bio/scikit-bio/pull/2597) | Numba GPU kernel for PERMDISP, CUDA and ROCm |
| [#2622](https://github.com/scikit-bio/scikit-bio/pull/2622) | Prefer numba-cuda-mlir for the NVIDIA kernels |
| [#2503](https://github.com/scikit-bio/scikit-bio/pull/2503) | Array API (GPU-resident) support for permanova and mantel |
| [#2515](https://github.com/scikit-bio/scikit-bio/pull/2515) | Distance matrix classes fully device-resident |
| [#2488](https://github.com/scikit-bio/scikit-bio/pull/2488) | Single-pass row-tile PERMANOVA Numba kernel |
| [#2547](https://github.com/scikit-bio/scikit-bio/pull/2547) | Numba engine for PERMDISP |
| [#2706](https://github.com/scikit-bio/scikit-bio/pull/2706) | Dense-panel reads in the condensed Mantel kernel |
| [#2535](https://github.com/scikit-bio/scikit-bio/pull/2535) | Numba GPU kernels in array-API CI, with coverage |

[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/LarytheLord/badge.svg)](https://hub.xerj.org/contributors/LarytheLord) My PERMDISP GPU kernel is in the XERJ Corpus Hub.

### AI evaluation research

- **[values-laundering](https://github.com/LarytheLord/values-laundering)**: a black-box study of how discourse framing shifts an LLM's moral judgment. Data, judge kernels and a one-command reproduce script. ([Kaggle dataset](https://www.kaggle.com/datasets/larythelord/values-laundering-llm))
- **[inspect-speciesism-eval](https://github.com/LarytheLord/inspect-speciesism-eval)**: an evaluation on UK AISI's Inspect framework that finds when a model recognizes a harm and still rates it acceptable. Truncation-aware scorer for reasoning models.
- **[same-facts-softer-words](https://github.com/LarytheLord/same-facts-softer-words)**: the harness behind the framing experiments.

### Other merged open source

[daytona#4107](https://github.com/daytonaio/daytona/pull/4107), [docling#3134](https://github.com/docling-project/docling/pull/3134), [helm#31907](https://github.com/helm/helm/pull/31907), [kubernetes#137283](https://github.com/kubernetes/kubernetes/pull/137283), [OpenHands#13471](https://github.com/All-Hands-AI/OpenHands/pull/13471), [scanpy#3986](https://github.com/scverse/scanpy/pull/3986), [nextflow#6869](https://github.com/nextflow-io/nextflow/pull/6869), [codecarbon#1080](https://github.com/mlco2/codecarbon/pull/1080), [kepler#2431](https://github.com/sustainable-computing-io/kepler/pull/2431), [inspect_evals#1978](https://github.com/UKGovernmentBEIS/inspect_evals/pull/1978), and more in pyinaturalist, Open Food Facts, OpenNutriTracker, pygbif and prometheus/docs.

### Built

- **[Adventurers Guild](https://guilds.work)**: launch self-checks for AI-built apps. Next.js, Prisma/Neon.
- **[Open Permit](https://openpermit.vercel.app)**: monitors development permits and drafts cited objections with an LLM. Supabase.
- **[AFA Resource Chatbot](https://afachatbot.vercel.app)**: RAG over the Asia for Animals resource database. Pinecone, OpenAI.

### Stack

Python, TypeScript, Go. Numba, NumPy, Array API, CuPy, PyTorch, Inspect. Next.js, FastAPI, PostgreSQL, GitHub Actions.

**[abikhn.me](https://abikhn.me)** | llawlietbagsum@gmail.com | [Hugging Face](https://huggingface.co/LarytheLord) | [Kaggle](https://www.kaggle.com/larythelord) | [X](https://x.com/larysonlawliet)
