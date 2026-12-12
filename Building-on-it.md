# Building on chrisfls-stack

An add-on is a plugin that depends on chrisfls-stack. It can use chrisfls-stack's skills, add its own, and override skills of chrisfls-stack.

| To | You need |
| --- | --- |
| Name chrisfls-stack's skills from your own listed skills | [The dependency](#depend-on-chrisfls-stack) |
| Have hidden skills, load in Amp, or add session context | [The adapter](#install-the-adapter) |
| Change what a skill of chrisfls-stack says | [An override](#override-a-skill) |

An add-on named `team-stack`, with the adapter and one skill, looks like this:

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
- Refer to a skill of chrisfls-stack by its qualified name, such as `chrisfls-stack:ship-task`.
- Give each skill a name that no skill of chrisfls-stack has, because a shared name can hide one of the two.
- A skill with `disable-model-invocation: true` is hidden, and needs the adapter to load.
- A skill is a command unless it sets `user-invocable: false`.
- To nest a skill in the folder of another, follow [Where a skill's folder goes](How-skills-load#where-a-skills-folder-goes).

## Install the adapter

The adapter is the five files that load a plugin's skills in both harnesses. Without it, Claude Code still loads the add-on's listed skills, but its agent cannot load the hidden ones, and Amp has no `index.ts` to load the add-on from.

> [!WARNING]
> Each run of `install-adapter.sh` overwrites the five files. Keep your own hooks in another file, and name it under `"hooks"` in `plugin.json`.

1. Add chrisfls-stack as a submodule: `git submodule add https://github.com/chrisfls/chrisfls-stack.git vendor/chrisfls-stack`.
2. Copy the adapter: `vendor/chrisfls-stack/scripts/install-adapter.sh .`.
3. Commit the five files it copied.
4. After each update of the submodule, run step 2 again, and commit what changed.

The script copies `index.ts`, `amp/index.ts`, `hooks/hooks.json`, `scripts/skills.sh` and `scripts/session-context.sh`.

- The copies call nothing in the submodule, so someone who installs the add-on does not need it.
- `install-adapter.sh --check .` changes nothing. It names each missing or stale copy and exits 1.

> [!IMPORTANT]
> Claude Code takes the add-on's name from `plugin.json`, and Amp from the name of its folder. Keep the two the same.

[How skills load](How-skills-load) says what each file does.

## Override a skill

An override is a skill of your add-on that an agent follows in place of a skill of chrisfls-stack. It names that skill, and lists what differs.

```markdown
---
name: team-voice
description: Use when writing text that people other than the user will read, such as a commit message or a pull request.
metadata:
  overrides: chrisfls-stack:know-your-audience
---

# Team voice

Follow `chrisfls-stack:know-your-audience`, with these differences.

- Write a commit subject as the ticket's id, a colon, then a summary.
```

> [!IMPORTANT]
> Nothing redirects the name `chrisfls-stack:know-your-audience` to the override. An agent that loads that name gets the original.

- The agent finds the override as it finds any skill. Give it a description that fits the same situation, or name it in a listed skill or in the [session context](#add-session-context).
- Nothing picks between two add-ons that override the same skill. The agent loads each one whose description fits.
- Indent `overrides:` by two spaces under `metadata:`, and start a line of the body with "Follow `<plugin>:<skill>`, with". `check-overrides.sh` matches that text.
- Override a whole skill. To change only one part, ask for that part to become a skill of its own in chrisfls-stack, then override the new skill.
- Name an override for what it changes, such as `team-voice`.

## Add session context

Put a `session-context.md` at the add-on's root for instructions that every session needs, such as a mode that starts on. Claude Code's hook prints the file at the start of each session, and the Amp adapter adds it to the first message of each thread.

Every session pays for each line of it, so keep it to a few lines. Put anything that only some tasks need in a skill.

## Check the add-on

Run these from the add-on's root before each commit. Each prints one line per problem and exits 1, or prints nothing and exits 0.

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
| `check-placement.sh` | A skill's folder or a link is wrong, as [How skills load](How-skills-load#where-a-skills-folder-goes) lists. |

`check-overrides.sh` finds chrisfls-stack by the `.claude-plugin/plugin.json` in the submodule. When chrisfls-stack is elsewhere, pass its folder as a second argument.

> [!TIP]
> `vendor/chrisfls-stack/scripts/check-sync.sh --fetch .` runs the override and placement checks on the add-on and on each submodule, with the skill size and frontmatter checks. It also reports work that is uncommitted, unpushed or not pulled.
