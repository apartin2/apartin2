# Aaron Partin

**Senior Data Scientist | Applied Machine Learning, Causal Inference & Production GenAI**  
Saint Johns / Jacksonville, FL · [LinkedIn](https://www.linkedin.com/in/aaron-partin)

I build statistical, ML, and GenAI systems—and own them from raw data and leakage audits through FastAPI, Docker, and AWS ECS. My production work in sports & event analytics is proprietary, so this GitHub houses **public, reproducible analogs** on open datasets: **temporal validation, calibration, causal inference, and deterministic evaluation** over hype.

---

## Core Areas

- **Applied ML & Causal Statistics:** Propensity, uplift, and churn modeling (LightGBM, XGBoost, Platt/isotonic calibration), Kaplan-Meier survival analysis, Bayesian hierarchical models (PyMC), panel econometrics (fixed effects, DiD), learning-to-rank, and Monte Carlo simulation.
- **Forecasting & Uncertainty:** SARIMAX, ETS, gradient-boosted challengers, empirical-Bayes shrinkage, and conformal prediction intervals.
- **GenAI & Retrieval Systems:** Hybrid retrieval (BM25 + dense embeddings + RRF + reranking), tiered document OCR, LLM-as-judge evaluation, DSPy prompt optimization, LangGraph, and AWS Bedrock / Gemini.
- **Production Delivery:** Python, FastAPI, TypeScript/Next.js BFFs, Docker, AWS (ECS/Fargate, ALB + Entra OIDC, Route 53, S3, Redshift, Lambda), dbt, and zero-downtime model serving.

---

## Featured Projects

| Repository | What it demonstrates | Stack |
|---|---|---|
| **[cpu-hybrid-rag](https://github.com/apartin2/cpu-hybrid-rag)** | CPU-only hybrid RAG (dense ONNX + BM25 + RRF) with tiered OCR (Tesseract -> vision LLM fallback), retrieval/cost eval harness, and a Next.js BFF auth/contract boundary | Python 3.12, FastAPI, `fastembed`, `bm25s`, Tesseract, Gemini, Next.js 16, Docker |
| **[market-intelligence-systems](https://github.com/apartin2/market-intelligence-systems)** | Leak-safe propensity & survival/churn modeling, probability calibration, and agent interoperability roadmap | Python, FastAPI, LightGBM, scikit-learn |

---

## Stack

**Stats & ML:** Python (`pandas`, `scikit-learn`, `LightGBM`, `XGBoost`, `statsmodels`, `PyMC`, `lifelines`), SQL, `dbt`, R  
**GenAI:** Hybrid retrieval & reranking, LLM-as-judge evaluation, `DSPy`, `LangGraph`, AWS Bedrock, Google Gemini  
**Production:** FastAPI, TypeScript, Next.js, Docker, AWS (ECS/Fargate, S3, Redshift, ALB, Route 53, Lambda), Snowflake
