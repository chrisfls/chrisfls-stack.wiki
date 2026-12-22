<!-- covers: scripts/check-context-cost.sh scripts/session-context.sh session-context.md hooks/hooks.json opencode/ -->
# Context cost

Hidden skills stay out of the agent's skill list, so you pay only for the listed skills and the note that tells the agent how to load the rest. `scripts/skills.sh` prints which skills are listed.

| Part | Claude Code | Amp | Codex, Antigravity and OpenCode |
| --- | --- | --- | --- |
| Skill list | about 550 tokens | not measured | not measured |
| Note and bootstrap from the SessionStart hook | about 400 tokens | not measured | not measured |
| Total per session | about 950 tokens | not measured | not measured |

Codex and Antigravity get the same note as Claude Code, so expect a similar cost there. OpenCode lists the same eight skills, and its note is shorter.

> [!NOTE]
> `claude plugin details` estimates more, because it also counts the hidden skills.

## Budget

The plugin's budget is 1,000 input tokens per Claude Code session, which `README.md` records on a line `<!-- context-budget: <tokens> tokens -->`. Before a change lists another skill, check that the total stays within it. When it would not, hide a listed skill or shorten a description. Raise the budget only when the maintainer agrees.

## Measure it

These runs load only the plugin from your checkout, so they leave your other plugins and sessions as they are.

1. Open an empty folder.
2. Print the session's input tokens without the plugin:

   ```sh
   claude -p "Reply with OK." --output-format json --setting-sources project --strict-mcp-config \
     | jq '.usage | .input_tokens + .cache_creation_input_tokens + .cache_read_input_tokens'
   ```

3. Run step 2 again with `--plugin-dir <path to your checkout>` added. The difference between the two numbers is the plugin's cost.

> [!TIP]
> To measure the skill list without the note, add `--settings '{"disableAllHooks": true}'` to both runs.

The figures above come from Claude Code 2.1.340 on 2026-12-21. The note names the plugin's folder, so a longer install path costs a few more tokens: the figures allow for the usual install path, about 70 characters long.

## Keep it true

`scripts/check-context-cost.sh` counts the characters of the listed skills' frontmatter, the session note and `hooks/hooks.json`, and `scripts/check-sync.sh` fails when that count moves by more than 100 from the one the README records next to its figure.

After measuring, run `scripts/check-context-cost.sh --approve <tokens>` to record the new figure in the README, so the check passes, and update this page's table, Claude Code version and date. It refuses a figure above the budget.
