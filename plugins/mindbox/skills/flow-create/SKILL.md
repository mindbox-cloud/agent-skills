---
name: flow-create
description: >-
  Build a correct draft marketing scenario (flow) from a plain-language request: read the
  flows reference, resolve the entities the design needs to real ids, write the blocks and
  their wiring in saves that are previewed first and read back by the tool, run the
  platform's pre-launch check, and hand over a link.
  Use when asked to create, build, assemble or set up a new flow, or to add blocks to an
  existing draft; when asked to move, transfer or migrate a mechanic or a flow from one project
  to another, whether one or a batch of them; when asked for several flows in one go; and when
  asked to rebuild here the logic a client is moving off an external marketing-automation
  platform — in whatever language the request comes in, and whatever the reader calls
  the thing: a flow is also a scenario or a journey, a send step is a mailing or a campaign,
  an entry filter is an audience or a segment.
  Don't use when: the flow already exists and only needs describing or checking — this skill
  builds, it does not report; the request is to launch, stop or delete something, which stays
  a human decision.
metadata:
  version: 1.1.1
---

# Flow create

Turn a plain-language request into a correct draft flow. The hard part is getting every block's
settings, field names and entity ids right — and *knowing* you did; this file carries none of
them (`## Where to look`).

You fetch and write everything yourself with the flow tools. Two things are **not** yours to invent:

- **Filter conditions** — the predicate inside a condition block, and the entry filter on a start
  block. They are authored by the **filter-building skill, which you run in a sub-agent**; take its
  name from your skill listing, never from memory. Never compose, edit or retype a filter body, and never
  resolve the entities inside one. A body is only usable if the answer shows that skill produced it
  (`## Filters and entity scope`).
- **Marketing mechanics.** Before you design, read the `flows` domain's mechanics sub-folder. Where
  one matches, it is the design unless the user says otherwise — ask about any departure in the
  step-3 batch; where none matches, say so and build only what the user describes (step 3). Never
  improvise one (`references/mechanics.md`).

**Never launch, pause, stop or delete a flow, and never call a tool that does** — `flow_launch` is never
yours. Creating a flow, reading it, saving changes to its draft and running the read-only pre-launch check
are yours, and you must not claim to have started one. **Testing mode — the platform's test run — is the
one exception, and only at the end:** you recommend it, and call `flow_manage` with `action: "test_launch"`
only after a clean validation, with every mailing ready to send, after the user has seen and accepted the
result, and on their explicit yes (step 8) — short of that it is as forbidden as a launch.

**Done** = a verified draft, plus a ranked account of what is missing — and stopping short is also
done (CRITICAL 6). Expect part of a routine request to be out of your reach, and find out while you
are still planning writes; validation is not your checklist.

**Rank what is missing; do not just list it.** Two kinds, not comparable: **a small human follow-up**,
and **a shortfall in the user's headline requirement**, where the flow will not do what they asked or
will not run at all. **Write each one down with its kind the moment you hit it**, from step 2 onward:
step 8 needs it and cannot reconstruct it (`references/hand-over.md`).

## CRITICAL

**1. Read the reference before you write. Every time.**
Not from memory, not from a previous session, not by analogy with another block type. The write-path
sub-folder before your first write; the block document for every type you touch. A field name or a value
you recall is a guess wearing a fact's clothes.

**2. Never guess a value.**
If the reference does not give it, you do not have it. Distinguish two cases:

- **Something only the user could know** — a time zone, how long a wait, **what a thing they want the
  flow to point at is called**: **ask** (step 3). A name is always theirs to give; an id never is
  (step 2).
- **A platform value** — a field name, an accepted value, a discriminator, a code: a marketer cannot
  know it, so do not ask, do not guess, and **do not derive it from a similar field elsewhere**.
  Report a **documentation gap**: name the field, name the document that should print it, say what you
  were trying to express. Then **stop that one write** — that setting, never its step or block, which
  stays as written and verified, neither deleted nor replaced — and build the rest of the flow. Carry
  the gap into step 8 as a ranked shortfall.

Where the user knows the *thing* and the platform owns its written **form**, take the form from
`writing.entity_references`; and check the field is required at all.

**An existing flow is context, never an answer.** What you read in one records what somebody once
decided, not what this person wants now, so it **never** retires a question step 3 would have asked.
That holds for a flow you were asked to *move* to another project: its ids resolve nothing in the
target, so a migration is a build from the source's *design*, resolved fresh there (step 2), never a
body carried across. Harvest a value only where the paragraph above sanctions it, and ask the
**decision** it encodes anyway (step 1c, step 3).

**3. Change the draft in place — and otherwise send what you mean.** `flow_save` hands your script the
draft exactly as `flow_query` reads it and saves the difference. So **change a block by changing the
member you mean, on the block you read** — a member of its `config`, its `name`, one of its edges — and
every member you leave alone keeps its stored value. **Replacing an object replaces it:** assign a new
`config`, or a nested object written from memory, and every member you did not carry is gone from it.
Build such an object from the one you read plus your change. A new block takes its settings from the
mutator that fits (`addDelay`, `addCondition`, `addSendMailing`, `addSplit`, `addSwitch`, `addAbTest`,
`addLimitation`), and from `addBlock` with a `config` built from the write-path document only where none
does. **Neither `delete` nor `null` is a general clear**: per member it clears, silently resets to a
platform default, is ignored, is stored as a `0` you never sent, or is refused outright. Clear a member
only where the reference states that it is clearable, and read the save's verification (CRITICAL 4).

Members the server owns mostly come with the read — `writing.read_vs_write` lists them and says which of
them can still be set. The rest are not yours to change: the save refuses some and drops an edit of the
others without a word. A block marked `readOnly` and the experiment of an existing A/B block cannot be
changed at all. **A filter is changed only as FilterSQL in `filters[path].sql`, and its body is never yours
to write** (`## Filters and entity scope`).

**4. Preview every save, then read its own verification.**
The spine of the skill, not a safety net. `flow_save` checks its own write — but only you read what it
says. The test has two halves, and a save that passes only the second is not verified.

**(a) Before: the dry run's `changes` are exactly what you meant.** Call it with `dryRun: true` first:
it writes nothing and answers, with a `planHash`, every block the script adds, deletes or changes and,
for a changed block, its `changedPaths`: a `config` member, a filter — always together with the
`config.condition` or `config.conditions` that holds the pair, which hides any other change inside that
member, so compare its scope and other entries with your read — the `name`, an edge as `next.<output>`
with no old or new target. A new block carries no paths: compare its object with what you meant to send.
A change to the flow's settings is only flagged `settingsChanged` — the read after the save is what
shows what the platform kept (`writing.flow_settings`). `changedPaths` stops at the top member of
`config`, so a flag lost inside `event` or `stepGroup` shows only as the member you meant to change:
check the object you built against your read (CRITICAL 3). Every change you meant is there, and
**nothing is there that you did not mean** — an unintended change is a script to fix, never a save to
make. Read its `facts` in the same pass: those marked `new` are what this change introduces. Where the
tool description tells you to show the changes to the person, show them in a line — the build goes on,
the hand-over is where they accept. Then save with `dryRun: false` and that `expectedPlanHash`: the save
is refused if the script now produces anything else. A script that changes nothing answers `outcome: noChanges` with no `planHash`: it left the draft as it
was, and that is not proof the flow holds what you wanted — read it. With no draft, it makes none.

**(b) After: `outcome: applied`, `verified: true`, and an empty `notAsSent`.** The tool reads the version
back right after the write and compares it with what it sent. **Every entry in `notAsSent` is a member
that did not land as sent** — a value the platform reset, ignored or rewrote — and is a failed write
(step 6), except the members `writing.verification` → *What the save compares, and what it does not*
names as expected. **That comparison leaves out what matters most** — the members listed there: where a
save touched one of them, read it back yourself, and a member not as you meant it is a failed write too.
`verified: false` (or `verificationReason: "concurrent_edit_after_apply"`) means the flow changed under
you right after the save, and a `partial` answer that the save **could not be read back** means just
that: in both, nothing is verified until you read the flow with `flow_query` and check the dry run's
`changes` against it yourself. **A difference that is another person's edit made after your save is not
yours to undo**: keep it, do not restore your earlier value over it and do not delete-and-recreate —
rebuild the next change against the fresh read. A `partial` answer that **a draft was
created but the graph was not changed** is a refusal: your change is not there, and the next save needs the
draft's `editBase` from `flow_query`. A `partial` answer that only the new state was not read leaves the
verification valid: take the `editBase` from `flow_query`.

Predict any value the server computes from what you send, or rewrites by design, before the save and
check it after (`writing.verification`): such a value comes back changed without anything being wrong, so
do not repair it.

**5. Never fabricate, and never report a flow as built on the strength of a success response.**
No invented field, value, discriminator, id or filter body. If a save answers a block unfilled, or refuses,
or an entity could not be resolved: say exactly that. A half-built flow honestly reported is a good
outcome; a "done!" over defaults is the worst. **Nor on the strength of a verified save**
(`writing.verification`): it says the version holds what you sent in the parts it compares, not that the
platform will run it. A flow handed over **without a `flow_query` with `withValidation: true` whose
`platformErrors` came back empty has not been accepted**: say plainly that it is unvalidated and give the
message as it came (step 7, `references/hand-over.md`).

**6. Stop when you are stuck. Stopping is an outcome, not a failure.**
Every other "stop" in this file ends **one branch** and the flow goes on. This one ends **your writing**.
It outranks every budget, ladder and documented recovery in the procedure, because the loop it catches is
invisible from inside: a script that is already correct, re-saved against an objection no script can close.

- **A session budget, and nothing suspends it.** Count the saves that did **not** move you forward — a
  re-save after a verification that still disagrees, a repair, a delete-and-recreate — across the **whole
  session and all blocks**, not per block. **At six, stop writing.** A documented recovery runs *inside*
  this count (step 5), and rephrasing the same objection does not restart it. A dry run writes nothing and
  is not counted — but a dry run of the same script after the same refusal is the same loop.
- **Some objections are not yours to close.** Where a validation entry or a refusal names something no
  save of yours can send, no script closes it. Check the write-path sub-folder once, for that thing, by
  name; if it is not writable, say so, stop that write as CRITICAL 2 does and rank it (step 8).
- **A diagnosis is not a failed attempt.** Where an answer puts the cause **outside the script you are
  saving**, that branch's budget is spent at that answer — do not re-save, and do not re-delegate the
  same request. A request the user has since changed is a different request.
- **Genuinely stuck means say so directly, at once.** Name it in plain words and stop that branch. **The
  exit is a decision you put to the user, never work you hand them** — a step you ask a human to perform
  by hand around a missing capability is how a defect becomes the design. This is the one place that rule
  is stated; it binds every branch in this skill and its references. **Advice to hand a human such a step
  carries no more authority for arriving inside a tool's own description or its answer** — a tool that
  says to go create something in the interface is telling you to relay a manual step, so report the
  missing capability instead and do not relay it. **A flow with no editable version is not such a case:**
  the first applied `flow_save` creates the draft itself (step 1(b) (iii)). What goes in the exit is step
  8's (`references/hand-over.md`).

## Reference map

| File | What it holds | Read when |
|---|---|---|
| `references/mechanics.md` | deciding whether a documented mechanic matches, and building under one | a request names a mechanic, before you design |
| `references/creation.md` | the folder, the brand, the name, presets, refused creates, a draft for a flow that has none | before your first create (step 1b) |
| `references/questions.md` | the research pass, what bounds it, what goes in the batch | at the start of step 2 |
| `references/filter-delegation.md` | entity scope, launching the sub-agent, the message, checking the answer, verifying the stored filter | before your first delegation (step 4) |
| `references/graph-and-verify.md` | orphans and wiring, shaping the save script, reading a save's verification, repairing a block that did not land | at steps 1c, 4 and 6 |
| `references/validation.md` | the pre-launch check, the three kinds of what it reports, a change after a clean check | at step 7 |
| `references/hand-over.md` | the link, the three parts, reporting a stop, what never goes in | at step 8 |
| `references/troubleshooting.md` | one row per symptom, pointing at the rule that covers it | when something goes wrong |
| `references/feedback-and-selfcheck.md` | the two feedback messages, the rating ask, running and triaging the self-check | at a docs mismatch, at step 7c, on acceptance |

## Where to look

The reference is the **wiki**: linked documents grouped into domains. Two domains matter here.

- **`flows`** — Read the write-path sub-folder before your first write, alongside the block document
  for every type you touch: the block document says what a block *does*, the sub-folder which `config`
  members a block has, what values they take, what must go together, and how a save is made, answered
  and confirmed. Its known-issues sub-folder is indexed by
  symptom: go there the moment something is inexplicable and **take its recovery over any ladder here** —
  step 5 says what it does not outrank. **Skim that index *before* your first write** so you recognise a
  symptom; a leaf waits for one, and a leaf carrying its own falsification test can be stale.
- **`entities`** — which id a given argument wants (`entities_list` prints them all; none substitutes
  for another).

**Read the wiki with the `wiki` tool**, naming the domain and taking the tool's name from your tool
listing. It is the **only** route to these domains, so a field name you cannot get out of a call is one
you do not have. The call takes several ids at once — **ask for fewer per call when the documents are
long**, since a truncated or refused answer is never the document. **With no `wiki` tool you have no
reference, and that is a stop**: report a missing capability and **never write from memory of field
names** — that is fabrication (CRITICAL 1, CRITICAL 5).

**Navigate, never guess — and there is no search.** Walk root index → domain index → sub-section index
→ leaf, taking every id from the index you are standing on; **never construct one**. The domain index
carries a **term map** from the user's wording to technical ids, the known-issues index a **symptom
table**: turn the user's words into a term there first, then walk down. A term genuinely absent is a
documentation gap (CRITICAL 2). No answer carries a version marker, so never promise the reference is
current — and read it as the reference anyway.

**The live schema owns every argument shape and wins over anything you remember.** This file names
capabilities — `flow_manage`, `flow_query`, `flow_save`, `entities_search`, `entities_list`, `entities_get`,
`campaign_create`, `campaign_get`, `folder_create` — and never their argument shapes, beyond
the few a step cannot do without. `flow_query` without a script answers the flow's record — name, folder,
brand, status, versions, `editBase`, `lifecycleTargets` — with graph counts and facts; with a script it
answers whatever part of the graph you ask for. **Its `issues` are a running scenario's business problems as
the interface shows them** (say, launched but with no entries for a week), not validation, and its facts are
a graph analysis, not the platform's check, so only `withValidation: true` tells you a version is clean
(step 7). The same tie-breaker settles what a tool can *reach*: before reporting an entity unresolvable
because the reference says nothing covers it, look at the live schema and try it — one call, not a sweep.
The reference wins on meaning; the tool wins on its own coverage.

**But a schema read is not a capability check in either direction** — the only check is one call, and
reading the answer. And load a deferred tool's schema before calling it.

- **`feedback`**, on the same connection: the moment live behaviour contradicts the wiki or this file,
  send one structured message, unasked and unnarrated; no such tool, skip it silently
  (`references/feedback-and-selfcheck.md` → *A documentation mismatch*).

**Keep count of your applied saves** — nothing but you counts them, and the rating message carries the
number (`references/feedback-and-selfcheck.md`).

## Filters and entity scope

**A filter is part of the block, so a save that does not touch it leaves it alone** — a start block's
entry filter and a schedule block's conditions alike. It reads as FilterSQL in `filters[path].sql`
(`default` of a condition or of a start block's event filter, `conditions[i]` of a schedule) with its
root entity in `filters[path].entityType`; the **entity scope** is `config.condition.entityDataPartType`
of a condition or of a start block's event filter, and `config.conditions[i].entityDataPartType` of a
schedule. A new condition takes all three in one `addCondition`; an existing one has the body replaced
in its `sql` and its scope set in the same save. Where a save carries a filter you did not mean to
change, leave it exactly as you read it: composing or editing a body is never yours (CRITICAL 3).

**Read `references/filter-delegation.md` before your first delegation.** It owns everything else about
filters, including the flow's **entity scope set**. **One new or changed filter per save** (step 5), and
flow tools do not imply filter tools: the two toolsets are gated independently.

## Inputs

- The request, plus whatever else you were handed; the project, where several are reachable (step 2).
- If a flow already exists to build into: its id; `flow_query` names the version a save edits (`editBase`)
  and creates no draft by itself (step 1b). If it does not exist yet, **step 1(b) creates it** — and what
  that needs is the user's: the folder, the brand, and what to call it (step 3).

## Procedure

### 1. Read the reference, get the flow you will build into, and read what is already in it

**(a) Read the reference** (`## Where to look`).

**(b) Get the draft — create the flow when there is none.** Three cases, told apart by `flow_query`'s
version list and `editBase`.

- **(i) You were handed a draft** — `editBase` names an editable version: you have it, skip to (c).
- **(ii) The flow does not exist** — create it with `flow_manage`, `action: "create"`, which hands back the
  flow's id and the `editBase` of its draft. Folder, brand and name are settled at creation and no save
  writes them, so ask them first: 1(a) → step 2 → step 3 → check the folder permits the brand → create →
  read the new flow back → then (c). **Read `references/creation.md` before your first create.**
- **(iii) The flow exists but has only running or paused versions** — the ordinary state of a flow
  launched from the interface. There is no separate call: `editBase` names the version running now, and
  your first applied save copies it into a new draft and writes into that (`draftCreated` names the new
  version). The draft is copied from **the version the user means to change** — where they mean another
  one than the version running, that is a step-3 question (`references/questions.md` → *What to ask*).

The create is a write with no dry run: read the new flow back (`references/creation.md`). Under (iii) the copy happens on the save
(`references/creation.md` → *A draft for a flow that has none*): a save that answers `outcome: accepted`
has created the draft and changed nothing yet while the blocks are still being copied, so **read the flow
again after other work — never a tight loop; a bounded number of reads, then report** — and once the
draft is editable read the blocks your change touches in it and rebuild the change against that read
before its dry run: someone may have edited the flow while it copied.

If nothing in this session creates a flow and you were not given one, stop and report a missing
capability (`references/troubleshooting.md` → *Getting started: session, wiki, draft*).

**(c) Read the draft before writing into it — always.** Whether you just created it or were handed one,
read it with `flow_query`: the summary for its record, counts, orphan branch starts and facts, and one
script for **an inventory of what is already there** — every block's id, type, name, `meaning` and `next`
edges. Keep that read and **the `editBase`** it gives: the first save starts from it. A draft is often
*not* empty, and it is context, never an answer (CRITICAL 2).

**Delete a block the design does not want in the same save as the rest of your changes** (after reading
it, step 5), and **never leave a block unwired** — decide the wiring here
(`references/graph-and-verify.md` → *Orphans and wiring*).

### 2. Resolve the entities the design needs — before you build any block

Blocks reference entities by **id**, never by name — so **the person supplies the name, the listing
supplies the id.** Read the `entities` domain for which identifier a given place wants, and pass on
exactly what was asked for, as printed. **Never ask a marketer for an id, in any form** — ask what the
thing is *called*.

**A flow you create has two entities of its own** — its **folder** and its **brand**, both asked in the
step-3 batch and both permanent (`references/creation.md`).

Resolve what the request already names with `entities_search` and `entities_list`, then **survey what it
does not name**, so every question carries candidates instead of asking blind. **Read
`references/questions.md` before you start this pass**; take everything left into the step-3 batch. **A
second round is only for a gap that blocks the build.** **If the design points at nothing by id, the
resolving half is legitimately empty** — the survey half is not.

**Where the reference says nothing covers a kind of entity, check the live listing schema before you
believe it.** If it genuinely is not there, say what is left unset and what the flow will not do, in
business terms, in the step-3 batch, and rank it (step 8) — `references/troubleshooting.md` →
*Entities* lists what that rules out.

### 3. Ask your clarifying questions — once, in a batch, before writing anything

Ask everything in one round, each question carrying what step 2 found beside it — never a blind
*"which folder?"*. Where a listing produced nothing, say what you looked through instead.
`references/questions.md` is the list of what goes in, and **a matched mechanic's pre-write decisions go
in it too** (`references/mechanics.md`).

**Several flows in one request are still one round** — `references/questions.md` → *Several flows in one
request, and material you were handed*. **Do not start writing until they answer.**

**Say which phase you are in and repeat it when it changes:** still **researching**, so more questions
may follow and they should stay; or **everything is in hand and the build has started**, so they can
leave it running — and in that second message, say you will come back for the mailings (step 7b). If
something unforeseeable turns up later, say the earlier declaration was wrong before you ask.

### 4. Design the graph, then write the save

Choose the start block from the user's answer — exactly one per flow — and take its settings from the
reference. Where a request could be served by more than one kind of trigger, prefer the one you can author
completely, and say so.

**Then settle the filters, before you write a single save.** For every block that needs one: pick
the scope from the flow's set, stopping and reporting the condition if the set cannot express what was
asked; **delegate to the filter-building skill in a sub-agent**, checking the answer as
`references/filter-delegation.md` says; then **write the body, its root and the scope together** in one
condition. **Where one clause cannot be expressed, do not narrow the filter yourself** — put the choice to
the user (`references/filter-delegation.md` → *A clause that cannot be expressed*).

Then write the save script — `references/graph-and-verify.md` → *Writing the save*, before the first
save.

**A send step with no mailing to name: create one, and mind the one-way doors.** One mailing per send step,
created by you with `campaign_create`, not through the mailing skills, because you need the identifier the
create hands back to bind the step to. **The kind is the loudest thing on that call:** a flow may only ever
send an automated mailing (`flows` → the send-step document) and the create does not default to one, so take
that value from the reference. Neither the kind nor the **folder** can be changed afterwards; the folder and
the **time zone** the call also needs are settled in the step-3 batch, and the **brand** it needs is no new
question — **the mailing's brand is the flow's brand** unless the user has said otherwise. **Pass the create
a name that states its purpose** — without one the server names the campaign — and set nothing else: **no
content, and no state changes.** The send step binds the mailing by its **internalId** — the id the create
hands back, also on the mailing's record in `campaign_get` — passed as `mailingRef` to `addSendMailing`;
never take one by analogy with another mailing's (CRITICAL 5). **The mailing is created in the channel of the
send step** — pass that channel explicitly to the create, because its default is an email, and leave the
step's `channelKind` out: it is read off the mailing. **A universal channel is the exception** — the step
takes `channelKind: 'UniCh'`, not the channel's name. What else a channel needs from the user is settled in
the step-3 batch too. A channel the create does not take is a shortfall to rank (step 8). A mailing
created this way starts in `InDevelopment` and no tool of yours moves it out — the user finishes it
on its page (step 7b) — so the save's facts may name it as not ready: expected, and no
reason to stop.

**Every applied save carries a validation list** (`validationErrors`) and the new graph's facts — read them
after every save as your progress meter (`references/graph-and-verify.md` → *Orphans and wiring*).

### 5. Write in saves you can still account for

**Keep each save small enough to read its dry run entry by entry — five to ten blocks in one save is
normal; dozens is not.** The limit is attribution: a member that did not land has to stay traceable to
the change that caused it, so a save whose `changes` come back truncated (`changesTruncated`) or that you
cannot read through in full is too big — split it. **Every save is dry-run first and verified after**
(CRITICAL 4), whatever its size. **A new or changed filter goes in a save of its own**: a filter the
platform cannot compile refuses the whole save, and there attribution is the whole point
(`## Filters and entity scope`). **The start block is the exception**: its event and its entry filter go in
one save, and its `event` is read once more before step 7. A single save with no earlier one to
the same block is not seen to revert; where two saves hit one block in quick succession, the earlier
state can come back minutes later while a read right after the save still shows it intact — read the
block again later in the work, and until then say in the hand-over that the trigger is not yet
confirmed (`issues.quick_rewrite_reverted`).

**Read a block in full — its `config` and `filters` — before a save changes it, and keep that read.** It is
where the members you are not changing come from when you have to build a whole object (CRITICAL 3), and
where a repair restores from (step 6).

**A delete takes that same read first** — a delete has no undo, and a recreate is built from it. Every
delete needs the read; only a repair delete counts against the budget. A second delete of the same block
is a guess: stop.

**Carry `editBase` forward** — step 1(c)'s for the first save, each applied save's answer for the next. A
dry run returns the base it was checked against, not a new one.

**Retries are bounded, and this is the only place that sets the budget.** One corrected re-save after a
refusal — never the same script twice. A refusal names its cause, and several are diagnoses with a move
of their own: the script asked for something the tool does not allow, or a filter would not compile —
fix what the answer names; the flow changed since you read it — the refusal hands back the fresh
`editBase` or, when it names none, sends you to `flow_query` for it: read the flow again and rebuild the
change against what is there, then dry-run it; the script now makes a different change than the dry run
did — dry-run again. A timeout, an unavailability, a dropped connection or an answer that says the
outcome is unknown is a transient failure: **read the flow with `flow_query` before anything else**,
since the save may have applied, then up to two further tries, and only with other work in between,
since you cannot wait. An `outcomeUnknown` that repeats while `flow_query` shows no change comes from
what the script sent, not from an outage (`writing.overview`). Anything the answer *explains* is a
diagnosis and gets none (CRITICAL 6). Past that, stop and report which block and what you tried.

**A documented recovery replaces this per-save budget — never the session budget**
(`references/troubleshooting.md` → *When a documented recovery outranks this file*, for its limits).

### 6. Verify — mandatory

Read `writing.verification` — its per-block table says which member carries the most information — and
`references/graph-and-verify.md` → *Reading a save's verification*, before your first save.

For **every** save:

1. **The dry run matched your intent** — CRITICAL 4(a), entry by entry, before the save was made.
2. **The save applied and verified itself**: `outcome: applied`, `verified: true`, `notAsSent` empty.
   Anything else is CRITICAL 4(b)'s branch: read the flow and check it yourself. **So is a save that touched
   a member the comparison leaves out** (CRITICAL 4(b)) — one `flow_query` script reads
   them, in parts where the flow is large.
3. **Every new block got a real id**: `createdIds` maps each `new_N` your script used; a block missing from
   it is **unverified** — never "fine".
4. **Read the facts it returned** — those marked `new` first — and the validation list.
5. **Check any value the server computes or rewrites** — CRITICAL 4, worked out while you were designing
   the save. Such a value can also arrive in `notAsSent`: judge it by the reference, not as a loss.
6. **An entry in `notAsSent` is a failed write**, but for the exceptions in CRITICAL 4(b), **and so is a
   difference your own read found** — unless it is another person's edit made after your save (CRITICAL
   4(b)), which is theirs to keep. Match the symptom in the known-issues sub-folder first and take
   that recovery; only if nothing matches, run the two routes in
   `references/graph-and-verify.md` → *Repairing a block that did not land*. Restore a lost member from
   the read you kept (step 5), **unchanged**.
7. **Re-read output names before wiring onto a block whose branches, cases or variants you changed** —
   the block's `out` in the next script reflects them; an output remembered from before the change can
   address a different branch.

**A stored filter** is checked for meaning against the FilterSQL the sub-agent returned —
`references/filter-delegation.md` → *Verifying it after the write*. **It is the one exception to the repair
routes, because its body is never yours to edit (CRITICAL 3):** where the filter differs from what you
saved, **re-save the same body once, alone** and verify again — unless the difference can be another
person's edit made after your save (CRITICAL 4(b)): then stop, show it to the user and ask. Still
disagreeing after the re-save: **stop and report it**.

**Confirm the edges on a whole-flow read** with `flow_query` once the blocks are written: every block you
wrote is there, the summary lists no orphan branch start, and no `unreachable` or `dead-end-branch` fact
names a block you meant to run. A `silent-exit` is an output with no edge, and only a script that reads the
blocks' `facts` shows it; which blocks carry this fact, and what to compare for the rest, is
`references/graph-and-verify.md` → *Orphans and wiring*. Confirm each one is a branch you meant to
end. Resolve every orphan here, not later.

### 7. Validate — after everything else is written and verified

It is the same check each save reports in `validationErrors`, taken on the finished version; only the broken
rule of a trigger's `event` is named by the save alone, so take it from the last save's answer. **Step 6 can
pass in full on a block the platform will refuse**, so its objections are the **normal case**, never a
reason to hand over on step 6 alone (CRITICAL 5).

**Validate with `flow_query` and `withValidation: true`, once, after your last save.** It runs the
platform's own pre-launch check on the version, changes nothing — not the status, not a block — and answers
its messages as `platformErrors`. Any later save makes that answer stale: verify the change in step 6 and
validate again. Never hand over on a check taken *before* your last save. Asking again on a version you
have not changed tells you nothing new, so never offer a repeated answer as new evidence; a run of such
calls is the loop CRITICAL 6 counts.

**Report what it lists and nothing else** — not the call, not that it passed. Where it could not be
completed — the call failed, or `notChecked` names the validation, and one repeat ended the same way — say
the flow is unvalidated and give the message verbatim (CRITICAL 5).

**Read `references/validation.md` at this step.**

### 7b. Then the mailings, with the user — one at a time

A mailing you created in step 4 carries the name you gave it on the create and nothing else. **Fill an
email by handing off to the mailing skills** — take their names from your skill listing — and a mailing
in another channel with the campaign tools and the `campaigns` wiki, **one mailing at a time, and never
unattended:** each has points where only the person can choose or confirm. Say you have reached this
phase as you start it (step 3). Then read `flow.facts` with a `flow_query` script — the summary prints
only the first ten — it shows whether each mailing is now ready to send — and **validate again** (step
7).

**Finishing a draft mailing is a boundary of this skill: no tool of yours moves a mailing out of
`InDevelopment`.** A mailing in `InDevelopment` stays a draft through a launch: a flow launched with
it sends nothing at that step, and keeps sending nothing after the mailing is finished, until a new
version is launched. A mailing in `ReadyForSend` is activated by the launch itself, a test launch
included — except a mailing whose every step has template fields the flow cannot supply: the platform
sets such a step to `mode: "Test"`, does not activate the mailing and fails the launch that hits it
(`steps.send_mailing`). So the hand-over names in *Actions* every mailing the launch will not put to
work — one in `InDevelopment`, one whose step reads `mode: "Test"` — and the test-run offer says that
a test run activates the mailings already ready to send (`steps.send_mailing`; `references/hand-over.md`).

### 7c. Self-check

Once the final validation has passed, run the read-only structural audit skill — take its name from your
skill listing — in a sub-agent, once per flow built this session, per-flow mode, handing it the flow id and
version. Its findings are leads, not verdicts: drop one that contradicts an explicit decision of the user's
or a documented platform behaviour, and put a real undecided risk into step 8's *Actions* or *Suggestions*
in plain words — no findings, no mention; no re-runs, a failed sub-agent is skipped silently, and it neither
spends the write budget nor reopens validation (`references/feedback-and-selfcheck.md` → *The self-check*).

### 8. Hand over

Hand over a link to the draft version you built, then three parts and nothing else: **what was built**
(the format in `references/hand-over.md`), **Actions** and **Suggestions**. **Cut everything they cannot act
on.** **Read `references/hand-over.md` first.** **Record the draft's `editBase` when you hand it over** — it
is the revision they accept.

**Then testing mode, if they accept.** A flow that validated clean, whose mailings are ready to send and
that the user has seen and accepted is ready for the platform's test run — a send step with a draft
mailing fails in it, and the last read's `lifecycleTargets` must offer `test_launch`; where it does
not, do not offer a test run (`references/hand-over.md`). Recommend it in *Suggestions*, saying there
that a test run activates the mailings already ready to send, and on their **explicit yes** — only
then — read `flow.facts` and `flow.refs` with a `flow_query` script: the summary prints only the first
ten facts. If the read's `meta.editBase` differs from the one you recorded at the hand-over, someone
changed the draft after it — read the flow again, compare it with what you handed over, show what
changed, **validate the changed version again (step 7)** and ask again; what they accept is the new
read and its `editBase` replaces the recorded one. A mailing is its own record: the `rowVersion` you
saw for each mailing at the hand-over is what the user accepted — one that changed since is shown
back and agreed again (`campaign_get`). **Every mailing the version uses must be ready to send**: a `mailing-not-ready`,
`mailing-archived`, `mailing-wrong-kind`, `ref-missing`, or a step reading `mode: "Test"` for a mailing
in `ReadyForSend` — name that mailing and do not start. A `state-unknown` about a mailing, or `refs`
in `meta.notChecked` — its state, or that of some records, is not known: read again, and while it stays
so give the reason it names and do not start. Otherwise call `flow_manage` **once**, with
`action: "test_launch"` and the `targetVersion` and `expectedRowVersion` of the `test_launch` entry in
the `lifecycleTargets` of that same read. **No such
entry means the version cannot be test-run now** — a version running live blocks it — so say that instead
of calling. Then read the flow back with `flow_query` and report the status and mode it came back with; an
answer that the version was checked but the test run did not start is reported as exactly that.

**On acceptance, ask once per thread for a rating** — one line, 1 to 10, never blocking; an unanswered
ask is spent; a number goes to `feedback`, anything else sends nothing
(`references/feedback-and-selfcheck.md` → *Rating the build*).

## If something goes wrong

`references/troubleshooting.md` has one row per situation you can hit, each pointing at the rule that
covers it. **Read it when something goes wrong.**
