---
schema_version: 1
key: PER-421
status: developed
current_node: dev
track: standard
involved_repos:
- ship
depends_on: []
owner: pavc
lease_until: '2026-12-24T14:01:49.081141+00:00'
revision: 24
hub_sha: null
ticket_hash: 33456778207dd0ff
jira_hash: 33456778207dd0ff
tpm_approved: true
specs_locked: true
skills_lock:
  bmad: 1cbcfa272fe65787c06a1fa164a901f46117cca7
stories:
- 01-ship
child_ticket_keys: []
critic_iterations: 0
dev_retries: 0
pr_revision_rounds: 0
gate_rounds: {}
pr_ids:
  hub_plan: '5'
  hub_arch: '6'
  hub: '6'
waiting_for: human_pr
pending_merge_gate: null
tokens_in: 8975
tokens_out: 7897
cost_anthropic_usd: 0.225768
cursor_tokens_in: 63775
cursor_tokens_out: 13139
cursor_cache_read_tokens: 902016
cursor_cache_write_tokens: 0
cost_cursor_usd: 0.657392
history:
- node: triage
  note: repo graph picked ship
  at: '2026-12-22T13:53:58.100056+00:00'
- node: intake
  note: snapshot written
  at: '2026-12-22T13:53:58.102504+00:00'
- node: triage
  note: llm classifier; repos from repo graph
  at: '2026-12-22T13:53:59.474364+00:00'
- node: planner
  note: v1 source=llm loops=['quick_fix', 'delivery', 'pr_fix_minor', 'pr_fix_moderate']
    steps=['analyst'] skipped=['tpm_gate', 'architect', 'scrum_master', 'designer',
    'test_architect', 'critic']
  at: '2026-12-22T13:54:10.340663+00:00'
- node: plan_review
  note: awaiting human hub PR approval (plan)
  at: '2026-12-22T13:54:21.764397+00:00'
- node: plan_review
  note: approved via hub PR (reconcile)
  at: '2026-12-22T13:57:32.948875+00:00'
- node: plan_review
  note: "forge unlocked plan_review \u2192 resume"
  at: '2026-12-22T13:57:32.964231+00:00'
- node: analyst
  note: wrote requirements.md
  at: '2026-12-22T13:58:17.769953+00:00'
- node: analyst
  note: quick inline story
  at: '2026-12-22T13:58:45.229609+00:00'
- node: architect_gate
  note: awaiting human hub PR approval
  at: '2026-12-22T13:58:54.172784+00:00'
- node: architect_gate
  note: approved via hub PR (reconcile)
  at: '2026-12-22T14:01:49.057488+00:00'
- node: architect_gate
  note: "forge unlocked architect_review \u2192 resume"
  at: '2026-12-22T14:01:49.081191+00:00'
- node: dev
  note: no breakdown.md (inline story); no sub-issues to create
  at: '2026-12-22T14:02:11.743987+00:00'
- node: dev
  note: starting
  at: '2026-12-22T14:02:11.744119+00:00'
- node: dev
  note: 'not checked before PR, commands empty in project.yaml: repos.ship.commands.test,
    repos.ship.commands.lint'
  at: '2026-12-22T14:02:11.744171+00:00'
- node: dev
  note: done 01-ship
  at: '2026-12-22T14:07:08.325885+00:00'
- node: dev
  note: 'human_mode: code ready, PR deferred'
  at: '2026-12-22T14:07:14.917615+00:00'
---

# Feature state

See frontmatter for machine-readable fields.
