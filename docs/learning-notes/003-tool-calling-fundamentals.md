# Session 003 — Tool Calling and Function Calling

## Learning Objectives

- Understand function calling in LLM applications.
- Distinguish model-generated requests from actual software execution.
- Implement secure tool registration and execution.
- Validate function arguments using Pydantic.
- Build a bounded agent execution loop.
- Implement sequential multi-tool workflows.
- Understand model failover and test defects.

## Key Concepts

### Function Calling

An LLM generates a structured request describing which function should be executed and which arguments should be supplied.

The application remains responsible for validating and executing that function.

### Tool Registration

Tools are exposed through explicitly defined function declarations and a local registry.

Only registered and permitted tools should be executable.

### Argument Validation

Pydantic validates model-generated arguments before execution.

Validation reduces malformed input risks but does not replace authorization or business-level security policies.

### Function Calling Modes

ANY mode requires the model to request a function.

AUTO mode allows the model to decide whether a function is necessary.

### Agent Execution Loop

The controller manages model requests, tool execution, conversation history, function responses and final answers.

### Sequential Tool Chaining

The output of one tool can become the input of another tool in a subsequent model round.

### Deterministic Computation

Numerical calculations should be delegated to validated software functions rather than relying entirely on model-generated calculations.

### Agent Registry

An agent registry describes agent capabilities and implementation status.

A static registry does not establish live agent connectivity.

### Execution Limits

Bounded model requests and tool calls reduce uncontrolled execution and API consumption.

Application-level limits do not necessarily restrict internal SDK retries.

### Audit Logging

Execution logs provide evidence of tool requests, outcomes and rejected operations.

The current implementation uses temporary in-memory logs.

### Model Failover

When the primary model is unavailable, a compatible alternative model can be selected.

Manual failover was successfully demonstrated during Session 3.

### Test Defects

A failed assertion may indicate an incorrect test expectation rather than a defective implementation.

Session 3 demonstrated this through the corrected ROI assertion.

## Practical Implementation

Five local Python tools were implemented and integrated with the Gemini API.

A secure execution layer and bounded agent controller were developed.

Twenty local, security and controller boundary tests and five integration scenarios passed.

## Architecture Decisions

- Keep deterministic functions separate from LLM reasoning.
- Validate all model-generated tool arguments.
- Maintain explicit tool allowlists.
- Preserve function response history.
- Enforce execution limits.
- Prefer free-tier development resources.
- Require human approval before production or financial operations.

## Future Improvements

- Provider-independent model adapters
- Automatic retry and failover
- Circuit breakers
- Persistent execution logs
- Real agent discovery
- Retrieval-Augmented Generation
- External tool integration
- Human approval workflows
- Multi-agent orchestration

## Learning Outcome

Session 3 established the foundation for secure, tool-enabled AI agents and sequential software workflows.
