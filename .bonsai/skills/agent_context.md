# Agent Context

## Purpose

Govern durable, agent-owned operational memory without making it routine startup context or confusing it with project truth, developer-owned guidance, execution state, or troubleshooting history.

This skill owns optional `agent_context.md` files at developer, repository, and project scopes. It replaces the Bonsai 1.x tooling-only seam; do not read, create, or maintain a `tooling.md` compatibility artifact.

## When to Load

Before choosing or executing a build, test, run, package, interpreter, toolchain, or other environment-sensitive command, load this skill and the applicable existing agent context.

Also load it when the current work requires an operational choice involving durable filesystem/environment behavior, source locations, code-map locations/selections, or when a qualifying operational discovery may need preservation.

Trigger prospectively. Do not first try the literal command or path from planning memory, and do not wait for an operation to fail before consulting applicable context.

Do not load agent context merely because a file exists or because implementation startup is occurring. Trigger it only when the current work reaches an operational facet it can govern.

Once triggered, keep relevant loaded context available for the session.

## Scope and Authority

Resolve relevant optional files from the identity supplied by `start.md`:

```text
$BONSAI_HOME/agent_context.md
<repository-home>/.bonsai/agent_context.md
<project-home>/agent_context.md
```

Read relevant layers broad to specific; read identical resolved paths once. For the same subject:

```text
developer-level -> repository-level -> project-level
```

More-specific context governs only while consistent with current evidence, approved project truth, human-owned developer context, and authorized scope. Agent context never overrides those authorities or grants authorization.

## Applying Existing Context

Applicable context governs concrete operational choices within those boundaries. Agent-owned execution memory may name an intended build, test, run, or inspection command, but applicable environment context may resolve literal syntax when the authorized operation and success condition remain unchanged.

Example: if planning memory says `python -m unittest -q` and applicable context establishes `python3`, run `python3 -m unittest -q`. This is operational resolution, not a phase-plan, roadmap, or final-truth change. Human-owned instructions intentionally requiring an exact literal command remain authoritative.

Using an existing correct rule is read-only and is not discovery. Do not rewrite, normalize, reorder, touch, or restate `agent_context.md` merely because it was loaded or applied. Maintain it only for newly learned, materially corrected, consolidated, or disproved qualifying operational truth.

## Qualification Rule

Preserve a learned fact only when all are substantially true:

- **Durable:** likely to persist across future sessions.
- **Reusable:** likely to prevent meaningful rediscovery.
- **Actionable:** changes how an agent should successfully inspect, build, test, run, navigate, or operate.
- **Sufficiently supported:** direct evidence supports a trustworthy current rule.
- **Operational:** concerns working behavior, not product intent, architecture, roadmap, or ordinary source behavior.

Store the useful current rule, not its discovery story. Exclude speculative causes, command history, unique temporary paths/process identifiers, and transient failures.

## Write Scope

Use the narrowest reusable scope:

- **developer:** useful across repositories, such as a stable cross-repository source location;
- **repository:** shared by Bonsai projects in one repository, such as its build invocation;
- **project:** useful only to the active project, such as selected external code maps.

Never store active-project selection; it is current-session identity, not durable operational memory.

## Code-Map Associations

Maintain the canonical `Useful code maps:` block at the selected scope:

- **Repository:** `<repository-home>/.bonsai/agent_context.md`, available without an active project.
- **Project:** `<project-home>/agent_context.md`, for the validated active project only.

`skills/code_maps.md` supplies the target scope, repository home, independently resolved active map store, map name, and operation. Accept explicit add/remove through **Manage Code Maps**, approved post-creation project association, or automatic repository Add after validated mapping of the current repository's source. Apply this procedure to all association writes.

Immediately before writing, re-read the target context and revalidate the applicable identities:

- repository target is the resolved repository's `.bonsai/agent_context.md`; project home is an established immediate child of `.bonsai/projects/` with readable `agent_plan.md` and `agent_state.md`;
- map name is one valid directory component. Add requires readable agent-owned `<active-map-store>/<map>/code_map.md`. Project Remove still requires a usable map. Repository Remove may remove a recorded name whose generated map is missing or unreadable;
- a same-named map workspace is never evidence of a usable generated map.

On invalid or ambiguous identity, unreadable context, or ambiguous canonical block, report the problem and leave context unchanged.

Modify only the selected context file, using at most one canonical block:

```text
Useful code maps:
- barcache
- tickerview
```

Preserve existing selection order and unrelated context. Append only absent names, remove only the selected name, and leave an already-correct file untouched. Remove the block if its last entry is removed. Remove the file only if otherwise empty. Verify the resulting selection and report update, no-op, or failure to the invoking workflow.

When map-guided navigation is relevant, read the applicable repository and active-project blocks. Use relevant names from both, deduplicate identical names, and apply any more-specific context to the task. Resolve named `<active-map-store>/<map>/code_map.md` entries directly without scanning the store. Report a needed but missing/unreadable entry and skip it. Apply source-alignment rules before relying on map claims.

Association maintenance changes only the selected context. It grants no permission to modify generated maps, workspace memory, project final truth, or session identity.

## Execution-State Boundary

Keep unresolved current blockers in `<project-home>/agent_state.md`. A separate durable lesson learned while investigating a blocker may also enter applicable `agent_context.md` if it passes the qualification rule.

Do not use agent context for requirements, architecture, roadmap decisions, phase/pass state, approval state, exact next step, dry-run state, or deferred observations.

## Developer-Context Boundary

`developer_context.md` is intentional human-owned guidance; `agent_context.md` is learned agent-owned operational memory.

- Do not copy discoveries into or silently edit developer context.
- Do not use agent context to override developer context.
- If direct evidence materially conflicts with developer context, surface the mismatch without reproducing sensitive values; the human decides whether human-owned guidance changes.
- A proven operational fact may still be maintained in agent context when it independently passes the qualification rule.

## Maintenance

The agent may create, update, consolidate, correct, or prune applicable `agent_context.md` without a separate human gate when maintaining qualifying operational truth. Do not write merely because context was loaded/applied; leave already-correct guidance unchanged.

When writing:

- create a file only for the first qualifying fact at that scope;
- organize by current concern, not chronology;
- replace stale entries rather than append contradictory history;
- consolidate duplicates; prune ambiguous or obsolete rules;
- keep wording concise, operational, and sufficiently explained to remain trustworthy;
- maintain `Useful code maps:` only through Code-Map Associations above;
- omit empty template sections;
- never store credentials, tokens, private keys, or other secrets.

If direct evidence contradicts an entry, use current evidence and correct/remove the stale entry. If it is no longer actionable or sufficiently supported, clarify when evidence permits; otherwise prune it.

## Authority Boundary

Agent-context maintenance does not authorize:

- software installation/uninstallation;
- machine, shell, user, or environment configuration changes;
- credential changes;
- project dependency or build-configuration changes outside approved scope;
- modification of developer-owned context or human-owned final truth;
- broadening the exact next step or implementation scope;
- acceptance of failed required checks.

Delegate such actions to the normal execution workflow and applicable human gate.

## Completion

Maintain qualifying context when learned or disproved; do not defer routine correction until handoff. Context maintenance alone has no final-truth impact.

After applying or maintaining context, return to the exact next step or invoking workflow/gate. Report unresolved blockers through execution state, not agent context.
