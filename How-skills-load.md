# How skills load

A hidden skill sets `disable-model-invocation: true`, which keeps it out of the agent's skill list until a skill or the user names it. The idea comes from [pstack](https://github.com/cursor/plugins/tree/main/pstack). Claude Code and Amp each need their own way to load a hidden skill by name. Skills name a hidden skill as `[[skill:<name>]]`, without its plugin, because skill names are unique across plugins, and each plugin's session context says what that form means in the harness.

```mermaid
flowchart LR
  agent([Agent]) -->|"its description fits the task"| listed["🌐 Listed skill"]
  you([You]) -->|"/plugin:name, or Use name"| command["✨ Command"]
  listed -->|names| command
  listed -->|names| hidden["Hidden skill"]
  command -->|names| hidden
```

`scripts/skills.sh` prints one line per skill: its name, `hidden` or `listed`, `command` or `none`, and its folder.

## In each harness

| | Claude Code | Amp |
| --- | --- | --- |
| Loader | The SessionStart hook in `hooks/hooks.json`, which runs `scripts/session-context.sh` | `amp/index.ts`, which the `index.ts` at the plugin's root exports |
| What the loader does | Tells the agent that `[[skill:<name>]]` means: read the `SKILL.md` in the folder named after the skill under `skills/`, at any depth, never with the Skill tool, and give that path to a subagent that needs the skill | Registers each skill from the folder that `scripts/skills.sh` prints, and each hidden one with `listed: false` |
| How a hidden skill loads | The agent reads its file. The Skill tool refuses a hidden skill and tells the agent not to do its work by other means, so a skill that named it as `plugin:name` would be skipped | Amp's skill tool loads it by its qualified name, while `listed: false` keeps it out of the skill list |
| How you start a command | `/<plugin>:<name>` | A `Use <name>` entry in the command palette |
| Where the plugin's name comes from | `.claude-plugin/plugin.json` | The name of the plugin's folder |

> [!NOTE]
> Reading a file outside the session's folder needs permission, and an installed plugin is outside it. Claude Code asks for the permission unless the permission mode or the settings allow the read. `claude -p` refuses the read without `--add-dir <plugin folder>`.

## Where a skill's folder goes

A skill can have an owner, which is another skill of the same plugin that runs it or routes to it. An owned skill lives in its owner's folder, as `skills/<owner>/<name>/`, so that `skills/` itself holds only the skills that have no owner. An owner can have an owner too.

```
skills/
├── engineering/          listed index skill
│   ├── SKILL.md
│   ├── no-guesswork/     hidden, with engineering as its index skill
│   └── stop-digging/     command, with owner: engineering
└── how/                  command with no owner
```

A skill's owner is the first of these that applies:

1. The skill that `owner: <skill>` names, under `metadata:` in its frontmatter.
2. For a vendored skill, whose file must stay as its source has it, the owner in its row of `vendor/owners.tsv`: the skill, a tab, its owner.
3. Its index skill, when the skill is hidden and is not a command, and the plugin has a `templates/<index>/SKILL.md`. A skill names its index skill with `index: <skill>` under `metadata:`.

A plugin that uses none of the three keeps every skill at `skills/<name>/`.

Claude Code registers only `skills/<name>/SKILL.md` by itself. List the folder of each nested command or nested listed skill under `"skills"` in `.claude-plugin/plugin.json`:

```json
{
  "skills": ["./skills/engineering/stop-digging"]
}
```

A nested hidden skill that is not a command needs no line, because Claude Code's agent reads it by path.

`scripts/check-placement.sh <plugin root>` fails when:

- Two skills share a name, or a skill is not in its owner's folder.
- An owner does not exist, or owners form a loop.
- An owner never names a skill in its folder as `<plugin>:<name>`, in its `SKILL.md` or its references.
- A nested command or listed skill is missing from `plugin.json`, or `plugin.json` lists a folder that holds no skill.
- A relative path in a Markdown file under `skills/` does not resolve from that file's folder.
- A relative link in `README.md` does not resolve from that file's folder, or its anchor names no heading of the Markdown file it points to.
- A destination in `vendor/sources.tsv` does not exist, or `vendor/owners.tsv` names a skill that does not exist. `vendor/sources.tsv` lists the files that `scripts/vendor-fetch.sh` copies from other repositories.
