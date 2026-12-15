<!-- covers: hooks/ hooks.json index.ts amp/ scripts/session-context.sh scripts/skills.sh scripts/check-placement.sh scripts/codex-skill-policy.sh .agents/skills/harness-parity/references/skill-delivery.md -->
# How skills load

A hidden skill sets `disable-model-invocation: true`, which keeps it out of the agent's skill list until a skill or the user names it. A command is a hidden skill that the user can also start by name. The idea comes from [pstack](https://github.com/cursor/plugins/tree/main/pstack). Claude Code, Amp, Codex and Antigravity each need their own way to load a hidden skill by name. Skills name a hidden skill as `[[skill:<name>]]`, without its plugin, because skill names are unique across plugins, and each plugin's session context says what that form means in the harness.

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

| | Claude Code | Amp | Codex | Antigravity |
| --- | --- | --- | --- | --- |
| Manifest, and where the plugin's name comes from | `.claude-plugin/plugin.json` | None: the name of the plugin's folder | `.codex-plugin/plugin.json` | `.antigravity-plugin/plugin.json` |
| Skills it registers | `skills/<name>/SKILL.md`, and each folder that the manifest lists under `"skills"` | Every skill, from the folders that `scripts/skills.sh` prints | Every `SKILL.md` under `skills/`, at any depth | `skills/<name>/SKILL.md`, and each folder that the manifest lists under `"skills"` |
| Session context loader | The SessionStart hook in `hooks/hooks.json`, which runs `scripts/session-context.sh` | `amp/index.ts`, which the `index.ts` at the plugin's root exports | The same hook in `hooks/hooks.json`, which Codex runs only after you trust it in `/hooks` | The root `hooks.json`, which runs `scripts/session-context.sh antigravity`, the same text as JSON |
| What the context says | `[[skill:<name>]]` means: read the `SKILL.md` in the folder named after the skill under `skills/`, never with the Skill tool, and give that path to a subagent that needs the skill | `[[skill:<name>]]` means: load it with the skill tool, though the skills list leaves it out | The same as Claude Code | The same as Claude Code |
| How a hidden skill stays out of the list | `disable-model-invocation: true` | The adapter registers it with `listed: false` | Codex ignores that field. `agents/openai.yaml` in the skill's folder sets `allow_implicit_invocation: false`, which `scripts/codex-skill-policy.sh` writes | `disable-model-invocation: true` |
| How a hidden skill loads | The agent reads its file. The Skill tool refuses a hidden skill and tells the agent not to do its work by other means, so a skill that named it as `plugin:name` would be skipped | Amp's skill tool loads it by its qualified name | The agent reads its file | The agent reads its file |
| How you start a command | `/<plugin>:<name>` | A `Use <name>` entry in the command palette | `$<plugin>:<name>` | `/<name>`, which Antigravity offers for every skill it registers, hidden ones too |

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
3. Its index skill, when the skill is hidden and is not a command, and the plugin has a `templates/<index>/SKILL.md`. A skill names its index skill with `index: <skill>` under `metadata:`, or, for a vendored skill, in its row of `vendor/index.tsv`.

A plugin that uses none of the three keeps every skill at `skills/<name>/`.

Claude Code and Antigravity register only `skills/<name>/SKILL.md` by themselves. List the folder of each nested command or nested listed skill under `"skills"` in `.claude-plugin/plugin.json`, and the same folders in `.antigravity-plugin/plugin.json`:

```json
{
  "skills": ["./skills/engineering/stop-digging"]
}
```

A nested hidden skill that is not a command needs no line, because the agent reads it by path. Amp and Codex find a nested skill without a list.

`scripts/check-placement.sh <plugin root>` fails when:

- Two skills share a name, or a skill is not in its owner's folder.
- An owner does not exist, or owners form a loop.
- An owner never names a skill in its folder as `<plugin>:<name>`, in its `SKILL.md` or its references.
- A nested command or listed skill is missing from `.claude-plugin/plugin.json`, or `plugin.json` lists a folder that holds no skill.
- `.antigravity-plugin/plugin.json` lists other folders under `"skills"` than `.claude-plugin/plugin.json`.
- A relative path in a Markdown file under `skills/` does not resolve from that file's folder.
- A relative link in `README.md` does not resolve from that file's folder, or its anchor names no heading of the Markdown file it points to.
- A destination in `vendor/sources.tsv` does not exist, or `vendor/owners.tsv` names a skill that does not exist. `vendor/sources.tsv` lists the files that `scripts/vendor-fetch.sh` copies from other repositories.

`scripts/codex-skill-policy.sh --check` is a separate check, which `scripts/check-sync.sh` runs: it fails when a hidden skill has no `agents/openai.yaml`, a listed skill keeps one, or one differs from what the script writes. Run the script without `--check` after changing a skill's visibility.
