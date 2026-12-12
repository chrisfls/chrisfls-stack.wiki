# Context cost

Hidden skills stay out of the agent's skill list, so you pay only for the listed skills and the note that tells the agent how to load the rest. `scripts/skills.sh` prints which skills are listed.

| Part | Claude Code | Amp |
| --- | --- | --- |
| Skill list | about 350 tokens | not measured |
| Note and bootstrap from the SessionStart hook | about 220 tokens | not measured |
| Total per session | about 575 tokens | not measured |

> [!NOTE]
> `claude plugin details` estimates more, because it also counts the hidden skills.

## Measure it

1. Disable every other plugin, and open an empty folder.
2. Print the session's input tokens:

   ```sh
   claude -p "Reply with OK." --output-format json \
     | jq '.usage | .input_tokens + .cache_creation_input_tokens + .cache_read_input_tokens'
   ```

3. Disable the plugin: `claude plugin disable chrisfls-stack@chrisfls-stack`.
4. Run step 2 again. The difference between the two numbers is the plugin's cost.
5. Enable the plugin again: `claude plugin enable chrisfls-stack@chrisfls-stack`.

> [!TIP]
> To measure the skill list without the note, add `--settings '{"disableAllHooks": true}'` to both runs.

The figures above come from Claude Code 2.1.337 on 2026-12-12, with the plugin installed from a local folder. The note names the plugin's folder, so a longer install path costs a few more tokens.
