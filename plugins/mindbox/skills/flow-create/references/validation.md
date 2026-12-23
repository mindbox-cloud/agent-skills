# Validating the flow version

Read at step 7, and again at 7b — the mailing edits reopen validation.

- [The call and its own failure modes](#the-call-and-its-own-failure-modes)
- [Sorting what it reports](#sorting-what-it-reports)
- [A change asked for after a validation that passed](#a-change-asked-for-after-a-validation-that-passed)

## The call and its own failure modes

Validation is `flow_query` on the version you built with `withValidation: true`. It runs the platform's
own pre-launch check without changing anything — not the status, not a block, not the `editBase` — and
answers its messages as `platformErrors`, beside the facts every read carries. The summary prints at
most 50 messages and sets `platformErrorsTruncated: true`; a `flow_query` script reads the full
`flow.platformErrors` — its answer is capped at 24,000 characters, so read the errors and the records
the flow uses in parts, all from one revision (step 6's rule for large flows). **Facts are not the
check**: they are the tool's own analysis of the graph and the records it names, useful and worth fixing,
but a version with no warnings among its facts can still be refused by the platform, and only
`platformErrors` say it will not be.

Its own failure modes: a refusal, an answer that **could not run the check** (`notChecked` names the
validation), a message **naming nothing at all**. **None of them says what is wrong, and none is a
licence to loop.** A check that could not run is asked for once more; when it fails again, the cause
can be in the flow — a block that reads back with no settings — and the known-issues sub-folder has how
to find it (`issues.validate_says_nothing`). No script changes or deletes such a block, so finding it
ends in a report, not in a repair. Never delete a block on suspicion — a deletion made on a guess costs
you a block that was fine and leaves the real cause in place. One row each in
`references/troubleshooting.md` → *Validation*.

**Asking again on a version you have not changed is not new evidence** — the same messages come back.
After any further save, or on a version that came back with problems you then fixed, validating again is
the step, and that call is a **real** validation.

**The call does not re-shape the version's blocks**, pass or fail — the reads you are holding stay valid,
and the `editBase` does not move (`SKILL.md` step 7).

## Sorting what it reports

Three kinds, and the difference decides whether you write anything at all.

1. **Expected gaps** — what you already knew you could not author: an id no tool reaches, a
   condition the flow's scope set cannot express, a mailing not yet filled (step 7b). **Do not retry and
   do not invent them away.** Carry them to step 8 as what the flow still needs.
2. **Problems that are yours to fix** — a malformed block, a missing required member, a dead end you
   did not intend, an unconnected block. Fix it, verify in step 6 and validate again — the version
   did not pass, so this is not a repeat. **Take a full read of the block before the fixing save** (step
   5). The loop runs inside CRITICAL 6: what means stop is the *same* objection returning unchanged.
3. **A problem that is yours and that you could not write** — a value you had to stop on under
   CRITICAL 2, or an objection naming a member no save reaches (`SKILL.md` → CRITICAL 6). Do
   not retry it and do not invent a value to silence it. Carry it to step 8 **ranked**: if it is the
   user's headline requirement, say plainly that the flow will not run until it is set, as a gap on
   your side.

**If you cannot tell which kind a message is, report it verbatim rather than guessing.** And **do not
assume a problem tells you where it is:** if it names no block, match it yourself from what you
wrote — but if **more than one** could be the subject, do not pick one. Report it verbatim, name the
candidates, and leave it to the user. Guessing is how you rewrite a block that was fine.

## A change asked for after a validation that passed

Read the flow again with `flow_query` for the current `editBase`, and take step 5's full read of every
block you will touch — the validation did not invalidate the reads you already hold. **Validating does
not by itself put the version out of reach**; which statuses accept writes is the write path's to state.
If a save is refused as not editable, say plainly that the change could not be applied to this version,
and stop.

If it goes through, **verify it in step 6 and validate again**: what stands behind the flow is the
validation after your last save.

# References

- `SKILL.md` → step 7 — the ordering rule and the ban on offering a repeat as evidence
- `SKILL.md` → CRITICAL 6 — the session budget these failure modes run inside
- `references/troubleshooting.md` → *Validation* — one row per situation
- `references/hand-over.md` — where the three kinds end up
