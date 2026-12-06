# Audit

`/flow <project id> --audit` runs the weekly [Audit](https://raw.githubusercontent.com/ttoss/ttoss/main/docs/website/docs/engineering/workflow/routines.md#standard-routines): why it exists is that page's; what it reads and writes is this one's. How a session's tokens are measured is [`token-audit`](../../token-audit/SKILL.md)'s; this page is what a Flow project's routine adds to it. Nobody reads the run while it works (GTF-U1), so it asks nothing and leaves its findings where a person will find them:

1. Record the run in section 0 with `agent: token-audit`, `authority` the standing decision. The last run under that agent (`list-agent-runs` with `project` and `agent`) starts the week it covers (GTF-U4).
2. Run `token-audit`'s steps 1 to 5 over the project's `Repos`, its routines and the week's sessions, reading `list-agent-runs` (`since` the last run, `group_by` `agent`, then `model`) before any transcript, and a transcript only for what it does not hold (baseline context, growth per call, the largest tool results): `group_by=model`, by `task`, `tag` or `upstream_of`, by `agent` for every run in one role (`flow tick`, `flow child`), and `since`/`until` either side of a change.
3. Each fix in the report becomes one task in the project, written down as the `Intake` says (by default `incubated`), tagged `token-audit`, with its evidence, saving and who decides (GTF-C1), unless an open task already proposes it (`list-tasks` with `query`). It changes nothing: not a routine's model, schedule or connectors, a rule or a skill.
4. The report, over the 7 days ending now against the 7 before.
   - **With `FLOW_API_KEY` in the environment**: from the repo's root, `node <this skill's directory>/scripts/check.mjs --root .` first, then `node <this skill's directory>/scripts/audit.mjs --root .`. It answers every arithmetic line of this step: spend by agent, the three costliest tasks (without the `flow tick` runs, which take every task they delegate and would repeat their whole cost on each), the runs on no task and those still open, then spend by what became of the runs' tasks and in total. Its lines go in the report unchanged, followed by one line per task filed, by `url`. Never print, echo or log the key.
   - **Without it**, by hand, the same reads one week earlier for the week before:
     1. `list-agent-runs` with `project`, `since` and `until`, `group_by: agent`, `group_by: task` and `limit: 0`.
     2. For the costliest tasks, the `group_by: task` answer and the same with `agent: flow tick`, each saved to its own file exactly as the tool returned it, then `node <this skill's directory>/scripts/audit.mjs tasks --all <file> --ticks <file>`.
     3. `list-agent-runs` with `linked=false`, and with `lingering=true`.
     4. For spend by outcome, `node <this skill's directory>/scripts/health.mjs windows <now, ISO 8601>`, then `list-agent-runs` with `group_by: outcome` and `limit: 0` for each window, each answer saved to its own file exactly as the tool returned it, and `node <this skill's directory>/scripts/health.mjs spend --runs-this <file> --runs-before <file>`.

   `node` or the script missing, or a read failing, leaves those lines out with one line saying why.

   The report is the run's final message, which the runtime delivers to the routine's owner. Before it, the `Runtime`'s acts on every run, then close the run.

The flow's health, what feeds and drains the graph, and the standing rules a person's repeated answers propose are the [Health](health.md)'s, at the start of the week.
