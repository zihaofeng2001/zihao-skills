# zihao-skills

A personal Claude plugin marketplace that mirrors skills from repos which don't
ship their own `.claude-plugin/marketplace.json`.

The plugin files live in this repo (`plugins/`), because claude.ai's
**Customize > Plugins** installs plugins packaged inside the marketplace repo.
A GitHub Action (`.github/workflows/sync-upstream.yml`) runs
`scripts/sync-upstream.sh` daily and commits any upstream changes.

| Plugin | Upstream | Skills |
|---|---|---|
| `apple-design` | [emilkowalski/skills](https://github.com/emilkowalski/skills) (MIT) | apple-design |
| `nature-figure` | [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) (Apache-2.0) | nature-figure, nature-shared (shared references it reads via `../nature-shared/`) |
| `anti-defensive-writing` | [Adkid-Zephyr/anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) (MIT) | anti-defensive-writing-en (English version only) |
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) (MIT) | humanizer (root `SKILL.md` and `agents/`) |
| `deep-research` | [google-gemini/demolab](https://github.com/google-gemini/demolab) (Apache-2.0) | deep-research (this skill only) |
| `answer-me-with-html` | [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) (MIT) | answer-me-with-html, plus `clean` and `config` commands (upstream's `skills/` plugin folder, including its own `plugin.json`) |
| `reframe` | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) (MIT, pstack) | reframe (this skill only; run it with `/reframe`) |
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT) | ponytail, ponytail-audit, ponytail-review, ponytail-debt, ponytail-gain, ponytail-help (skills only; upstream's hooks, always-on activation and task board are left out) |
| `in-your-own-words` | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) (MIT, pstack) | in-your-own-words (this skill only; run it with `/in-your-own-words`) |

## Install

- Claude desktop / claude.ai: **Customize > Plugins > Add > Add marketplace**, enter
  `zihaofeng2001/zihao-skills`, then add the plugins. Turn on **Sync automatically**.
- Claude Code CLI:

  ```bash
  claude plugin marketplace add zihaofeng2001/zihao-skills
  claude plugin install apple-design@zihao-skills
  claude plugin install nature-figure@zihao-skills
  claude plugin install anti-defensive-writing@zihao-skills
  claude plugin install humanizer@zihao-skills
  claude plugin install deep-research@zihao-skills
  claude plugin install answer-me-with-html@zihao-skills
  claude plugin install reframe@zihao-skills
  claude plugin install ponytail@zihao-skills
  claude plugin install in-your-own-words@zihao-skills
  ```

## Add another skill

Add a line to `MAPPINGS` in `scripts/sync-upstream.sh`, run it, add a
`plugins/<name>/.claude-plugin/plugin.json`, and list the plugin in
`.claude-plugin/marketplace.json`.
