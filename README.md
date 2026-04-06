# DLX Public Kit

DLX Phase 1 is a public evaluator kit for a thin MCP-native trust proxy. The public face is intentionally narrow: evaluators call `extract`, then `get_execution`, and judge the trust boundary by whether work ends in `succeeded` or `failed_safe`.

The gateway remains behind that surface as an internal / secondary delivery layer. It is not the public product face for Phase 1, and this repo should not be read as a broad gateway, dashboard, marketplace, or multi-workflow offering.

## What Is Included

- evaluator-facing Phase 1 docs
- sanitized request / response examples for `extract` and `get_execution`
- public-safe receipt samples and a static receipt viewer
- a compact verification note describing current local evidence

## What Is Not Included

- private kernel implementation code
- internal runbooks, operator notes, or machine-specific setup
- a broad public API catalog
- multiple public workflows or workflow authoring features

## Start Here

- [docs/quickstart-phase1.md](./docs/quickstart-phase1.md)
- [docs/api-phase1.md](./docs/api-phase1.md)
- [docs/verification-phase1.md](./docs/verification-phase1.md)
- [docs/positioning-phase1.md](./docs/positioning-phase1.md)
- [examples/phase1/README.md](./examples/phase1/README.md)

## Current Local Verification Evidence

Current evidence is local and narrow, not a production claim:

## Currently looking for: 1 invoice-classification workflow with an explicit expected label.
- repo-local MCP stdio probe passed end to end
- `initialize`, `tools/list`, `extract`, and `get_execution` passed
- the final observed outcome was `succeeded`
- a receipt reference was present on the terminal result

## Contact

Email tetsutetsu11@icloud.com for Phase 1 evaluation questions or payload discussion.
