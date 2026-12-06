# vdd

Treatment arm of the `sp-vdd` marketplace: Verity-Driven Development.

| Component | Path | Invoke as |
|---|---|---|
| Skill | `skills/vdd-cycle/SKILL.md` | `/vdd:vdd-cycle` |
| Command | `commands/verify.md` | `/vdd:verify` |
| Agent | `agents/verifier.md` | `vdd:verifier` |
| Stop hook | `hooks/hooks.json` → `scripts/vdd-stop-gate.sh` | runs on Stop |

The Stop gate only enforces while `.vdd/active` exists in the project. The verifier and hook run in Claude Code and Cowork; chat surfaces load the skill only.

## Install

```
/plugin install vdd --marketplace sp-not-np/vdd
```

Older Claude Code: `/plugin marketplace add sp-not-np/vdd` then `/plugin install vdd@sp-vdd`.
