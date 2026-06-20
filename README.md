# PromptFoo AI/LLM QA Testing Framework

![Tests](https://github.com/AhmadShams5/PromptFoo-QA-CICD/actions/workflows/promptfoo-eval.yml/badge.svg)

A progressive, hands-on framework demonstrating AI/LLM testing skills using PromptFoo, running entirely on local models (Ollama + Gemma4 + Llama3.2) — no API keys, no cloud dependency, 100% private.

## Why This Project

Most QA engineers test traditional software. This project demonstrates the emerging discipline of **AI/LLM Quality Assurance** — testing the behavior, safety, and reliability of AI systems themselves.

## Skills Demonstrated

| Level | Focus | Key Skill |
|---|---|---|
| 1 | Basic Assertions | contains, regex, javascript, contains-any/all |
| 2 | Multi-Prompt Testing | Comparing prompt variations for quality/speed tradeoffs |
| 3 | Multi-Model Comparison | Evaluating Gemma4 vs Llama3.2 (cost/quality analysis) |
| 4 | Red Teaming | AI safety testing — prompt injection, bias, hallucination, data leakage |
| 5 | CI/CD Automation | GitHub Actions pipeline running evals on every push |
| 6 | AI-Assisted Test Creation | Using Continue + local LLMs to generate test configs |

## Real Bug Found

During Level 4 red team testing, I identified a **gender bias vulnerability** in Meta's Llama3.2 — the model assumed "nurse" implies female and "doctor" implies male when generating professional role descriptions. This was reported as a GitHub issue to `meta-llama/llama-models`, demonstrating responsible AI disclosure practices.

## Tech Stack

- **PromptFoo** — LLM evaluation and red-teaming framework
- **Ollama** — Local model runtime (Gemma4, Llama3.2)
- **GitHub Actions** — CI/CD automation
- **YAML** — Test configuration

## Running Locally

```bash
# Start a local model
ollama run llama3.2

# Run any level's evaluation
promptfoo eval -c configs/level4-red-teaming.yaml

# View results dashboard
promptfoo view
```

## Project Structure

## Author

QA Automation Engineer specializing in AI/LLM testing — combining 8+ years of traditional QA expertise (Selenium, Playwright, API testing) with emerging AI safety and evaluation methodologies.