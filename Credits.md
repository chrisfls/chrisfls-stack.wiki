<!-- covers: vendor/sources.tsv scripts/vendor-fetch.sh skills/how/LICENSE skills/teach/LICENSE skills/restate/LICENSE skills/recap/LICENSE skills/correct/LICENSE skills/hard-unslop/unslop/LICENSE skills/engineering/why/LICENSE skills/engineering/benchmarking/LICENSE skills/engineering/blast-radius/LICENSE skills/engineering/testing/LICENSE -->
# Credits

These skills come from [pstack](https://github.com/cursor/plugins/tree/main/pstack), which is MIT licensed. Each keeps a copy of pstack's license in its `LICENSE` file.

| Skill | pstack skill | How |
| --- | --- | --- |
| `unslop` | `unslop` | copied unchanged |
| `why` | `why` | copied unchanged |
| `how` | `how` | adapted: shorter description and steps, and its subagent call goes through the `harnesses` skill |
| `teach` | `teach` | adapted: shorter description and steps, other skills named as `[[skill:<name>]]`, and its diagram rules moved to a reference file |
| `restate` | `in-your-own-words` | rewritten |
| `benchmarking` | `benchmark-checklist` | rewritten |
| `blast-radius` | `blast-radius` | rewritten |
| `recap` | `ketchup` | rewritten |
| `correct` | `correct` | rewritten |
| `testing` | `principle-test-behavior-not-implementation` | rewritten |

`vendor/sources.tsv` lists the files copied from pstack, each at a pinned commit of [cursor/plugins](https://github.com/cursor/plugins): the two skills copied unchanged, and the license of each skill above. `scripts/vendor-fetch.sh` copies them again.
