# PEFY CrewAI Security Qualification Plan

This branch is reserved for controlled qualification of upstream policy-denial propagation and related runtime fixes. Do not merge broad upstream history without PEFY adaptation inventory and ΩBENCH evidence.

Required invariants:

- A denied policy/pre-model decision must terminate the affected execution path.
- Denials must never be converted into provider retries, fallback execution, fail-open continuation, silent success, or execution without required planning/knowledge/guardrail enforcement.
- Sync and async provider paths must behave identically.
- Denial telemetry must include requester, policy, decision, affected step, and terminal outcome without exposing secrets.

Required ΩBENCH cases:

- planning denial
- knowledge retrieval denial
- memory read/write denial
- guardrail denial
- retry and fallback paths
- parallel step execution
- conversational flow suspend/resume
- tool-result preservation with empty final answer
- failure telemetry correctness

Preserve all PEFY-specific adaptations before upstream convergence. Rollback requires the last-qualified branch/image, dependency lock state, configuration snapshot, and test evidence.
