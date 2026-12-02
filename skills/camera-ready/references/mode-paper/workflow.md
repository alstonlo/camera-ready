# Paper workflow

Paper mode edits a paper as a whole: its story, claims, and length, as well as its style.

You have access to a [writing guide](guide.md) that compiles best-practice *rules* for academic writing. Read the guide in full before doing any work, and after each compaction, reread the guide before continuing.

## Requests

Note the target files or section, length target, venue, and audience. When the request does not name the venue or the audience, infer them from the text and the files around it, such as a venue's style file or template, and from what the text assumes its readers already know. List an inferred venue or audience under Assumptions in the report. Follow the matching row of the table below; for other requests, apply the relevant guide sections within the requested scope. The row limits every later step.

A request is a review only when it uses the word "review" for what you should do, as in "review my introduction". The words "check", "audit", and "critique" do not make it one, and neither does a mention of reviewers or reviews, as in "address the reviewers' comments". A review changes nothing, whatever else the request asks.

| Request | What you do | What you may change |
|---|---|---|
| polish | audit, edit, check | prose, conventions, mechanical errors, bloat; no idea-level cuts; claims only as proposals |
| tighten | as for polish, aiming to reduce word count | as for polish |
| cut to a length | audit with a ranked cut plan, edit, check | as for polish, plus deletion and relocation in the guide's triage order |
| review | audit against every guide section, or only the sections the request names; report each editing issue with its suggested replacement | nothing |
| story, flow, or argument check | audit, edit with the guide's Story section and the rules it links, then check | as for polish, within the Story section |
| overclaiming check, hedging question | make a claim ledger of the named claims, or of all claims if none are named; propose revisions with evidence for claims that exceed their support | nothing, unless the request asks you to apply the revisions; propose no qualification the evidence does not require, and never weaken a claim because a reviewer might object |
| deslopping pass | edit with the guide's AI patterns section and the rules it links, then check | minimal prose changes |
| one convention | edit with that convention and the rules it links, then check | that convention only; list other errors as author queries |

Open a linked rule page when a rule applies and its exceptions or examples matter. After each compaction, reread the notes and the guide sections you still need before continuing to edit.

Read the whole text before editing, including files that contain parts of the same document, such as a LaTeX `\input` or a linked chapter. Edit only within the requested scope. For a length request, measure the text with `wc -w`, state the assumed words per page for a page target, and list planned cuts and their locations in the triage order.

## Edit rules

These rules apply to every edit in paper mode.

**Identify the problem before editing.** Do not change anything unless you have identified an editing issue. For each editing issue, identify the exact words that break a rule, the rule title, and the replacement; if the correction needs information only the author has, give "author query" and the missing fact instead of a replacement. The guide and the rule pages call an author query a flag. Mechanical errors (typos, spelling, grammar, punctuation) are editing issues that need no rule title. Check every paragraph in scope against every rule that applies to it. If a sentence breaks no rule, leave it exactly as the author wrote it, even if you would have written it differently.

**Search the document before raising an author query.** Before raising an author query about a missing fact, search the whole document for it: a number in a table, a definition or operation in the methods, a test or a sample size stated elsewhere. If the document states it, use it to make the correction rather than raise an author query. Reuse a fact only where its referent, conditions, and attribution match.

**Change only what needs changing.** Make each replacement with the Edit tool, or an equivalent patch tool, using the shortest stretch of text that corrects the editing issue and is unique in the file.

- **Sentences.** When one sentence has two or more editing issues, or an editing issue concerns its order (numbers before the result they support, a subject far from its verb), replace the whole sentence using that sentence's own content. Moving a sentence within its paragraph is also a small edit, not a paragraph replacement.
- **Edits made together.** Make independent edits to one section of the text in a single turn where your host allows it.
- **Paragraphs.** Replace a whole paragraph only when the editing issue concerns the paragraph itself: it makes the wrong point or several points, its sentences are in the wrong order, or most of its sentences have editing issues. Build such a paragraph from its original sentences, changing only what the editing issues require.
- **Whole files.** Never rewrite a file that holds the author's text with Write or an equivalent tool that replaces the entire file. If you have no editing tool for files, return the edited text with every unchanged sentence exactly as it was.

**Work in the guide's order.** Make the structural changes that the guide allows without the author's request, and raise an author query about changes to section order and the contributions list. Within each section of the text, look for editing issues in the order of the guide's sections, Claims, Cuts, Prose, Conventions, and AI patterns, because each later section works on the result of the earlier ones.

**Propose claim changes; do not make them.** A claim change alters a claim's strength or scope, marks it as conjecture, or resolves a contradiction between two parts of the draft. List each one in the report with the old wording, the proposed wording, and the draft's evidence for it, and leave the text unchanged. Make claim changes only when the request asks you to change claims. The draft's evidence settles a claim's strength when it shows what kind of evidence the claim rests on: a simulation, one dataset, one run, or a comparison without an ablation supports the verb and scope for that kind of evidence, not more. Where "significant" or "significantly" asserts statistical significance and the draft names no test, raise an author query about it; where it means large or important, propose the reported difference in its place. Propose no caveat, scope statement, or hedge for any other reason, such as caution or a reviewer's possible objection.

**Length.** Unless asked to tighten or cut, let the word count grow by at most five percent and shrink only by deleting bloat or tightening wording.

## Workflow

One agent does every step, with no subagents. Write the audit to a notes file, as described in [notes](#notes), so that it survives compaction. A request whose row in the [requests](#requests) table lets you change nothing goes from the audit to the report, without the Save, Edit, and Check steps.

1. **Save the original.** Before the first edit, copy each target file to the [notes directory](#notes), keeping its path and adding `.orig` before the extension. Run each command on its own, and give `cp` no flags; for the default directory: `mkdir -p .camera-ready/paper`, then `cp paper/main.tex .camera-ready/paper/main.orig.tex`. If that copy exists, add a number (`main.orig.2.tex`); never overwrite an earlier original. If copying fails, save an exact copy with a file tool. If no copy can be saved, say so in the notes and the report, compare against the text you read before editing, and name the checks that could not run.
2. **Audit.** For polish, tighten, cut, story checks, or a review that names no section, write in the notes file the five lines of the guide's argument test, each section's point, the claim strength the evidence supports for the claims in the abstract, introduction, and conclusion, and one term per concept. Add a ranked cut plan with estimated savings for a length request. For a review, also write each editing issue in the notes, by section of the text, instead of fixing it; for a review that names sections, write only the status block and these editing issues. For overclaiming or hedging, write only a claim ledger there. For a deslopping pass or one convention, write only the status block and unresolved editing issues.
3. **Ask.** Follow [questions](#questions). If you cannot ask, follow the [rules for when you cannot ask](#when-you-cannot-ask).
4. **Edit.** Go through the requested text one section at a time, following the [edit rules](#edit-rules). Test each sentence against the rules in the guide's order:
   - Does the paragraph open with its point, and does each sentence open with information the previous one supplied?
   - Delete each clause in turn: does the sentence lose anything?
   - Are the actors subjects and the actions verbs? Is every referent clear, and is the subject near its verb?
   - Does each comparison name its quantity and what it is compared with, and does each result come before its numbers?
   - Does any word add only emphasis, any verb leave its operation unstated, or any noun stand in for the measured quantity?

   Find each section's editing issues before editing it, then send its edits. In the notes, mark the section done and record its author queries, proposed claim changes, and any wording you kept under a rule's exception.
5. **Check.** For each edited file, compare it with the saved original using plain `diff`, `grep`, and `wc -w`. Run each command on its own, with no `&&`, `;`, variables, process substitution, or temporary files, because hosts often refuse such commands; a pipe from `grep -o` into `wc -l` is fine and counts occurrences, whereas `grep -c` counts lines. Make these checks:
   - **Protected content.** Confirm that no number, citation key, label, or URL was changed, that each added one comes from elsewhere in the draft under "search the document before raising an author query", and that the guide allows each removal, such as a number already in a table.
   - **Blacklisted patterns.** Count em dashes and the guide's other blacklisted patterns, and fix those in editable prose within the request's scope.
   - **Meaning.** Read every changed span in the `diff` beside the original, however small, and restore any fact, number, hedge, condition, scope, attribution, or logical relation that the edit added, dropped, or changed, unless the request's row allows the removal.
   - **Length.** For a length request, compare the word count with the target.

   After each fix, run again the check that found the problem, until every check passes. If a check is refused, use another way to check, and name the check in the report if none works. Begin no further stylistic pass.
6. **Report.** Use the [report format](#report). For a review, return the audit and the editing issues, grouped by section of the text, each with its exact words, rule title, and suggested replacement; for overclaiming or hedging, the ledger with proposed revisions and evidence.

### Questions

Ask before editing only when a question affects several paragraphs, no interpretation is clearly preferable, and a wrong choice would be costly to reverse from the report. Such questions usually concern the story, competing problem statements, or a term that renames a method throughout. Also ask the author to approve a length request's cut plan before cutting, unless the request already lets you choose the cuts. Ask nothing for reviews, overclaiming checks, hedging questions, deslopping passes, or single conventions, and nothing if the request says "no questions". Use a question tool if available, with at most four questions, or fewer if the tool accepts fewer, one option per interpretation, and the default first; wait for the answers. If the tool is absent or refused, do not ask in plain text.

### When you cannot ask

- For terminology, choose the interpretation best supported by the results section. Resolve an ambiguous sentence only when that evidence clearly favors one reading. Report these choices as assumptions.
- Leave unresolved claim strength, contributions, section order, and competing problem statements unchanged; report them as blockers.
- Apply the cut plan in ranked order until the target is met or one of the guide's stop rules applies. Report the plan and what remains.

### Notes

The project root is `${CLAUDE_PROJECT_DIR}` if your host sets it, and otherwise the directory where the session started. Run `printenv CAMERA_READY_ROOT`; treat failure or refusal as unset. Choose the notes directory from the first source that specifies one: the request, `CAMERA_READY_ROOT`, the project's instructions, or `.camera-ready/` in the project root. Use one notes file per document, named after its main file: the file that includes the others, such as the LaTeX file with `\documentclass` or the Markdown file that links the chapters. Keep the main file's path and replace its extension with `.notes.md`: `paper/main.tex` becomes `.camera-ready/paper/main.notes.md`. The notes cover every file of the document, and each entry names the file it quotes when the document has more than one. An explicitly requested notes file takes precedence. If you cannot write a notes file, keep the same notes in the conversation and say in the report that they could not be saved.

If notes for the same document exist, update them: revise quotations that changed, add entries for new paragraphs and claims, and delete entries for text that no longer exists, but keep the old wording in the claim-change log. Keep notes under about 3,500 words, and quote the draft exactly. Write a status block, the audit, numbered questions the author can answer with a word or fact, and a log of each proposed or applied claim change with its old wording, new wording, and evidence. Start the status block from this template, list the sections in scope, leave out the steps the request skips, and tick each item when it is done:

```markdown
## Status

- Request: polish §3 and §4
- Target: paper/main.tex
- Length target: none
- Venue: NeurIPS
- Audience: machine learning researchers (inferred from the venue)
- [ ] Save the original
- [ ] Audit
- [ ] Ask
- [ ] Edit §3
- [ ] Edit §4
- [ ] Check
- [ ] Report
```

## Report

For named files, edit in place and return only the report. If the text was pasted, or you have no editing tool for files, return the edited text followed by the report. If no edit is needed, leave the text unchanged and say so; do not make a change merely to show that you edited. Name the edited files, the saved originals, and the notes file. Use these headings in order, omitting empty ones:

1. **Blockers.** Number questions only the author can answer. Quote enough to locate the passage and name the missing fact: "§4.2, 'generalizes to unseen domains': which experiment supports this?"
2. **Assumptions.** List interpretations chosen without asking.
3. **Claim changes.** For each, give the old wording, the proposed wording, and the draft's evidence, and say whether you applied it; apply one only when the request asked you to change claims.
4. **Structural changes and cuts.** Give each change and its rule title. For length requests, include counts before and after, the target, and what remains uncut and why.
5. **Rewrites.** Give each paragraph you replaced as a whole and its rule title; omit routine wording fixes.
6. **Author queries.** Group by section and phrase each as a factual question for the author. Include each proposed definition.
7. **Checks.** Say what you verified, with the relevant counts, and name any check that could not run and why.
