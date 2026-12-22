<!-- covers: opencode/ scripts/install-adapter.sh scripts/check-overrides.sh scripts/check-placement.sh scripts/check-sync.sh scripts/check-subjects.sh scripts/link-repository-skills.sh scripts/session-context.sh scripts/create-layer-plugin.sh skills/create-layer-plugin/SKILL.md .agents/skills/override-skills/SKILL.md .agents/skills/harness-parity/references/vendoring.md -->
# Building on chrisfls-stack

A layer plugin is a plugin that depends on chrisfls-stack. It can use chrisfls-stack's skills, add its own, and override skills of chrisfls-stack.

| To | You need |
| --- | --- |
| Make all of this in one step | [The command](#create-a-layer-plugin) |
| Build on another layer plugin | [Layers](#build-on-another-layer-plugin) |
| Name chrisfls-stack's skills from your own listed skills | [The dependency](#depend-on-chrisfls-stack) |
| Have hidden skills, load in Amp, or add session context | [The adapter](#install-the-adapter) |
| Load in Codex or Antigravity | [Manifests of your own](#codex-and-antigravity) |
| Load in OpenCode | [Config entries](#opencode) |
| Change what a skill of chrisfls-stack says | [An override](#override-a-skill) |

A layer plugin named `team-stack`, with the adapter and one skill, looks like this:

```
team-stack/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── amp/
│   └── index.ts              copied by install-adapter.sh
├── hooks/
│   └── hooks.json            copied
├── scripts/
│   ├── session-context.sh    copied
│   └── skills.sh             copied
├── skills/
│   └── team-voice/
│       └── SKILL.md
├── vendor/
│   └── chrisfls-stack/          the submodule
└── index.ts                  copied
```

## Create a layer plugin

The `create-layer-plugin` command makes a layer plugin in any harness. It runs `scripts/create-layer-plugin.sh <folder> <base Git URL>`, which you can also run from a clone of chrisfls-stack. The base is chrisfls-stack, `https://github.com/chrisfls/chrisfls-stack.git`, or another layer plugin.

The script writes what the sections below describe, and stages it without committing:

- the base as a submodule at `vendor/<base>`, where `<base>` is the last part of its URL;
- `.claude-plugin/plugin.json`, which depends on the base, and `.claude-plugin/marketplace.json`;
- `.codex-plugin/plugin.json`, `.antigravity-plugin/plugin.json` and the root `hooks.json`;
- the adapter, and links to the repository skills of every layer below;
- an index skill's template, `templates/<index>/SKILL.md`, which `skill-index.sh` writes into `skills/` once a skill joins it with `metadata: index: <index>`;
- an `AGENTS.md` that imports the base's, and a repository skill, `commit-<name>`, that commits a change in the innermost repository first.

The layer plugin takes its folder's name, because Amp names a plugin after its folder. `--index <name>` names the index skill, and `--description <text>` the layer plugin's description.

> [!NOTE]
> If the base vendors a chrisfls-stack older than the script, `check-sync.sh` reports that no skill joins the new index, until the first one does.

## Depend on chrisfls-stack

In Claude Code, name the dependency in `.claude-plugin/plugin.json`, as the plugin's name, `@`, then its marketplace's name:

```json
{
  "name": "team-stack",
  "dependencies": ["chrisfls-stack@chrisfls-stack"]
}
```

A dependency on a plugin of another marketplace also needs a line in `.claude-plugin/marketplace.json`:

```json
{
  "name": "team-stack",
  "allowCrossMarketplaceDependenciesOn": ["chrisfls-stack"],
  "plugins": [{ "name": "team-stack", "source": "./" }]
}
```

Amp has no dependencies. Install both plugins there, each as the [README's Amp steps](https://github.com/chrisfls/chrisfls-stack#amp) say for chrisfls-stack.

## Add your own skills

- Put each skill in `skills/<name>/SKILL.md`, with `name: <name>` in its frontmatter.
- Give each skill the narrowest visibility that lets it be found: hidden, with `disable-model-invocation: true` and `user-invocable: false`; a command, with only `disable-model-invocation: true`, which the user starts by name; or listed, with only `user-invocable: false`, which the agent finds from the skill list. A listed skill costs context in every session, so keep them few.
- Give every skill with `user-invocable: false` the field `disable-slash-command: true` too. Antigravity ignores the first and reads the second, and `check-placement.sh` fails when a skill has one without the other.
- In skill text, name a listed skill of chrisfls-stack by its qualified name, such as `chrisfls-stack:engineering`, and a hidden skill or a command as `[[skill:<name>]]`, without its plugin. Claude Code's Skill tool refuses a hidden skill, so a qualified name for one would be skipped. [How skills load](How-skills-load) says what the session context makes of each form.
- Give each skill a name that no skill of chrisfls-stack, or of any other plugin, has, because a shared name can hide one of the two.
- A hidden skill or a command needs the adapter to load.
- To group a skill under another in the catalog, follow [Where a skill's folder goes](How-skills-load#where-a-skills-folder-goes).

## Install the adapter

The adapter is the five files that load a plugin's skills in Claude Code and Amp. Without it, Claude Code still loads the layer plugin's listed skills, but its agent cannot load the hidden ones, and Amp has no `index.ts` to load the layer plugin from.

> [!WARNING]
> Each run of `install-adapter.sh` overwrites the five files. Keep your own hooks in another file, and name it under `"hooks"` in `plugin.json`.

1. Add chrisfls-stack as a submodule: `git submodule add https://github.com/chrisfls/chrisfls-stack.git vendor/chrisfls-stack`.
2. Copy the adapter: `vendor/chrisfls-stack/scripts/install-adapter.sh .`.
3. Commit the five files it copied.
4. After each update of the submodule, run step 2 again, and commit what changed.

The script copies `index.ts`, `amp/index.ts`, `hooks/hooks.json`, `scripts/skills.sh` and `scripts/session-context.sh`.

- The copies call nothing in the submodule, so someone who installs the layer plugin does not need it.
- `install-adapter.sh --check .` changes nothing. It names each missing or stale copy and exits 1.

> [!IMPORTANT]
> Claude Code takes the layer plugin's name from `plugin.json`, and Amp from the name of its folder. Keep the two the same.

[How skills load](How-skills-load) says what each file does.

### Codex and Antigravity

`install-adapter.sh` copies nothing that Codex or Antigravity reads, except the hook that Codex shares with Claude Code. A layer plugin loads in either harness only with files of its own:

- Codex needs a `.codex-plugin/plugin.json`. Run `vendor/chrisfls-stack/scripts/codex-skill-policy.sh .` after changing which of the layer plugin's skills are hidden, because Codex ignores `disable-model-invocation`.
- Antigravity needs a `.antigravity-plugin/plugin.json` with no `"skills"` list, and a root `hooks.json` that runs `scripts/session-context.sh antigravity`.

> [!WARNING]
> Layer plugins were checked in Codex only up to the prompt, which lists their skills, and no session ran their hooks. In Antigravity they were checked only up to the install, and no session ran.

### OpenCode

OpenCode 2 reads no manifest. A user clones the layer plugin and adds its `skills/` folder under `"skills"`, and its `session-context.md`, when it has one, under `"instructions"`, in `opencode.jsonc`. The note for hidden skills in chrisfls-stack's `opencode/hidden-skills.md` covers hidden skills of every plugin, so a layer plugin needs no note of its own.

> [!WARNING]
> Layer plugins were not checked in OpenCode.

## Build on another layer plugin

A layer plugin can build on another layer plugin, such as a team's on a company's. Each layer is a Git repository that vendors the layer below it, so chrisfls-stack sits at `vendor/<base>/vendor/chrisfls-stack`, and its scripts run from there.

- Claude Code installs a dependency's own dependencies, so `plugin.json` names only the base.
- Claude Code reads `allowCrossMarketplaceDependenciesOn` only from the marketplace of the plugin being installed, so list the marketplace of every layer below:

  ```json
  {
    "name": "team-b",
    "allowCrossMarketplaceDependenciesOn": ["team-a", "chrisfls-stack"],
    "plugins": [{ "name": "team-b", "source": "./" }]
  }
  ```

- A user adds the marketplace of every layer, then installs the top one. Claude Code refuses a dependency from a marketplace the user has not added.
- Amp, Codex, Antigravity and OpenCode have no dependencies, so a user installs every layer.
- `link-repository-skills.sh . vendor/<base>` links the repository skills of every layer below, and the layer plugin's `AGENTS.md` imports the base's, which imports the layer below it in turn.
- A change to a lower layer is committed and pushed there first, then the layer plugin commits the new submodule pointer.

## Share the repository's rules

The agents that work on the layer plugin can follow chrisfls-stack's rules for developing a repository. Import its `AGENTS.md` from the layer plugin's own, and run `vendor/chrisfls-stack/scripts/link-repository-skills.sh . vendor/chrisfls-stack` to link its repository skills into the layer plugin's `.agents/skills/` and `.claude/skills/`, because neither Amp nor Claude Code reliably finds skills inside a submodule. Run it again after each update of the submodule. `link-repository-skills.sh --check` reports missing or broken links.

## Override a skill

An override is a skill of your layer plugin that an agent follows in place of a skill of chrisfls-stack. It names that skill, and lists what differs. Override a whole skill, never part of one.

```markdown
---
name: team-voice
description: Use when writing text that people other than the user will read, such as a commit message or a pull request.
metadata:
  overrides: chrisfls-stack:know-your-audience
---

# Team voice

Follow [[skill:know-your-audience]], with these differences.

- Write a commit subject as the ticket's id, a colon, then a summary.
```

> [!IMPORTANT]
> Nothing redirects the name `chrisfls-stack:know-your-audience` to the override. An agent that loads that name gets the original.

- The agent finds the override as it finds any skill. Give it a description that fits the same situation, or name it in a listed skill or in the [session context](#add-session-context).
- Nothing picks between two layer plugins that override the same skill. The agent loads each one whose description fits.
- Indent `overrides:` by two spaces under `metadata:`, and start a line of the body with "Follow [[skill:<skill>]], with" for a hidden skill, or "Follow `<plugin>:<skill>`, with" for a listed one. `check-overrides.sh` matches that text.
- To change only one part of a skill, ask for that part to become a skill of its own in chrisfls-stack, owned by the skill it came from, then override the new skill.
- Name an override for what it changes, such as `team-voice`. When no short name says what changes, use the overridden skill's name with a prefix of your own.

## Add session context

Put a `session-context.md` at the layer plugin's root for instructions that every session needs, such as a mode that starts on. Claude Code's hook prints the file at the start of each session, and Codex runs the same hook. The Amp adapter adds it to the first message of each thread, unless Amp's user-level `~/.config/amp/AGENTS.md` already holds the same text.

Every session pays for each line of it, so keep it to a few lines. Put anything that only some tasks need in a skill.

## Check the layer plugin

Run these from the layer plugin's root before each commit. Each prints one line per problem and exits 1, or prints nothing and exits 0.

```sh
vendor/chrisfls-stack/scripts/install-adapter.sh --check .
vendor/chrisfls-stack/scripts/check-overrides.sh .
vendor/chrisfls-stack/scripts/check-placement.sh .
claude plugin validate .
```

| Check | Fails when |
| --- | --- |
| `install-adapter.sh --check` | A copy of the adapter is missing or stale. |
| `check-overrides.sh` | A skill follows another plugin's skill without declaring it, or declares a skill that does not exist. |
| `check-placement.sh` | A skill's folder, a link or a manifest is wrong, as [How skills load](How-skills-load#where-a-skills-folder-goes) lists. |

`check-overrides.sh` finds chrisfls-stack by the `.claude-plugin/plugin.json` of any plugin under the folder it searches, which is the layer plugin's root, so it finds the submodule. When chrisfls-stack is elsewhere, pass the folder to search as a second argument.

> [!TIP]
> `vendor/chrisfls-stack/scripts/check-sync.sh --fetch .` runs these checks on the layer plugin and on each submodule, with the skill index, size, frontmatter, README catalog, Codex policy, context cost and skill test checks. The skill test check covers every commit of the current branch since the default branch, pushed or not, and only the unpushed commits on the default branch itself. It also reports work that is uncommitted, unpushed or not pulled, and a commit subject or pull request title that starts with a Conventional Commits type, such as `feat(scope):`, instead of a plain sentence.
