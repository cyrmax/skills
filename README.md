# Coddy Skills

This repository publishes Agent Skills for Coddy.

## Install and verify

```sh
coddy plugin install cyrmax/skills
coddy skills list
```

## Publish an update

Before publishing a change to an existing skill, increase `metadata.version` in its `SKILL.md` so Coddy can detect the update. After publication, update an installed copy with `coddy plugin update <skill-name>`.
