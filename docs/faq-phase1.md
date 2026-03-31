# DLX Phase 1 FAQ

## Is DLX Phase 1 a broad gateway product?

No. The public evaluator surface is a thin trust proxy with two tools: `extract` and `get_execution`.

## Why is the public surface so narrow?

Because Phase 1 is proving the trust boundary first: accepted-first execution, validation-gated success, safe failure, and a receipt reference on terminal outcomes.

## Does `failed_safe` mean the run partly succeeded?

No. It means the system did not claim a valid result.

## What does the receipt reference mean?

It points to the receipt record associated with the run. In Phase 1 that is a stable reference, not a promise of a broad public receipt retrieval API.

## Is webhook delivery required?

No. The main evaluator path is still `extract` followed by `get_execution`.
