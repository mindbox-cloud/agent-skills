# Orphans, wiring, the save, reading its verification, and repairing a block that did not land

The mechanism behind four `SKILL.md` rules: orphans, the save script, the two halves of CRITICAL 4,
and repairing a block.

- [Orphans and wiring](#orphans-and-wiring) — read at step 1(c)
- [Writing the save](#writing-the-save) — read before your first save (step 4)
- [Reading a save's verification](#reading-a-saves-verification) — read before your first save (step 6)
- [Repairing a block that did not land](#repairing-a-block-that-did-not-land) — read when one does not

## Orphans and wiring

**An orphan is a block with no incoming edge** — which is *not* the same as a block you cannot
reach from the start block. It is not a harmless leftover: it **fails validation**.

**The tools do tell you — in three places, each with its own blind spot.**

- **The validation list** (`validationErrors`) on every applied save is the platform's full
  pre-launch check. Besides objections to a step, a filter or a mailing — fixed now where a save of
  yours can fix them — it names an unwired and an unfilled block: **usually by its block id**, at times
  by a slash-path into the block or with no location at all, and identical messages collapse into one
  (`writing.overview`). It is not a refusal: a save that comes back carrying entries was applied, and
  an empty list is how you see the last of them cleared — so it is a progress meter across a run of
  saves, and worth reading after every one. It says a block is unwired, never where the edge
  belongs, and it clears on **any** incoming edge.
- **The facts** of a save and of `flow_query` analyse the graph from the start blocks: `unreachable`
  names a block no path from a start block reaches, `dead-end-branch` a block with no outgoing edge
  that cannot end a branch on purpose, `cycle-detected` a loop. `silent-exit` — an output with no
  edge — is informational: a save and the summary leave it out, so read the blocks' `facts` in a
  `flow_query` script. Only a condition by a filter, a limit, a split and an A/B test get this fact;
  for any other condition compare its `next` with the outputs it should have (`writing.condition`).
- **The summary** of `flow_query` lists the starts of orphan branches.

Three things about them, each of which has produced a wrong answer:

- **The validation list counts incoming edges only.** A detached *pair* of blocks passes it, because
  the second one's edge comes from the first. So a clean list is not evidence that every block runs,
  and resolving an orphan means wiring it **into the graph the start block feeds** — not merely giving
  it an incoming edge. `unreachable` is the fact that catches the pair.
- **Decide the wiring before the save** — none of them says where an edge belongs, and deciding first
  is also what keeps a deletion in the same save as the rest.
- **Deleting the edge is not deleting the block.** And some block types cannot legally sit at the
  end of a flow, so "re-wire it somewhere" is not always available.

**A block you were never asked about is still yours to resolve** — wire it into the graph the start
block feeds if the design wants it, delete it if not. Leaving it is not neutral.

## Writing the save

**One script, one coherent change.** The script gets `draft`: its `blocks` (each with `id`, `type`,
`name`, `next`, `filters`, `config` and `out`, the outputs it really has), its `settings`, the
navigation helpers, and the mutators the live tool description lists. It changes `draft` and returns
nothing.

- **New blocks** come from the mutator that fits, each returning the block it made; a new block's id is
  `new_0`, `new_1`, … until the save answers `createdIds` with the real ones. Where no mutator fits,
  `addBlock` takes the block's type, name and a `config` built from the write-path document for that
  type — every member it requires, nothing from memory.
- **Fill a block in the save that creates it** where its settings are few; a block whose settings are
  many interdependent members can take a save of its own, so its dry run stays readable.
- **Wire by the block's own outputs** — `draft.connect(block.out.positive, next)`, `out.negative`,
  `out.cases[i]` and `out.rest` of a switch, `out.branches[i]` of a split or an A/B test,
  `out.beforeLimit` and `out.afterLimit` of a limit, `out.default` of the rest — never by an output name
  typed by hand. A wrong output fails the script and lists the block's real ones. **The control branch of
  an A/B test is connected by the platform** on save; do not connect it. **Check every dead end is
  intended:** executions on an output with no edge leave the flow.
- **A flow-version setting lives on `draft.settings`** — `repeatSettings` and `launchSettings` only — and
  is never smuggled into a block, where it will not be written.
- **A block you change is changed in place** (`SKILL.md` CRITICAL 3); a whole object you replace is
  built from the read of that block plus your change.
- **A deletion is `draft.deleteBlock(id)`**, which also drops the edges into the block. A start block's
  delete and its replacement go in **one** save.

**Carry `editBase` forward** — step 1(c)'s for the first save, each applied save's answer for the
next. A **refused** save applied nothing, so fix the cause and save again rather than re-reading — except
where the refusal says the flow changed since you read it, which hands back the fresh `editBase` — or,
when it names none, sends you to `flow_query` for it — and the change is rebuilt from a fresh read of
the flow before its dry run; where it says a draft was
created before it, whose `editBase` comes from `flow_query`; and a save that **never answered**: they
have rows in `references/troubleshooting.md` → *Writes*. The retry budget itself is `SKILL.md` step
5's, and only its.

## Reading a save's verification

This is how both halves of CRITICAL 4 are read.

**The dry run is the diff against the base.** Its `changes` list every block added, deleted or changed —
for a changed one, the paths that changed in it (`changedPaths`: a `config` member, a filter — always
together with the `config.condition` or `config.conditions` that holds it — the `name`, an edge as
`next.<output>` with no old or new target, so check the wiring on the read after the save) — and whether
the flow-level settings changed, computed against the version you read. **It names the top member of
`config` and goes no deeper**: a member lost inside an object you replaced looks exactly like the change
you meant, and a new block carries no paths at all. Compare such an object with what you meant to send
and the write-path reference before the save, and read it back after. The user sees the changes where
the tool description asks, in a line without a question — the build goes on; the hand-over is where they
accept. Read the list against your intent, not against the script: a script that does what it says can
still say the wrong thing.

**`notAsSent` is the read-back after the write.** The tool reads the version once the write applied and
lists, per block, the members that did not come back as sent — at most 30 entries, and the list carries
no truncation flag: where a large change fills it, check the rest on the read-back yourself. Its absence
means nothing only when `verified` is `true`; with `verified: false`, or a `partial` answer that the
save could not be read back, the comparison was not made. With `concurrent_edit_after_apply` a person
edited the flow right after your save: a difference from what you sent that is theirs stays, and the
next change is rebuilt against the fresh read, never restored over it.

**Part of the version is never in that comparison, even with `verified: true`** — `SKILL.md` CRITICAL
4(b) names it, and `writing.verification` → *What the save compares, and what it does not* has the full
list and the `flow_query` script that reads it back. `settingsChanged: true` is no evidence either: it
says your script changed the settings, not that the platform kept the change. Read every member of an
`event`, not only the one you changed: a member lost from it widens the audience and nothing objects.
The comparison looks for the edges you made, not for one you removed: check a `disconnect` on the read of
the graph.

**A read can print the as-sent shape or the platform's own projection** — resolved entity objects,
server-assigned ids — and neither is a loss in itself. **A member the write contract says the read path
overrides** — the send step's mode on a draft mailing is the documented case (`steps.send_mailing`) —
comes back changed by design: it is not a failed write, so do not repair it, and report it as that
document says. A ready mailing whose step reads `mode: "Test"` is not activated by a launch: it goes
into the hand-over's *Actions* (`SKILL.md` step 7b).

**Which members are writable is the write contract's to say.** An entry for a member that is not
writable is never yours to repair; repairing it spends a save and a budget slot on a correct block.

**A `flow_query` with `withValidation: true` between two saves does not spoil anything.** It changes
nothing — not a block, not the status, not the `editBase` (`SKILL.md` step 7).

## Repairing a block that did not land

**Match the symptom first.** Several ways a block can disagree with what you sent are documented in the
`flows` domain's known-issues sub-folder, each with a recovery of its own that ends somewhere the two
routes below do not: a block that came back **unchanged**, a value that came back **different**
from the one you sent, a value that will not change however you send it, something you never sent
that has **gone missing**. Match what you observed there and take that recovery — it replaces the
routes below and decides when to stop (`SKILL.md` → `## Where to look`, step 5). Guess here and the
likely guess is a deletion, which costs you a block that was fine.

Only if nothing matches, take the two routes in order (they are `writing.verification`'s), and stop
only after both — except for a stored filter, which has its own single re-save (`SKILL.md` step 6).

**Route 1: repair in place.** Save again, the member set explicitly in a script of its own, the rest of
the block as you read it (`SKILL.md` step 5) — that is what makes it a corrected re-save rather than the
same script twice. Read the verification again. If it still disagrees, **match the symptom again** before
going on — a repair that leaves the block **unchanged** is itself a documented symptom.

**Route 2: delete and recreate**, in one save, rebuilt from the read you kept, and verified like any
other. It stays open when the first one fails, except for a block marked `readOnly`: the save refuses to
delete one whose settings could not be read or whose type it does not know, and a control group stays in
the flow even when the answer lists it as removed (`writing.ab_test_control_group`). Report either.
The pre-delete read is `SKILL.md` step 5's obligation and it is what the recreate is built from. A recreated block gets a new id: rewire
every edge that pointed at the old one in the same save.

**This route is available once per block.** A second delete-and-recreate of the same block is not a
further step in the ladder; it is the loop `SKILL.md` CRITICAL 6 stops, and each of these saves counts
against that session budget.

**The session budget can also stop you before both routes are finished** — report the block as
unverified either way.

**Only if the block still disagrees after that: stop.** Report exactly which block, which member, and
what you tried. Do not move on, and do not describe that block as built. **If the disagreement is an
objection naming something no save of yours can send, neither route applies at all** — the script is not
the cause, and CRITICAL 6 says what to do instead.

# References

- `SKILL.md` → step 1(c) — the pre-write read this page's orphan check belongs to
- `SKILL.md` → CRITICAL 3 — changing a block in place
- `SKILL.md` → CRITICAL 4 — the two halves this page's *Reading a save's verification* serves
- `SKILL.md` → step 6 — the verification step
- `SKILL.md` → CRITICAL 6 — the session budget, and objections a rewrite cannot close
- `references/troubleshooting.md` — one row per situation, including the verification rows
