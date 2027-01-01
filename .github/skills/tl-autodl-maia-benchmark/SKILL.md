---
name: tl-autodl-maia-benchmark
description: Use when editing, reviewing, or validating this repository's Transfer-Learning AutoDL MAIA-300 validator consumer, GitHub Actions integration, or syntax-check documentation.
---

# tl-autodl-maia-benchmark

Use this skill when working in `photon-atom-bot/tl-autodl-maia-benchmark`, a consumer that calls the reusable Transfer-Learning validator for `Transfer-Learning/python/autodl/maia_benchmark.py`. The README documents a syntax-only check using `python -m py_compile`; it does not import the source, execute its function, or establish runtime behavior.

## Workflow

1. Read the README and the relevant workflow before proposing a change. Treat this repository as the consumer/caller, not as the upstream validator implementation. Keep edits limited to the consumer's integration and documentation unless the task explicitly requests otherwise.
2. Preserve the documented validation boundary: syntax/bytecode checks only. For a syntax-only request, use the documented `python -m py_compile` check on the available target, or review the relevant configuration statically if that target is unavailable. Do not describe either as runtime, functional, correctness, or hardware validation.
3. The README says the caller is restricted to `workflow_dispatch` until the upstream owner publishes `.github/workflows/transfer-learning-validation-suite.yml`, and that `@main` is provisional. Do not imply the reusable workflow is published or dispatchable; before dispatch, follow the README's requirement to replace `@main` with the immutable commit SHA containing the suite.
4. For benchmark or performance requests, do not start expensive workloads or actions that may affect hardware unless explicitly asked. Clarify what is being run and its expected cost/scope before any such run. Prefer the syntax-only check when it answers the request.
5. Report exactly what was inspected or checked, the result, and what remains unverified. Call out missing upstream workflow publication or an unavailable source/target rather than filling gaps with assumptions.

## Boundaries

- Do not invent commands, inputs, APIs, workflow availability, implementation behavior, or validation results not supported by repository documentation or inspected files.
- Do not claim that compiling syntax proves that a benchmark runs correctly, performs well, or works on MAIA-300 hardware.
- Do not silently change the manual-dispatch gate, reference pinning, or validation scope.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
