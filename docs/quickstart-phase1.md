# DLX Phase 1 Quickstart

DLX Phase 1 is evaluated through a thin MCP-native trust proxy. The public path is intentionally narrow:

- `extract`
- `get_execution`

The internal gateway may sit behind this surface, but evaluators should treat the proxy as the product face for Phase 1.

## Fast Path

1. Connect any MCP-capable client to the DLX Phase 1 proxy configuration provided for evaluation.
2. Run `initialize`, then `tools/list`.
3. Confirm the exposed tools are only `extract` and `get_execution`.
4. Call `extract` with a request like [examples/phase1/extract-request.json](../examples/phase1/extract-request.json).
5. Keep the returned `executionId`.
6. Call `get_execution` with [examples/phase1/get-execution-request.json](../examples/phase1/get-execution-request.json) until the status is terminal.
7. Interpret the terminal result: `succeeded` means validation passed and a result was accepted at the contract boundary; `failed_safe` means the run stopped safely without claiming success.

## Minimal Request

```json
{
  "input": {
    "text": "Extract the status token from: order=DLX-1001; status=approved"
  },
  "outputContract": "contract:extract.result.v1",
  "budget": {
    "maximumEu": 1,
    "reserveEu": 1
  },
  "idempotencyKey": "phase1-eval-001"
}
```

## Minimal Poll

```json
{
  "executionId": "exec_01hzphase1example"
}
```

## What To Look For

- accepted-first behavior from `extract`
- terminal truth from `get_execution`
- only one public workflow shape in Phase 1
- receipt reference present on terminal outcomes when generated

## Notes

- Transport details can vary by evaluation setup, but the public semantics stay the same: `extract` first, `get_execution` second.
- Use [api-phase1.md](./api-phase1.md) for the precise surface and [verification-phase1.md](./verification-phase1.md) for current local evidence.
