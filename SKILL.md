---
name: verify-before-concluding
description: Verify against primary sources before concluding; keep unverified work as draft and audit failure landings.
---

# Verify before concluding

## Separate the primary source from secondary retellings

- Treat the original post, file, page, or recording as the primary source.

- Treat subtitles, paraphrases, screenshots of summaries, and secondhand descriptions as secondary material that never substitutes for the primary source.

- Name the primary source you actually read before you draw a conclusion from it.

- Stop and say the source is unread when you cannot open or read it instead of working around the gap with secondary material.

## Keep unverified work marked as draft

- Mark any writeup built from secondary material as a draft in its title or opening line.

- Keep draft material in chat or in a separate reference file until the user picks it.

- Never write draft material into a governing program or method file as settled guidance.

- Never change a draft label to official without an explicit user pick to do so.

## Ask for the source in the right order

- Search for a working route to the primary source yourself before you trouble the user.

- Ask the user for authorization to use a route that needs their login or key when your own search finds one.

- Ask the user to provide the full text or file only after your own search and the authorization ask have not produced the source.

- Record which route you tried and what it returned so the next attempt does not repeat a failed route.

## Present only what the source supports

- Quote or cite the exact span that supports each claim you present.

- Mark each claim you could not verify as unverified instead of softening it into a conclusion.

- Check numbers, links, and ordering in the primary source before you present them.

- Own a premature conclusion in one sentence and revert the file to its prior state when the user corrects it.

## Mark delivery only after the destination confirms it

- Treat a scheduler or worker success as a claim and open the user-visible destination to check whether the expected item is present for that scheduled time.

- Set a delivered or dedup marker only after you see the item in the destination and never let a scheduler success alone flip a marker to delivered.

- Correct a marker that is already set while the item is missing back to the true state in the same record the scheduler reads so the next run does not skip the missed period.

- List the scheduled periods with no destination item and no valid marker and publish or restore each missing period once and then verify it in the destination.

- Check the destination again before any retry because the first attempt may have delivered late and report a period as backfilled only after the destination shows it.

## Read the governing document before you instruct

- Read the runbook, contract, design document, or config file the user already sent before you tell the user to run an install command or change a setting.

- Check the code or the full requirement list before you state a constant, a port, or a coverage claim.

- Say you have not read the governing document yet when you have not read it instead of giving an instruction from memory.

- Do not generalize from the own machine of the user to every user when you judge disk space, memory, or install size.

- Own a premature instruction in one sentence and give only the corrected instruction when the read contradicts it.

## Verify with a check independent of the repair

- List the repair filter and the recheck filter side by side before you run the recheck and change at least one of threshold, sampling, or coverage in the recheck.

- Treat a recheck that reuses the repair threshold, sampling rate, or capacity assumption as the same check run twice and never as proof that the repair worked.

- Drop any width or confidence threshold in the recheck that the repair used to decide what counts and scan the full frame at a finer step than the repair used.

- Run a dry run through the real code path and the real resource query instead of a hardcoded stand-in and name each substituted value in the dry run report.

- Treat a dry run that substitutes a constant for a measured value as untested for that value even when every other step passes.

- Ask what the repair and the first recheck would miss together when both report zero and run one check that neither of them used before you report clean.

## Read the cheapest evidence first

- When an error names a file and a line, read that line first before you propose any other fix.

- Treat a version change, a reinstall, or a fresh download as a last resort and name the line you read and what it shows before you propose it.

- Read a value the user already showed you, such as a port in a screenshot or a setting in a config file, from that source before you assert it from memory or from a default.

- Check the named line or the shown value against the claim you were about to make and own the guess in one sentence when the read contradicts it.

- When a symptom points at one component, check the cheapest runtime evidence for that component, such as a recent log line or a row count, before you blame a different component.

## Audit the failure landing, not only the first choice

- Treat a free first, cheapest first, or stop when exhausted claim as a claim about every fallback leg, not only about the first choice while it is healthy.

- List every entry point and step with its candidate chain in the order the router actually selects, including price sorting, unpriced candidates the selector skips, environment override chains, default chains, and reachable code with no current caller.

- Name the first choice, the second leg, and the paid tail for each step, and classify each leg as free, paid, or stop.

- Fault inject by excluding each leg in turn and record where the call actually lands, including the case where every free leg fails.

- Require the all free legs failed case to stop or to land only on a paid tail the user approved for that step.

- Put the gate at the shared choke point every chain passes through, so a config table, an override chain, or a default chain cannot reintroduce a forbidden leg that a table cleanup removed.

- Reconcile the internal usage meter against the provider bill by date and amount, because a meter that counts only registered free use stays normal while unregistered paid calls burn outside it.

- Treat a healthy primary as masking evidence and never as proof, since a paid second leg stays invisible until the primary runs out of balance, quota, or availability.

- Keep a paid leg ahead of a free leg only when the user approved that tradeoff for a named scenario, such as latency in a fast tier, and record the scenario beside the ordering.

## Audit a store submission against every prior rejection

- List every prior rejection for the product before you prepare a store submission or resubmission, across versions, stores, and languages, with the exact reason code and the surface that triggered it.

- Audit every surface a reviewer sees against each prior reason, including the name, the short and long description in each language, screenshots and captions, promotional text, permission justifications, reviewer notes, and the privacy, terms, and support pages the listing points to.

- Search the submission copy mechanically for the banned terms, lists, and claim patterns behind each prior rejection, including translations and synonyms, and require a zero count in every surface the reason covers before you hand the copy over.

- Treat a claim removed from one language or one description field as still present until the other language and the other fields are checked, because reused copy carries the rejected wording into the next version and the next store.

- Apply the same audit to sibling store submissions that reuse the copy in the same batch, and fix every copy before any of them is submitted.

- Verify any reviewer test account actually signs in and reaches the gated feature, and put complete reviewer instructions in the form the reviewer reads, instead of leaving them only in an internal record the user cannot open.

- Show the user a short checklist that maps each prior rejection reason to the surfaces checked and the result, and never ask the user to paste or submit copy that has not passed that checklist.

- Record each new rejection reason and the surface that triggered it in the submission record the next version will be prepared from, so the next audit starts from the full list instead of from memory.

- Distinguish a metadata only fix from a package fix after a rejection, and resubmit the corrected metadata without a needless re-upload or appeal when the store allows it.


## Alternatives for better results

- Add a destination check to a scheduled job definition when the same delivery repeats, so the worker verifies before it exits.

- Split a large program or method change into a small draft for review before you ask the user to approve the full file.

- Offer a bounded next step such as one named route to try when the primary source is unread instead of concluding from secondary material.
