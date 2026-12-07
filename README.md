# AdsCrawl skills

Webpage content extraction, PNG screenshots, temporary remote CDP control, and persistent cloud browser profiles with saved routing, CDP automation, Live human handoff, and confirmed stop.

The skill entry point is [`skills/SKILL.md`](skills/SKILL.md), named `adscrawl-browser`. Install/package the complete `skills/` directory so its references and Python helper remain available. See the [persistent lifecycle reference](skills/references/cloud-browsers.md) for authentication, quotas, errors, and a complete example.

## Related skill: adscrawl-harness

Use [adscrawl-harness](https://github.com/AdsCrawl/adscrawl-harness) for multi-step clicks, form input and navigation through Browser Harness. Keep this `adscrawl-browser` skill for one-shot extraction, screenshots and direct AdsCrawl browser lifecycle operations. The two skills are installed separately; the product-level [adscrawl skill](https://docs.adscrawl.net/skill.md) is the API workflow reference.

Browse the [English Browser Skills directory](https://www.adscrawl.net/integrations/browser-skills/) or [中文目录](https://www.adscrawl.net/zh/integrations/browser-skills/), then follow the [English setup](https://docs.adscrawl.net/sdks/harness) or [中文安装说明](https://docs.adscrawl.net/zh/sdks/harness). The catalog contains upstream knowledge, not live-verified AdsCrawl connectors.

## Install or refresh a local skill

| Agent | Local personal skill directory |
| --- | --- |
| Codex | `~/.agents/skills/adscrawl-browser` |
| Claude Code | `~/.claude/skills/adscrawl-browser` |
| Cursor / Grok Agents Window | `~/.agents/skills/adscrawl-browser` or `~/.cursor/skills/adscrawl-browser` |
| Grok Terminal | `~/.agents/skills/adscrawl-browser` or `~/.grok/skills/adscrawl-browser` |

Install only one copy per agent to avoid duplicate names. Keep `SKILL.md`, `references/` and `scripts/` together. The example below defaults to the shared local `~/.agents/skills` path.

Local installation does not automatically reach cloud agents. [Grok Build](https://docs.grok.com/build/agents-window/skills) requires explicit Cloud Agents sync for user skills in `~/.cursor/skills/`; it does not copy `~/.agents/skills/` automatically. [Claude Code cloud sessions](https://code.claude.com/docs/en/skills) do not read your local `~/.claude/skills/`; use the documented account or repository installation for the intended cloud session.

Download the repository ZIP from its GitHub Code menu, or use an existing reviewed checkout. Run from this repository root; install the entire directory, including references and scripts:

```bash
skill_target="$HOME/.agents/skills/adscrawl-browser"
skill_backup="$HOME/.local/state/adscrawl/skill-backups/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$(dirname "$skill_target")"
if [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
  mkdir -p "$skill_backup"
  mv "$skill_target" "$skill_backup/adscrawl-browser"
fi
cp -R skills "$skill_target"
python3 "$skill_target/scripts/cloud_browser.py" --help
```

Start a new Agent task after refreshing. Confirm that the loaded skill describes JSON screenshot URL downloads, generic JSON extraction, saved-profile Start, and `AdsCrawl.getFileLease` with file IDs. The backup preserves any previous local customizations. This standalone installation is separate from the Codex plugin cache; update that plugin through its marketplace installer.

## Validation

The lifecycle helper uses Python 3.9+ and the standard library. Run its HTTP mock tests from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

Tests use fake credentials and loopback HTTP servers. Real browser, proxy egress, billing, and production quota verification require a separate test environment.

This repository has no version manifest or automatic publication workflow. Submit source changes through a PR; marketplace publication is a separate action. Packaging must retain `SKILL.md`, `references/`, and `scripts/` together.
