# Polysemic Systems for Codex

A proof-of-concept question gate and diagnostic for coding agents. It injects the productive-ambiguity contract on each user prompt and bundles two skills:

- `productive-ambiguity` — discover facts, expose consequential readings, and ask only for operator judgment.
- `diagnose-ai-system` — diagnose Hoarder, Amnesiac, and Museum failure modes from evidence and prescribe the smallest Digest, Strata, or Lethe POC.

## Local install

From a clone of this repository:

```sh
codex plugin marketplace add .
codex plugin add polysemic-systems@polysemic-systems
```

Start a new task after installation so Codex loads the hook and skill. Codex asks you to review and trust plugin-bundled hooks before running them.

## Validate

```sh
python3 -m unittest discover plugins/polysemic-systems/tests
python3 ~/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py \
  plugins/polysemic-systems
```

The package is designed to become `github.com/polysemic-systems/polysemic-codex`.
