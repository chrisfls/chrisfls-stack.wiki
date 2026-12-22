<!-- covers: opencode/ hooks/ hooks.json index.ts amp/ scripts/session-context.sh scripts/skills.sh scripts/check-placement.sh scripts/codex-skill-policy.sh .agents/skills/harness-parity/references/skill-delivery.md -->
# How skills load

A hidden skill sets `disable-model-invocation: true`, which keeps it out of the agent's skill list until a skill or the user names it. A command is a hidden skill that the user can also start by name. The idea comes from [pstack](https://github.com/cursor/plugins/tree/main/pstack). Claude Code, Amp, Codex, Antigravity and OpenCode each need their own way to load a hidden skill by name. Skills name a hidden skill as `[[skill:<name>]]`, without its plugin, because skill names are unique across plugins, and each plugin's session context says what that form means in the harness.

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

| | Claude Code | Amp | Codex | Antigravity | OpenCode 2 |
| --- | --- | --- | --- | --- | --- |
| Manifest, and where the plugin's name comes from | `.claude-plugin/plugin.json` | None: the name of the plugin's folder | `.codex-plugin/plugin.json` | `.antigravity-plugin/plugin.json` | None: your `opencode.jsonc` |
| Skills it registers | `skills/<name>/SKILL.md` | Every skill, from the folders that `scripts/skills.sh` prints | Every `SKILL.md` under `skills/` | `skills/<name>/SKILL.md` | `skills/<name>/SKILL.md`, from the folder you list under `"skills"` |
| Session context loader | The SessionStart hook in `hooks/hooks.json`, which runs `scripts/session-context.sh` | `amp/index.ts`, which the `index.ts` at the plugin's root exports | The same hook in `hooks/hooks.json`, which Codex runs only after you trust it in `/hooks` | The root `hooks.json`, which runs `scripts/session-context.sh antigravity`, the same text as JSON | The two files you list under `"instructions"`: `opencode/hidden-skills.md` and `session-context.md` |
| What the context says | `[[skill:<name>]]` means: read the `SKILL.md` in the folder named after the skill under `skills/`, never with the Skill tool, and give that path to a subagent that needs the skill | `[[skill:<name>]]` means: load it with the skill tool, though the skills list leaves it out | The same as Claude Code | The same as Claude Code | `[[skill:<name>]]` means: load it with the skill tool by its ID, though the skills list leaves it out |
| How a hidden skill stays out of the list | `disable-model-invocation: true` | The adapter registers it with `listed: false` | Codex ignores that field. `agents/openai.yaml` in the skill's folder sets `allow_implicit_invocation: false`, which `scripts/codex-skill-policy.sh` writes | `disable-model-invocation: true` | `disable-model-invocation: true`, which OpenCode 1 ignores |
| How a hidden skill loads | The agent reads its file. The Skill tool refuses a hidden skill and tells the agent not to do its work by other means, so a skill that named it as `plugin:name` would be skipped | Amp's skill tool loads it by its qualified name | The agent reads its file | The agent reads its file | OpenCode's skill tool loads it by its ID |
| How you start a command | `/<plugin>:<name>` | A `Use <name>` entry in the command palette | `$<plugin>:<name>` | `/<name>`, for each skill without `disable-slash-command: true`, which every skill with `user-invocable: false` sets | `@<name>` in a prompt |

> [!NOTE]
> Reading a file outside the session's folder needs permission, and an installed plugin is outside it. Claude Code asks for the permission unless the permission mode or the settings allow the read. `claude -p` refuses the read without `--add-dir <plugin folder>`.

## Where a skill's folder goes

Every skill lives in `skills/<name>/`, so its path follows from its name, and every harness registers it without a list in the manifest. Only the sections of the `README.md` catalog group the skills.

A skill can have a parent, which is another skill of the same plugin that runs it or routes to it. The catalog lists the skill in its parent's section. A skill's parent is the first of these that applies:

1. The skill that `owner: <skill>` names, under `metadata:` in its frontmatter.
2. For a vendored skill, whose file must stay as its source has it, the parent in its row of `vendor/owners.tsv`: the skill, a tab, its parent.
3. Its index skill, when the skill is hidden and is not a command, and the plugin has a `templates/<index>/SKILL.md`. A skill names its index skill with `index: <skill>` under `metadata:`, or, for a vendored skill, in its row of `vendor/index.tsv`.

`scripts/check-placement.sh <plugin root>` fails when:

- Two skills share a name, or a skill is not in `skills/<name>/`.
- A parent does not exist.
- A parent never names a skill it groups as `[[skill:<name>]]` or `<plugin>:<name>`, in its `SKILL.md` or its references.
- `.claude-plugin/plugin.json` or `.antigravity-plugin/plugin.json` lists skill folders under `"skills"`.
- `.claude-plugin/plugin.json` or `.claude-plugin/marketplace.json` sets `"version"`. Claude Code updates a plugin only when its version changes, and without one it takes the commit SHA, so each commit is a new version.
- A relative path in a Markdown file under `skills/` does not resolve from that file's folder.
- A relative link in `README.md` does not resolve from that file's folder, or its anchor names no heading of the Markdown file it points to.
- A destination in `vendor/sources.tsv` does not exist, or `vendor/owners.tsv` names a skill that does not exist. `vendor/sources.tsv` lists the files that `scripts/vendor-fetch.sh` copies from other repositories.

`scripts/codex-skill-policy.sh --check` is a separate check, which `scripts/check-sync.sh` runs: it fails when a hidden skill has no `agents/openai.yaml`, a listed skill keeps one, or one differs from what the script writes. Run the script without `--check` after changing a skill's visibility.
