# AdsCrawl skills

Webpage content extraction, PNG screenshots, temporary remote CDP control, and persistent cloud browser profiles with saved routing, CDP automation, Live human handoff, and confirmed stop.

The skill entry point is [`skills/SKILL.md`](skills/SKILL.md), named `adscrawl-browser`. Install/package the complete `skills/` directory so its references and Python helper remain available. See the [persistent lifecycle reference](skills/references/cloud-browsers.md) for authentication, quotas, errors, and a complete example.

## Install or refresh a local skill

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
