# Session 2 — AI APIs and Programmatic AI Agents

## Learning Objectives

- Understand AI APIs and SDKs.
- Understand authentication and secure credential storage.
- Understand tokens, context windows and rate limits.
- Implement programmatic AI model invocation.
- Generate and validate structured JSON output.
- Build reusable AI research components.

## Concepts Learned

### AI APIs

Applications communicate with AI models through authenticated API requests rather than manual website interactions.

### API Keys

API keys authenticate applications and must be stored separately from source code.

### Tokens

Tokens represent units of model input and output. Token consumption affects quotas, performance and potential costs.

### Structured Output

Structured JSON allows AI-generated information to be consumed programmatically by applications and other agents.

### Pydantic

Pydantic defines data contracts and validates generated output against expected schemas.

### Agent Reusability

A single research function can process different topics without modifying its internal implementation.

### Notebook Runtime

Code cells share variables and functions within the same active Python runtime.

### Dependency Management

Recording dependency versions improves reproducibility and helps identify compatibility issues.

## Practical Implementation

Implemented AI Business Research Agent v0.1 using Python, Gemini API, Google Colab and Pydantic.

## Practical Assignment Results

- Kubernetes: 3 opportunities generated.
- Indian stock market: 3 opportunities generated.
- Business automation: 3 opportunities generated.
- Total: 9 opportunities.
- Consolidated structural validation: Passed.

## Architecture Decisions

- Browser-based development to avoid local administrator requirements.
- Free-tier API usage where eligible.
- Secure credentials through Colab Secrets.
- Structured output using Pydantic.
- GitHub for source control and documentation.

## Limitations

The current research agent is a programmatic AI component, not an autonomous agent. It has no live web research, external tools or direct integration with GPT.

## Next Session

Tool calling and function calling.
