# AI Tool-Enabled Agent

## Project Overview

The AI Tool-Enabled Agent is the second practical project in the AI Command Centre initiative.

It demonstrates how an LLM can select software functions, provide structured arguments, receive actual execution results and generate a consolidated response.

## Version

v0.1.0

## Technology Stack

- Python
- Google Gemini API
- Google Gen AI SDK
- Pydantic
- Google Colab
- GitHub

## Validated AI Model

gemini-3.5-flash-lite

## Implemented Tools

| Tool | Purpose |
|---|---|
| calculate | Deterministic arithmetic |
| estimate_ec2_cost | Hypothetical AWS EC2 compute cost estimation |
| get_kubernetes_guidance | Local Kubernetes troubleshooting knowledge retrieval |
| calculate_roi | Simple ROI calculation |
| list_available_agents | Static agent registry discovery |

## Architecture

User Request → Gemini → Function Request → Security Validation → Python Tool Execution → Function Response → Gemini → Final Answer

## Security Controls

- Function allowlisting
- Permission verification
- Strict Pydantic argument validation
- Bounded model requests
- Bounded tool executions
- Exception handling
- In-memory execution audit logging
- API key management through Google Colab Secrets

## Getting Started

1. Open the notebook in Google Colab.
2. Configure GEMINI_API_KEY in Colab Secrets.
3. Enable notebook access to the secret.
4. Install the pinned dependencies.
5. Verify dependency compatibility.
6. Execute the notebook cells sequentially.
7. Review the validation results.

Verify model availability and free-tier eligibility before making API requests.

## Validation Results

- Five Python tools implemented
- Twelve local unit tests passed
- Five security tests passed
- Three controller boundary tests passed
- Five integration scenarios passed
- Sequential multi-tool reasoning verified
- Eleven integration API requests
- Six integration tool executions
- 8,097 reported integration tokens
- Twelve audit log entries

## Resolved Incidents

- S03-API-001: Gemini HTTP 503 service unavailability resolved through manual model failover.
- S03-TEST-001: Incorrect expected ROI assertion corrected from 256.73% to 256.74%.

## Current Limitations

- Single-agent architecture
- Gemini-specific provider implementation
- Temporary conversation memory
- In-memory audit logs
- Static agent registry
- No live AWS or Kubernetes connectivity
- No financial transactions
- No autonomous external agent delegation
- No automatic provider failover
- No production-grade authorization or budget enforcement

## Status

Practical implementation and integration validation completed.

Security inspection, documentation and final session acceptance are tracked in PROJECT_STATUS.md.
