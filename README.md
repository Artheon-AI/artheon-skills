# Artheon skills

Artheon's plugin marketplace, named `artheon`. It ships the Agent Skills behind Artheon's offer to Claude and other agents. Each plugin is a folder of plain Agent Skills.

| Plugin | Skills | For |
|---|---|---|
| `knowledge-base` | `kb-setup`, `kb-guide`, `notion-nightly-maintenance`, `notion-weekly-maintenance` | Everyone using a Notion knowledge base built from Artheon's template |
| `sales` | `daily-outreach`, `weekly-sales-review` | People who sell, in a base with the CRM module |
| `project-management` | `pm-cycle-planning`, `pm-daily-standup` | People who plan their work in weekly cycles, in a base with the project management module |

`project-management` depends on `mattpocock-skills` from Matt Pocock's marketplace ([mattpocock/skills](https://github.com/mattpocock/skills)): its planning runs on his `grilling` skill. Add that marketplace too; installing the plugin then installs the dependency.

## Add the marketplace

Add it once, then install the plugins you need.

**Claude app:** Customize > Plugins > Add > Add marketplace, enter `Artheon-AI/artheon-skills`, then install `knowledge-base`, `sales` if you sell, and `project-management` if you plan in cycles. For `project-management`, first add the marketplace `mattpocock/skills` the same way and install `mattpocock-skills`. Plugins update on their own.

**Claude Code:**

```sh
claude plugin marketplace add Artheon-AI/artheon-skills
claude plugin install knowledge-base@artheon
claude plugin install sales@artheon   # if you sell
claude plugin marketplace add mattpocock/skills   # for project-management
claude plugin install project-management@artheon
```

Inside a session, `/plugin marketplace add Artheon-AI/artheon-skills` and `/plugin install knowledge-base@artheon` (or `sales@artheon`) do the same. Run `claude plugin marketplace update artheon` to pick up a new release.

## Template versions

The Notion template's changelog is [`plugins/knowledge-base/skills/kb-setup/references/template-changelog.md`](plugins/knowledge-base/skills/kb-setup/references/template-changelog.md).

## Credits

The question rounds in `pm-cycle-planning` use Matt Pocock's [`grilling`](https://github.com/mattpocock/skills) skill.

## Licence

[MIT](LICENSE).
