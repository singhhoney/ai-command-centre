# Experiment 001 — AI Model Comparison

**Date:** 8 December 2026  
**Project:** AI Command Centre  
**Status:** Completed

## Objective

Evaluate four AI platforms for potential roles in a modular multi-agent AI workforce.

## Methodology

Submit an identical AI business research prompt to ChatGPT, Claude, Gemini and Perplexity. Evaluate responses against six equally weighted criteria.

## Results

| Criteria | GPT | Claude | Gemini | Perplexity |
|---|---:|---:|---:|---:|
| Reasoning | 8.5 | 9.5 | 9.0 | 8.0 |
| Research accuracy | 7.5 | 8.5 | 5.5 | 7.5 |
| Technical depth | 8.5 | 9.0 | 9.5 | 8.0 |
| Creativity | 7.0 | 8.5 | 9.5 | 8.5 |
| Practical feasibility | 9.0 | 9.0 | 8.0 | 7.5 |
| Response quality | 9.5 | 9.0 | 8.0 | 8.5 |
| Total / 60 | 50.0 | 53.5 | 49.5 | 48.0 |

## Findings

- Claude achieved the highest overall score.
- Gemini demonstrated strong technical depth and creativity.
- GPT demonstrated strong response quality and practical feasibility.
- Perplexity remains a candidate for independent research and source discovery.

## Proposed Architecture Decisions

- Retain GPT as the central interactive assistant.
- Use Claude for independent reasoning and technical reviews.
- Use Gemini for technical experimentation.
- Use Perplexity for supporting research.
- Introduce cross-validation between specialist agents.
- Keep model selection configurable and vendor-independent.

## Limitations

- Only one task was evaluated.
- Scores involve subjective judgment.
- Research accuracy requires independent source verification.
- Model versions, settings and execution times were not recorded.
- API performance and operating costs were not tested.
- Agents are currently coordinated manually, not autonomously.

## Next Steps

- Learn AI API fundamentals.
- Execute the first programmatic model request.
- Validate structured JSON responses.
- Build the first independent research agent.
