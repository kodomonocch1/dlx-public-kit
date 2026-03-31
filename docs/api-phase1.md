# DLX Phase 1 API Surface

DLX Phase 1 exposes a narrow MCP-native trust proxy for external evaluation. The public surface is:

- `extract`
- `get_execution`

The gateway is the internal / secondary delivery layer behind this proxy. It is not the public product face.

## `extract`

Purpose: create one guarded extraction execution.

Expected arguments:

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

Accepted-first example:

```json
{
  "executionId": "exec_01hzphase1example",
  "workflowId": "wf_01hzphase1example",
  "status": "accepted",
  "acceptedAt": "2026-03-31T09:00:00.000Z"
}
```

## `get_execution`

Purpose: read tenant-scoped status for one guarded execution.

Expected arguments:

```json
{
  "executionId": "exec_01hzphase1example"
}
```

Succeeded example:

```json
{
  "executionId": "exec_01hzphase1example",
  "workflowId": "wf_01hzphase1example",
  "status": "succeeded",
  "finalOutput": {
    "result": "approved",
    "status": "complete"
  },
  "deliveryState": "recorded",
  "receiptUrl": "/v1/executions/exec_01hzphase1example/receipt"
}
```

Failed-safe example:

```json
{
  "executionId": "exec_01hzphase1safe",
  "workflowId": "wf_01hzphase1safe",
  "status": "failed_safe",
  "safeFailure": {
    "failureClassification": "schema_failure"
  },
  "deliveryState": "recorded",
  "receiptUrl": "/v1/executions/exec_01hzphase1safe/receipt"
}
```

## Status Meaning

- `accepted`: the request was accepted for guarded processing.
- `in_progress`: work is still underway.
- `succeeded`: deterministic validation passed and a result was accepted at the public contract boundary.
- `failed_safe`: the run stopped without claiming success.

## `succeeded` vs `failed_safe`

`succeeded` is the success state evaluators should trust. It means the execution completed and passed the contract checks required for this surface.

`failed_safe` is not a silent error and not a hidden success. It means the system refused to claim a valid result.

## Receipt Reference Meaning

`receiptUrl` should be read as a receipt reference. In Phase 1 it means:

- the execution has a stable receipt reference associated with the terminal outcome
- the receipt reference helps trace the public-safe trust artifact for that run
- the field is not a promise of a broad public receipt API or full internal audit disclosure

Use [../receipt-viewer.html](../receipt-viewer.html) for the public-safe receipt shape and [../examples/phase1/README.md](../examples/phase1/README.md) for sanitized examples.
