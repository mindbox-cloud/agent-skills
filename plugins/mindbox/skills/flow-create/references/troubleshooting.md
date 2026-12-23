# If something goes wrong

One row per situation, each pointing at the rule that covers it.

- [When a documented recovery outranks this file](#when-a-documented-recovery-outranks-this-file)
- [Getting started: session, wiki, draft](#getting-started-session-wiki-draft)
- [Writes](#writes)
- [Entities](#entities)
- [Verifying a save](#verifying-a-save)
- [Validation](#validation)
- [Filters and delegation](#filters-and-delegation)
- [Out of scope requests](#out-of-scope-requests)

## When a documented recovery outranks this file

`SKILL.md` step 5 states the precedence: where the symptom matches one in the `flows` domain's
known-issues sub-folder, the recovery written there **replaces the per-save retry budget and every
generic ladder** — here and in `SKILL.md` — for as long as it runs, and it decides the order of what
you try next. **It does not decide when the session stops.** Four limits keep it from swallowing
everything else. Read them before you follow a recovery.

- **A recovery is spent once you have run its steps.** Matching the same one again is not running it,
  it is improvising, so the budget governs from there — in step 6 that means going on to route 2
  rather than round the same recovery again.
- **The precedence is over the per-save budget only, never over the session budget.** CRITICAL 6
  counts every save that did not move you forward, a recovery's calls included, and nothing
  suspends it. A recovery cannot license an unbounded run of calls; where its own steps outlast the
  session budget, the budget stops you and the rest is reported, not attempted.
- **A recovery whose step is an unbounded search is not run at all.** Where a documented recovery
  says to harvest a value by paging a catalogue, or by reading flow after flow until one carries it,
  **that step is not taken**: the value is declared unfillable and ranked in the hand-over instead
  (`SKILL.md` step 2). The rest of that recovery still applies where it does not depend on the sweep.
- **A recovery never overrides a `## CRITICAL` rule:** satisfy its intent the rule's way — change the
  member in place rather than replacing what holds it (CRITICAL 3), and preview the save (CRITICAL 4).

## Getting started: session, wiki, draft

| Situation | What to do |
|---|---|
| A capability you need is not in this session — the project's flow tools, a flow-creating tool, a folder-creating tool | Stop and report a **missing capability** in plain words, naming the tools you do have. Do not substitute another tool, do not build into an unrelated flow, and **do not hand the user a step to perform** (CRITICAL 6). |
| The `wiki` tool answers nothing for a domain, or you cannot see one in the session | **A schema is not the check — make the call, naming the domain.** With genuinely no `wiki` tool you have no reference, which is the stop in `SKILL.md` → `## Where to look`: report the missing capability, and never proceed from memory of field names. |
| The create (`flow_manage`, `action: "create"`) errors, or its answer never arrives | Stop and report it as a tool failure, naming the call and the error. Before any retry, check whether the flow now exists — a repeat under the same name is refused, which is what makes that check cheap. Do not build into a flow you were not given. |
| The user wants a flow that **does not exist yet** | Create it (step 1b) — ask the batch first: the folder, the brand and the name are settled at creation. |
| The flow exists, but its versions are all **running or paused** — no draft | Not a missing capability: the first applied save creates the draft from the version `editBase` names (step 1b (iii)) — `references/creation.md` → *A draft for a flow that has none*. |
| A save answers `outcome: accepted` — **the draft is still being copied** | Nothing of yours was written yet. Read the flow after other work until the draft is editable, then read the touched blocks in the draft, rebuild the change against that read and dry-run it on its `editBase`, then save — `references/creation.md` → *A draft for a flow that has none*. A bounded number of reads, then report. |
| A save says the **new draft came out different** from the version you read | Nothing of yours was written into it, and the draft exists now. Read the flow again and build from the draft's own read. |
| The user names **no folder** with the mailings the flow will send | `references/creation.md` → *Asking about the folder* — including creating one with `folder_create`, and the branch where no folder-creating tool is in the session. |
| **A create is refused** — the name is in use, or it names the folder or the brand, or permission is denied, or the message is opaque | A refusal applied nothing. One row per refusal in `references/creation.md` → *When a create is refused*. |

## Writes

| Situation | What to do |
|---|---|
| A save is refused as not editable for this version | Only some statuses accept writes: read the flow with `flow_query` for the current `editBase` and save on that — where no draft exists, the save creates one (step 1b (iii)). If it is still refused, say the change could not be applied to this version, and stop. |
| A save is refused because **the flow changed since you read it** | Nothing was applied, **and the `editBase` you hold is stale**; the refusal hands back the fresh one, or sends you to `flow_query` when the edit happened during the save. Read the flow again and rebuild the change against what is there — someone else's edit may have moved what your script touches — then dry-run and save. |
| A save is refused and says **a draft was created but the graph was not changed** (`partial`) | Your change is not in the flow, but the version is a new one: read it with `flow_query`, take the draft's `editBase`, fix the named cause and dry-run again. Where the cause is that the new draft came out different, there is nothing to fix: the row in *Getting started: session, wiki, draft* decides. |
| A save is refused because **the script now makes a different change** than its dry run | Nothing was applied. Dry-run again, read the new changes, and save with the new plan hash only if they are what you mean. |
| A save is refused because the script asked for **something the tool does not allow** — a read-only block, a server-owned member, a second edge on one output, a missing block, a setting outside the two flow-level ones | Nothing was applied. The answer names the cause: fix the script, on step 5's budget. |
| A save is refused because **a filter would not compile** | Nothing was applied. The filter is the sub-agent's, not yours to patch: `references/filter-delegation.md` decides — a record it cannot find is a question for the user or a fresh delegation, never an edit of the body. |
| A save is refused for any other reason | **First: is it a refusal at all?** A save carrying validation entries applied. **Then match the message in the known-issues sub-folder before acting** — a refusal naming nothing is a documented symptom whose recovery replaces this row. Otherwise fix the named cause and save again, on step 5's budget. |
| A validation entry or a refusal names **something no save of yours can send** | **The script is not the cause, and no re-save closes it** — `SKILL.md` CRITICAL 6, second bullet. **Do not re-save it in any shape, do not delete and recreate the block, and do not re-delegate to hear the same answer again.** |
| You are about to **delete a block** | Read it in full first and keep that read — `SKILL.md` step 5. |
| **A save never answered**, or answered that its outcome is unknown — a timeout, a dropped connection, a cancelled call | **This is not a refusal, and you do not know that nothing was applied.** **Read the flow with `flow_query` before doing anything else**: the save may have applied in full. A blind retry duplicates what it created and applies what it changed twice. An `outcomeUnknown` that repeats while the read shows no change comes from what the script sent, not from an outage (`writing.overview`). Decide from the read whether to save again, and on the budget in `SKILL.md` step 5. |

## Entities

| Situation | What to do |
|---|---|
| `entities_list` isn't available on this connection | Say so plainly: with no listing there is nothing that turns a name into an id, so those entities cannot be resolved and the fields that need them will be left unset — say what the flow will not do as a result. **Do not ask the user for ids**, never invent one, and never pass a name where an id is wanted. |
| An entity resolves to nothing, or to several candidates | Ask for the **name** again, or for which candidate they meant (step 3). Never pick for them, never guess an id, and never ask them to supply one. |
| The reference says no listing covers the kind of entity you need | **First check the listing's own schema** — its coverage moves and the reference can lag it; if the kind is there, call it (`SKILL.md` → `## Where to look`). If it genuinely is not, name the entity, what is left unset and what the flow will not do, and **stop** (`SKILL.md` step 2). Do not ask for an id, do not borrow a value from another flow, do not write a placeholder, **and do not sweep** — paging a catalogue or reading flow after flow is not a resolution route, whatever a recovery suggests. Rank it in the hand-over. |
| You need a field or a value the wiki doesn't document | **Report a documentation gap and stop that one write**, then build the rest — `SKILL.md` CRITICAL 2 has what the report names and what it rules out. Rank it in the hand-over. |

## Verifying a save

| Situation | What to do |
|---|---|
| A dry run lists a change you did not mean | **Do not save.** `config.condition` or `config.conditions` beside a filter you changed is expected, but it hides any other change inside that member: compare its scope and its other entries with your read. Any other top member of `config` you did not touch means the script replaced an object instead of changing it in place (CRITICAL 3): change the member you meant, or build the object from your read plus the change, and dry-run again. |
| `notAsSent` names a member | A **failed write** — unless it is one of the members `SKILL.md` CRITICAL 4 names as expected (`writing.verification`). `references/graph-and-verify.md` → *Repairing a block that did not land*: match the symptom first. Do not describe the block as built until a verification agrees. |
| `verified: false`, or a `partial` answer that the save could not be read back | The save applied; the comparison was not made. Read the flow with `flow_query` and check every change of the dry run against it yourself before calling anything verified. With `concurrent_edit_after_apply` someone edited the flow right after your save: what is theirs stays, and your next change is rebuilt against the fresh read. |
| **Something the block held before is gone, and your script never touched it** | **First: did the script replace an object that held it?** Then put it back in place from your read of the block (step 5), **unchanged**, and verify again from step 6. **Otherwise: could a save of yours have sent that member at all?** `references/graph-and-verify.md` → *Reading a save's verification* settles that. Where it **is** writable this is a **failed write**: restore it from your read, then verify again. **Do not** re-save the destroying script and hope. |
| The value is gone and you have **no read** of the block from before the save | You cannot restore it from the flow. Say so plainly: name what is missing, name what the flow does **instead** right now (a lost audience filter means *everyone*), and rank it in the hand-over. Then rebuild it only the way it was built the first time — ask the user what the audience should be and delegate again (`references/filter-delegation.md`). **Never reconstruct it from what you infer it must have been**, and never report the block as verified. |
| `createdIds` lacks a block your script made, or a whole-flow read does not contain a block you wrote | It is **unverified**, not fine. Read the flow again; if the block is still not there, report it as unverified. |

## Validation

| Situation | What to do |
|---|---|
| **The user asks for another change *after* a validation that passed** | `references/validation.md` → *A change asked for after a validation that passed*. |
| Validation reports something you already knew you could not author | `references/validation.md` → *Sorting what it reports*, kind 1. |
| A validation problem doesn't say which block it is about | `references/validation.md` → *Sorting what it reports*. |
| Any validation row here, in more detail | `references/validation.md`. |
| The validating read is refused, or `notChecked` says the validation was not run | Ask once more. If it fails again with `validation` in `meta.notChecked` and the reason `source_unavailable`, follow `issues.validate_says_nothing`: read the flow for a block that came back with no settings. Any other refusal, or another `notChecked` reason, is reported as it came — it may be about permissions, not the flow. If there is one, name it to the user, say that the tools neither change nor delete it and that the flow is unvalidated because of it, and leave them the decision what to do with the flow (`SKILL.md` CRITICAL 6). If there is none, report the message verbatim as a validation you could not complete. Do not start rewriting blocks that verified. |
| Validation fails with a message naming nothing at all | Asking again changes nothing: go to the known-issues sub-folder, match the symptom and follow its recovery. **Do not delete a block on suspicion.** If its causes are ruled out, report the flow as unvalidated. |
| The facts carry warnings and `platformErrors` is empty | The platform accepts the version; the facts are the tool's own analysis. Fix a warning that is yours to fix (an unreachable block), and carry the rest to step 8 in plain words. |

## Filters and delegation

| Situation | What to do |
|---|---|
| **The filter-building skill is not in your skill listing**, or the server has no filter-building tools | The skill and the tools are gated independently, so either can be missing while the flow tools work. Stop the conditions that need a filter and report a **missing capability**. Never compose a body yourself, never leave a condition unfiltered and call it built — an unfiltered condition means *everyone* — and **do not build one in a sub-agent that has the tools but not the skill**, which is the silent failure this rule exists for. |
| More than one project's server is connected | Ask the user which project **before the research pass**, not in the step-3 batch (`references/questions.md` → *Before the pass: which project, in their words*). A filter or a survey run against the wrong project does not error; it describes a different audience. |
| The sub-agent reports a different project or environment, answers with a link and no payload, or does not evidence which skill built it | `references/filter-delegation.md` → *What to check in the answer, before you write anything* owns the moves and the budget. |
| **The sub-agent never answers** | `references/filter-delegation.md` → *The answer is a return value, not a conversation*. **Do not report the branch as unbuildable.** |
| The reference says the flow's scope set cannot express what was asked | **Stop that condition and report it** (`SKILL.md` → `## Filters and entity scope`). Do not substitute a scope, do not ask for a filter on another root, do not approximate the audience. |
| The FilterSQL read back from the block reads differently from what the sub-agent returned, or a record the clause **names** is written differently | `references/filter-delegation.md` → *Verifying it after the write*: the read-back normalises, and the way a record is written is out of the comparison altogether. |

## Out of scope requests

| Situation | What to do |
|---|---|
| The request names a marketing mechanic instead of describing a flow | `references/mechanics.md`. |
| The user asks you to launch / stop / delete the flow | Say what you can't do: launching, stopping and deleting are outside this skill and no tool of yours may be used for them. Hand over the draft instead. |
| The user asks you to put the flow in testing mode | Allowed, but only after a clean validation, with every mailing the version uses ready to send (the facts of step 8), and only once they have seen the result and accepted it — `SKILL.md` step 8. Earlier than that, it is refused like a launch. |
| The test run is refused, or `lifecycleTargets` offers no test run | Say the version cannot be test-run now, with the reason the answer gives. Do not try another route to start it, and never `flow_launch`. |
