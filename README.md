# VDD: Verity-Driven Development

A Claude Code plugin marketplace (`sp-vdd`) for comparing **VDD** against a **TDD baseline** across frontier models on standard SDLC/SWE benchmark tasks.

## Install (Claude Code)

```
/plugin marketplace add sp-not-np/vdd
/plugin install vdd@sp-vdd
# or the control arm:
/plugin install tdd-baseline@sp-vdd
```

From a shell: `claude plugin marketplace add sp-not-np/vdd` then `claude plugin install vdd@sp-vdd`.
Restart Claude Code or run `/reload-plugins`.

## Install (claude.ai / Claude Desktop / Cowork)

Customize → Plugins → Add → Add marketplace → Add from a repository → `sp-not-np/vdd`.
Skills work in chat; the verifier agent and Stop-gate hook only run in Cowork and Claude Code.

## Layout

```text
.claude-plugin/marketplace.json      # marketplace "sp-vdd"
plugins/
  vdd/                               # treatment arm
    .claude-plugin/plugin.json
    skills/vdd-cycle/SKILL.md        # /vdd:vdd-cycle
    commands/verify.md               # /vdd:verify
    agents/verifier.md               # vdd:verifier
    hooks/hooks.json                 # Stop gate
    scripts/vdd-stop-gate.sh
  tdd-baseline/                      # control arm
    .claude-plugin/plugin.json
    skills/tdd-cycle/SKILL.md        # /tdd-baseline:tdd-cycle
```

## Benchmark hygiene

- Enable **one** arm per run (`claude plugin disable tdd-baseline@sp-vdd` / `enable`), or load one arm with `claude --plugin-dir ./plugins/vdd`.
- Pin a release: `/plugin marketplace add sp-not-np/vdd#v0.1.0`.
- Bump `version` in each `plugin.json` on every release; users stay on their cached copy until it changes.
- Updates: `/plugin marketplace update sp-vdd` (auto-update is off by default for third-party marketplaces).

## License

Apache-2.0
