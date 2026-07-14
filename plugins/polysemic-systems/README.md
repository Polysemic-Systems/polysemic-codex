# Polysemic Systems for Codex

A proof-of-concept question gate for coding agents. It injects the productive-ambiguity contract on each user prompt and provides a reusable `productive-ambiguity` skill.

## Local install

From the repository containing this package:

```sh
codex plugin marketplace add ./plugins/codex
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
