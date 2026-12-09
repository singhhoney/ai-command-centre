# Experiment 003 — AI Tool Calling Validation

## Objective

Validate whether a Gemini-powered AI agent can securely select and execute Python tools, receive actual tool results and perform sequential multi-tool reasoning.

## Environment

- Development platform: Google Colab
- Language: Python
- Provider: Google Gemini API
- Validated model: gemini-3.5-flash-lite
- Python version: 3.13.18
- Google Gen AI SDK version: 2.34.0
- Pydantic version: 2.14.4
- Jedi version: 0.20.2

## Test Methodology

1. Implement five deterministic or knowledge-retrieval Python tools.
2. Execute twelve local unit tests.
3. Implement function allowlisting and argument validation.
4. Execute five security tests.
5. Validate AI-generated function requests.
6. Execute requested functions through the secure executor.
7. Implement a bounded agent execution controller.
8. Execute three controller boundary tests.
9. Validate five integration scenarios.
10. Inspect execution logs and consolidate metrics.

## Integration Results

| Scenario | Result |
|---|---|
| EC2 cost estimation | PASS |
| Kubernetes troubleshooting | PASS |
| Business ROI calculation | PASS |
| Agent registry discovery | PASS |
| Sequential multi-tool reasoning | PASS |

## Verified Calculation Results

- Monthly EC2 compute cost: USD 350.40
- Annual EC2 compute cost: USD 4,204.80
- Business investment: INR 5,000
- Business total return: INR 15,000
- Business net profit: INR 10,000
- Simple business ROI: 200%
- Sequential compute-cost ROI: 256.74%

The cost estimates are hypothetical and do not represent live AWS pricing or complete business profitability.

## Consolidated Metrics

| Metric | Actual |
|---|---:|
| Implemented tools | 5 |
| Local unit tests passed | 12 |
| Security tests passed | 5 |
| Controller boundary tests passed | 3 |
| Integration scenarios passed | 5 |
| Integration API requests | 11 |
| Integration tool executions | 6 |
| Reported integration tokens | 8097 |
| Audit log entries | 12 |
| Average tokens per request | 736.09 |
| Average tokens per scenario | 1619.40 |

API and token totals cover the five retained integration scenarios. They exclude standalone experiments, failed requests and repeated executions.

## Incident S03-API-001

### Description

The original Gemini model returned HTTP 503 UNAVAILABLE, reporting high model demand.

### Initial Resolution

Waiting and retrying did not resolve the problem.

### Final Resolution

Manual failover to gemini-3.5-flash-lite.

### Outcome

Function calling and subsequent integration tests succeeded without changing the underlying Python tools.

### Lessons Learned

- External model availability is not guaranteed.
- Provider and model failover should be designed into the architecture.
- Repeated uncontrolled retries should be avoided.

Status: Resolved.

## Incident S03-TEST-001

### Description

The sequential multi-tool assignment failed because the expected ROI assertion was incorrectly set to 256.73%.

### Root Cause

Incorrect expected value in the test.

### Actual Result

256.74%.

### Resolution

Corrected the expected ROI and revalidated the existing execution trace without additional API requests.

### Lessons Learned

- Test assertions can contain defects.
- Inspect actual execution evidence before modifying working application logic.
- Derive expected numerical values from independently defined calculations where appropriate.

Status: Resolved.

## Sequential Tool Chaining

The agent successfully requested the EC2 estimation tool, received its annual compute cost and subsequently requested the ROI tool using that value.

The tools were requested in separate model rounds, and their inputs and outputs were validated.

This demonstrates observable sequential tool chaining, not proof of the model's internal reasoning.

## Security Controls

Function allowlisting, permission checks, strict argument validation, bounded execution and in-memory audit logging were implemented.

## Limitations

- No live infrastructure or financial market connectivity
- No autonomous multi-agent delegation
- No persistent audit storage
- No production-grade authorization
- No automatic retry or failover layer
- No independent factual verification of all model-generated text

## Conclusion

All twenty local, security and controller boundary tests passed. All five integration scenarios passed.

The experiment successfully demonstrated bounded AI-directed local software execution and sequential tool chaining.

Results were validated in the developer's Colab environment.
