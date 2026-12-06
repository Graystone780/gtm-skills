# Graystone GTM Skills

Graystone's internal GTM (go-to-market) methodology library. 49 playbooks across outbound, paid media / ABM, and revenue operations.

Adapted from original work by Ivan Flaco, modified by Graystone Performance Marketing.

See `SKILL.md` for the full index and scope. This skill is surfaced to Claude via symlink at `~/.claude/skills/gtm-skills/`.

## Cross-references

- Brain vault: `Graystone780/graystone-brain`
- Agent specs: `Graystone780/graystone-agents`
- Other Graystone skills: `Graystone780/graystone-skills`

## Adding or evolving playbooks

Playbooks are progressively scoped to Graystone's multi-unit operator cascade. To rewrite a playbook for our cascade, edit in place, prepend a "Graystone-adapted" marker at the top, and commit.

```bash
cd ~/graystone-ai/skills-internal/gtm-skills
$EDITOR 02-abm/meta-ads/meta-ads-b2b-guide.md
git add -A && git commit -m "Adapt meta-ads-b2b-guide for hospitality catering audiences"
git push
```
