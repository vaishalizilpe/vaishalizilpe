# Hi, I'm Vaishali

Senior Analytics Engineer. 12+ years. Currently at Apple, first analytics hire
on the ESCI team, building production AI systems with Python, dbt, Airflow and
Snowflake.

**Five of the projects below are auditors.** They check code, pipelines,
retrieval and models. Building something that produces an answer takes a
weekend now. Knowing whether the answer is any good is the job, and that is
where almost nothing exists.

---

## Auditors

### 📄 sec-filings: retrieval, and the harness that caught it lying
**My first retrieval metric reported 4 out of 4. The system was actually at 1 out of 4.**

It scored whether retrieval reached the right *file*, not the right *passage*.
Pinterest's 10-K is 540 chunks and every question contains the word
"Pinterest", so landing some chunk from the right file was close to guaranteed.
The test could barely fail.

A retrieval pipeline over SEC filings for Pinterest, Snap, Reddit and Meta,
rebuilt from EDGAR by a fetch script so every number is reproducible. The
retriever is ordinary TF-IDF with a cross-encoder reranker. The evaluation
harness around it is the point.

**What sets it apart:** 22 findings logged in the order they happened,
including two metrics retired after I proved they were measuring the wrong
thing. An agentic search loop found 7 to 10 of 12 required facts against a
tuned baseline that found 5, and the baseline was measured first. An LLM judge
grades answers without ever seeing the expected answer, matched hand labels 12
out of 12, and passed four negative controls, two of them answers corrupted on
purpose. A separate test confirms answers come from the retrieved documents
rather than model memory. Hybrid retrieval, 80% lexical and 20% semantic,
shipped only after proving pure embeddings are *worse* here: an exact figure
like "$2.2 billion" is not a semantic concept and falls from rank 1 to rank 33.

**Stack:** Python · scikit-learn · sentence-transformers · Anthropic SDK · SEC EDGAR API
👉 [GitHub](https://github.com/vaishalizilpe/sec-filings) · [Findings log](https://github.com/vaishalizilpe/sec-filings/blob/master/FINDINGS.md)

---

### 🔎 llm-code-audit: four ways LLM API code breaks in production
Reads Python source as a syntax tree and finds four specific mistakes. Reading
the wrong block of the reply, which crashes the moment extended thinking is on.
Building a new client on every request. No error handling on the network call.
Nothing in the repo measuring anything.

No model, no API key, no cost, and the same input always gives the same answer.

**What sets it apart:** every rule is a mistake I made and fixed, not a style
opinion. The first version was right one time in five, and the only thing that
caught it was reading the hits by hand. 13 test cases now pin every false
positive the rules have ever produced, CI runs the scanner against its own
source, and the pipeline will not publish a precision figure until 30 hits have
been labelled by hand. A count from a scanner nobody has checked is a guess
with a decimal point.

**Stack:** Python · ast · GitHub API · CI
👉 [GitHub](https://github.com/vaishalizilpe/llm-code-audit)

---

### 🔍 airflow-dag-auditor
An Airflow DAG that audits other Airflow deployments. Reads DAG, run, and task
history through the Airflow 3 REST API and ranks the pipelines most likely to be
causing problems.

**What sets it apart:** it finds the failures nothing else reports. A task that
fails regularly but passes on retry leaves the DAG green, so no dashboard shows
it and no alert fires. The auditor reads archived attempt history and surfaces
those runs specifically. It ships with a seeder that provisions a throwaway
Airflow and generates three weeks of real run history from fixtures with
documented ground truth, so every figure in the report can be checked by hand.

**Stack:** Python · Airflow 3 · REST API · pytest
👉 [GitHub](https://github.com/vaishalizilpe/airflow-dag-auditor)

*v0: flakiness detection working end to end. Runtime drift and orphan detection next.*

---

### 🧠 second-opinion: what a small local model is actually good for
An MCP server that lets Claude ask a 3B or 8B model running on my own laptop
what it thinks. One tool, one file, standard library only, no API key and no
network.

**What sets it apart:** it was built to measure something, and the measurement
came back against it. Two planted bugs suggested the model was reliably right
about **where** a bug is and wrong about **why**, so that went in the README.
A proper test disproved it, and the correction is on the page under the original
claim rather than quietly replacing it. The tool description now carries the
measured numbers and states that its useful range is unproven.

**Stack:** Python · MCP · Ollama · stdio
👉 [GitHub](https://github.com/vaishalizilpe/second-opinion)

---

### 📐 bug-spotter: can a small local model point at the line where a bug is?
Seventeen real bugs taken from my own repositories, each embedded in a realistic
function of about twenty six lines, with the line that is wrong labelled.

**What sets it apart:** it measures against chance, which almost nothing does.
The 3B found 0 of 14 where random guessing scores 11%, so it is worse than
chance. The 8B found 3 where chance is 7%. Neither ever named the right line
and only the right line, in 34 attempts, and both produced perfectly formatted,
confidence-labelled output every single time. The first version of this
measurement reported 82% and was measuring snippet length, since on a two line
snippet naming both lines is a guaranteed hit. That version and its failure are
kept in the README. The result ended a planned fine-tuning project in two hours
with no training run.

**Stack:** Python · Ollama · local models
👉 [GitHub](https://github.com/vaishalizilpe/bug-spotter)

---

## Apps

### 📊 Analytics AI Toolkit
An AI reasoning suite for experimentation that grades its own output.
Deterministic statistics are computed first, then Claude interprets the
verified numbers, so it never invents a statistic. Four tools, connected by
a shared JSON schema so one investigation flows into the next.

- **A/B Test Interpreter:** z-test with Fisher's exact fallback, Welch's t for
  continuous metrics, SRM detection, Bayesian and Benjamini-Hochberg, and a
  ship or hold verdict
- **Sample Size Calculator:** power analysis, MDE curves, test-duration estimate
- **Root Cause Analysis:** hypothesis matrix, diagnostic SQL, ranked next steps
- **Metric Trade-offs:** second-order effects, guardrails, composite metric

**What sets it apart:** a graded eval and error-analysis loop scores every tool's
output (deterministic checks plus an LLM judge) and gates CI. Model-agnostic across
Claude, OpenAI, DeepSeek, and Gemini with one env var. 73 unit tests, green on every push.

**Stack:** Python · SciPy · Claude API · Streamlit · Plotly · GitHub Actions
👉 [GitHub](https://github.com/vaishalizilpe/analytics-ai-toolkit) · [Live App](https://analytics-ai-toolkit-vz.streamlit.app)

---

### 🟠 deLOD: Tableau Calculation Coach
Generates, explains, and debugs Tableau calculated fields from plain English.
3 modes. 5 domain schemas. Includes Tableau Public schema import and CSV field
inference.

**Stack:** Python · Claude API · Streamlit
👉 [GitHub](https://github.com/vaishalizilpe/deLOD) · [Live App](https://delodbyvz.streamlit.app)

---

### 🎓 Zero to PhD
Give it a topic and a number of days. Get a structured, day-by-day learning plan
built entirely on free resources at Harvard and MIT quality, ending with
something you actually built. No link dumps, no paywalls.

**Stack:** Claude Code · Markdown
👉 [GitHub](https://github.com/vaishalizilpe/zero-to-phd)

---

### 🎯 AI Career Advisor
Fetches real job postings, extracts in-demand skills via NLP, and runs a
personalized career gap analysis across 500+ postings per session.

**Stack:** Python · Claude API · Adzuna API · Streamlit · DuckDB
👉 [GitHub](https://github.com/vaishalizilpe/ai-skills-salary-advisor) · [Live App](https://ai-skills-career-advisor.streamlit.app)

---

### 💬 Text-to-SQL Job Market Chatbot
Ask any question in plain English. The model converts it to SQL, runs it against
a real database, and explains the answer.

**Stack:** Python · Claude API · DuckDB · Streamlit
👉 [GitHub](https://github.com/vaishalizilpe/text-to-sql-chatbot)

---

### ✅ Finance Metrics Validator
Automates KPI reconciliation with in-memory SQL validation. CI-gated on every
push, so no manual QA is required.

**Stack:** Python · SQL · DuckDB · GitHub Actions
👉 [GitHub](https://github.com/vaishalizilpe/finance-metrics-validator)

---

## Engineering Principles
- Metrics must be reproducible
- Data must be testable
- Pipelines must be observable
- Assumptions must be documented
- A measurement nobody has checked by hand is a guess

---

## 🛠️ Stack
**AI:** Claude API · Anthropic SDK · MCP · RAG · Embeddings · Retrieval Evaluation · Prompt and Context Engineering · Local models via Ollama
**Data Engineering:** dbt · Snowflake · GCP · BigQuery · Postgres · DuckDB · Airflow
**Languages:** Python · SQL
**BI:** Tableau · Streamlit · Alteryx

---

## 📫 Connect
[LinkedIn](https://www.linkedin.com/in/vaishalizilpe)
