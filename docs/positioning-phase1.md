# DLX Phase 1 Positioning

The public strategy for Phase 1 is a thin MCP-native trust proxy.

That means the evaluator story is deliberately narrow:

- public face: `extract`, `get_execution`
- core promise: accepted-first execution, validated success, or safe failure
- public evidence: terminal status plus receipt reference

The gateway remains behind this surface as an internal / secondary delivery layer. It may matter operationally, but it is not the public product face and should not anchor evaluator understanding.

The surface stays narrow on purpose:

- it keeps the trust boundary legible
- it avoids implying a broad public API before the semantics are ready
- it keeps evaluation focused on outcome truth instead of product sprawl
