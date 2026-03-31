# DLX Phase 1 Evaluation Pack

Use this pack for a compact external evaluation pass.

## Read In Order

1. [README.md](../README.md)
2. [quickstart-phase1.md](./quickstart-phase1.md)
3. [api-phase1.md](./api-phase1.md)
4. [verification-phase1.md](./verification-phase1.md)
5. [examples/phase1/README.md](../examples/phase1/README.md)

## What An Evaluator Should Confirm

- the public story is trust-proxy-first
- the public surface is only `extract` and `get_execution`
- terminal outcomes are `succeeded` and `failed_safe`
- receipt references appear as public-safe trust artifacts
- local verification evidence exists and is stated narrowly

## What This Pack Does Not Try To Do

- document private kernel internals
- present a broad public API suite
- describe dashboards, marketplaces, or multiple public workflows
