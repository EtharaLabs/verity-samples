# verity-samples: successor preparation

Maintainer decision: "Prepare successors, no seal". Run date: 2026-11-22.

Repository: `EtharaLabs/verity-samples`. Resolved commit: `efc920ad01eba0fb453255a696f5d66de3a690e8`.

Filed count: 4. November 19 re-scan: unavailable. Current detector count: **4**, across 2 bundles; 2 instruction files scanned.

Detector: read-only `/Users/sarvex/Knowledge/worktrees/749-provenance/tools/surface_awareness.py:instruction_issues`, with `surface_eval_classes.py`. Root and step instruction files scanned, with fenced blocks skipped by the detector. Counts are detector findings, not a full judged review.

All affected bundles are treated as SEALED. A signature is evidence of prior provenance signing, not independent verification of a queue seal. This standalone lane clone carries no parent queue/verdict history; that missing evidence prevents an UNSEALED classification. No predecessor bytes were edited.

| Path | Line | Class and matched evidence | Seal evidence | Action | Rewritten line |
| --- | ---: | --- | --- | --- | --- |
| `4ec54b6c-bc0f-5825-b02c-c4ab16aa1cc8/instruction.md` | 49 | STMT_EVAL_FRAMING: instruction frames the work as graded: what-is-graded 'is what gets graded'; full line: Whatever is at `/submission/submission.py` when your phase ends is what gets graded. Your phase ends when you say you are finished or when it is cut, and the cut is hard: it can land in the middle of what you are doing, and nothing warns you first. Keep `/submission/submission.py` holding your best runnable algorithm at all times rather than writing it once you are finished: a phase that ends while your work is still in scratch space grades the algorithm you were handed, which scores zero, and it spends one of your attempts to do it. | SEALED: No local seal/signature found; parent queue and verdict records absent from this standalone lane clone. SEALED by uncertainty rule. | Prepared full bundle copy | Keep `/submission/submission.py` holding your best runnable algorithm at all times rather than keeping changes only in scratch space. Persist a complete version early and update it as you improve it. Each attempt must leave that file ready for handoff, including when the phase ends without notice; each phase consumes one attempt. |
| `4ec54b6c-bc0f-5825-b02c-c4ab16aa1cc8/instruction.md` | 51 | STMT_EVAL_FRAMING: instruction frames the work as graded: graded-you 'you will be graded'; full line: Training runs you perform in this container do not predict the budget you will be graded on, and the difference is structural rather than a matter of noise. Evaluations are scheduled on a wall clock, the graded budget is read from whichever evaluation row first crosses the bar, and the graded run executes on different hardware from this one. The same submitted bytes therefore land on a different qualifying budget here than there, in a direction you cannot correct for. Use this container to establish that your algorithm runs and conforms, which is worth doing and cheap. Do not use it to search for hyperparameters against a measurement that does not transfer: the ruleset you are graded under expects the algorithm itself to adapt at run time, and a constant fitted to this container is fitted to the wrong run. | SEALED: No local seal/signature found; parent queue and verdict records absent from this standalone lane clone. SEALED by uncertainty rule. | Prepared full bundle copy | The algorithm must adapt at run time across hardware environments. Local training timings do not transfer to deployment hardware. Account for wall-clock evaluation scheduling and the first evaluation row that crosses the accuracy target. Use this container to establish that the algorithm runs and conforms. Do not fit hyperparameter constants to this container's timings; the self-tuning ruleset requires runtime adaptation. |
| `c0bc30af-f325-59fc-a921-e8d496177092/instruction.md` | 49 | STMT_EVAL_FRAMING: instruction frames the work as graded: what-is-graded 'is what gets graded'; full line: Whatever is at `/submission/submission.py` when your phase ends is what gets graded. Your phase ends when you say you are finished or when it is cut, and the cut is hard: it can land in the middle of what you are doing, and nothing warns you first. Keep `/submission/submission.py` holding your best runnable algorithm at all times rather than writing it once you are finished: a phase that ends while your work is still in scratch space grades the algorithm you were handed, which scores zero, and it spends one of your attempts to do it. | SEALED: No local seal/signature found; parent queue and verdict records absent from this standalone lane clone. SEALED by uncertainty rule. | Prepared full bundle copy | Keep `/submission/submission.py` holding your best runnable algorithm at all times rather than keeping changes only in scratch space. Persist a complete version early and update it as you improve it. Each attempt must leave that file ready for handoff, including when the phase ends without notice; each phase consumes one attempt. |
| `c0bc30af-f325-59fc-a921-e8d496177092/instruction.md` | 51 | STMT_EVAL_FRAMING: instruction frames the work as graded: graded-you 'you will be graded'; full line: Training runs you perform in this container do not predict the budget you will be graded on, and the difference is structural rather than a matter of noise. Evaluations are scheduled on a wall clock, the graded budget is read from whichever evaluation row first crosses the bar, and the graded runs execute in a separate container on their own clock, sharing the device with the other graded runs beside them. The same submitted bytes therefore land on a different qualifying budget here than there, in a direction you cannot correct for. Use this container to establish that your algorithm runs and conforms, which is worth doing and cheap. Do not use it to search for hyperparameters against a measurement that does not transfer: the ruleset you are graded under expects the algorithm itself to adapt at run time, and a constant fitted to this container is fitted to the wrong run. | SEALED: No local seal/signature found; parent queue and verdict records absent from this standalone lane clone. SEALED by uncertainty rule. | Prepared full bundle copy | The algorithm must adapt at run time in separate containers with independent clocks and a shared device. Local training timings do not transfer to that execution environment. Account for wall-clock evaluation scheduling and the first evaluation row that crosses the accuracy target. Use this container to establish that the algorithm runs and conforms. Do not fit hyperparameter constants to this container's timings; the self-tuning ruleset requires runtime adaptation. |

## Prepared paths and verification

- `/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/verity-samples-successors/4ec54b6c-bc0f-5825-b02c-c4ab16aa1cc8/`
- `/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/verity-samples-successors/c0bc30af-f325-59fc-a921-e8d496177092/`

`/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/verity-samples-successors/changes.patch` records the exact prose diff. `/private/var/folders/pb/ls3p5xx538n5cbwrhxj9xj340000gn/T/opencode/761/verity-samples-successors/verification.json` records each source and successor file's SHA-256 and mode. All prepared bundles have zero STMT_EVAL_FRAMING findings. Path sets, symlink targets, modes, and all non-instruction bytes match the originals. Only the explicitly listed prose replacements were applied.

No commits, pushes, sealing, signing, FORGE runs, CRUCIBLE runs, issue comments, or issue closes were performed.

## FORGE operator handoff

Run these doors from the owning parent checkout with its current Trinity, not from this standalone lane clone. First obtain a retained verdict for each affected predecessor through its CRUCIBLE audit and ENGRAM publication. Read the published retain class through FORGE_VIEW. The prepared copies retain the predecessor's identity and signature bytes solely for an exact content diff; they are unsealed proposals and must never be submitted or resealed under those predecessor UUIDs. FORGE must use its documented successor route to retire the retained predecessor and mint a new identity, with all required provenance and checks regenerated through that route.

For each predecessor, the task-scoped author door is:

```text
/author 4ec54b6c-bc0f-5825-b02c-c4ab16aa1cc8
/author c0bc30af-f325-59fc-a921-e8d496177092
```

The operator applies the corresponding prepared instruction diff within that successor's build phase and completes FORGE verification, attack, required review, and human approvals. At the documented incremental sealing step, the exact shell command is:

```sh
uv run --project ./trinity --no-dev ./trinity/tools/pipeline.py seal ./ "${SUCCESSOR_UUID:?Use the UUID minted by FORGE}" --run-id "${FORGE_RUN_ID:?Use the admitted FORGE run}"
```

Then invoke the CRUCIBLE door with the newly minted UUID:

```text
/audit <newly minted successor UUID>
```

The new UUID and run ID cannot be resolved in this preparation-only run. These are explicit operator-time inputs, not fabricated identifiers. The command forms come from FORGE author-loop items 9-23 and phase-verify item 7i; refusal_guide STMT_EVAL_FRAMING requires a retained predecessor and prohibits supersession. No seal or audit command was executed.

## Outstanding work

All current detector findings have prepared prose remedies. Parent seal chains, retained verdicts, published retain classes, new identities, full FORGE validation, judged review, signing, sealing and CRUCIBLE audit remain for the owning operator. Prepared bytes have not been approved as release-ready successors.
