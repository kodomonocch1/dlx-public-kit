# Publishing The Evaluator Kit

## Scope

This repo is already arranged as a static evaluator kit at the repository root.

Canonical entry page:

- `index.html`

Supporting public files:

- `kit.css`
- `quickstart.html`
- `api-overview.html`
- `webhook-flow.html`
- `roi-calculator.html`
- `receipt-viewer.html`
- `submit-payload.html`
- `docs/`
- `examples/`

## No-Build Option

This kit is static. No backend or build system is required.

To publish it, expose the repository root as static content.

## Local Preview

Two simple options:

1. Open `index.html` directly in a browser.
2. Serve the repo root from a basic local static server if you want normal relative-URL behavior.

## Publishing Rule

Publish the whole kit, not just one page, so navigation, examples, and supporting docs stay intact.

## Scope Boundary

This publishing note is only for the public evaluator kit. It does not add new runtime endpoints or broaden the public Phase 1 surface.
