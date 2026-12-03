# Debu Sinha

I’m a Lead Specialist Solutions Architect at Databricks. I build evaluation tools for language models and study the cases where the evaluator itself gets the answer wrong.

## Evaluation infrastructure

I contributed the [MLflow tracking hook for Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai/pull/3433) and maintain [Inspect MLflow](https://github.com/debu-sinha/inspect-mlflow). When an evaluation score drops, you can open the run in MLflow and trace it back to a model response or tool call. I also contributed the [TruLens scorer integration](https://github.com/mlflow/mlflow/pull/19492) so teams can score agent traces within an MLflow evaluation.

## Research

I contributed the [CodeIPI implementation](https://ukgovernmentbeis.github.io/inspect_evals/evals/ipi_coding_agent/) to Inspect Evals. It tests whether a coding agent can finish a legitimate task while ignoring malicious instructions hidden in project files or issue reports. It runs on [Inspect AI](https://inspect.aisi.org.uk/), the evaluation framework co-developed by the UK AI Security Institute and Meridian Labs.

**[SycoBench-600](https://aclanthology.org/2026.findings-acl.1759/) · Findings of ACL 2026.** When a user challenges an answer, does the model recognize a good correction or simply agree? I built a 600-example multiple-choice benchmark and compared seven assistants on the 555 questions with results for all seven. Models that readily changed their answers didn’t necessarily distinguish good advice from bad. I registered it with Inspect Evals and maintain it as an [external evaluation](https://ukgovernmentbeis.github.io/inspect_evals/evals/sycobench-600/index.html). [Code and evaluation logs](https://github.com/debu-sinha/sycobench-600)

**[The Semantic Illusion](https://arxiv.org/abs/2512.15068) · arXiv preprint.** I tested whether embedding similarity could detect hallucinations in retrieval-augmented answers. At the target coverage, the embedding detector flagged every faithful answer in the HaluEval experiment. A GPT-4 judge flagged 7% on the same data.

## ODSC AI West 2026

In [Evaluating LLM Applications with MLflow](https://odsc.ai/speakers-portfolio/evaluating-llm-applications-with-mlflow/), I walked through a support assistant that promised a refund the policy didn’t allow. The workshop follows that failure from the trace to the release decision, including how to test the judge and tell a real improvement from noise. [Workshop notebooks](https://github.com/debu-sinha/mlflow-eval-workshop)

I wrote [Practical Machine Learning on Databricks](https://www.amazon.com/dp/1801812039) and review technical books for O’Reilly, Packt, and Manning.

[LinkedIn](https://www.linkedin.com/in/debusinha/) · [Google Scholar](https://scholar.google.com/citations?user=V2LfrPwAAAAJ) · [More tools](OSS.md) · [Talks and workshops](SPEAKING.md)
