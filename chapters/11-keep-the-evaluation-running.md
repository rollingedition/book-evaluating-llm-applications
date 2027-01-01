---
chapter_id: keep-the-evaluation-running
---

# Put the evaluation in CI, and compare variants on traffic

By the end of this chapter you can put the evaluation into a gate that blocks a change only when the change is measurably worse. You can also say what a live comparison of two variants can show, and what it cannot.

The sablefile assistant answers from the tool's docs, and a team changes its prompt, its retrieval or its model from week to week. The team wants to know before a change merges whether the assistant got worse. A gate that fails on any drop in the pass rate looks like the safe choice, and it is not. With {{out:feedback-table:dev items}} dev items, one item moves a pass rate by about 1.3 points, so a gate on the raw rates would block on a difference of one or two items. A team that is blocked on noise often learns to override the gate, and then the gate protects nothing.

[Chapter 1](measure-before-you-change) ran the whole evaluation for the first time: the test set, the checks, the judge and the replayed answers. This chapter keeps that run in place. It takes three parts in turn: a gate that respects the interval, the items whose verdicts change between samples, and the tests of the evaluation's own code. Then it maps the same parts onto an evaluation framework's words, and it ends with what a comparison of variants on live traffic can and cannot show.

## A gate that respects the interval {#a-gate-that-respects-the-interval}

A gate is an automated check that a change must pass before it can merge or be released. If the check fails, the change is blocked until someone fixes it or approves an exception. This book's gate stops a change from merging, and its rule rests on one number: the paired difference in pass rate between a candidate and the baseline, over the same dev items. The comparison is paired, as [Chapter 8](intervals-and-sample-size#paired-comparisons) defines it. For each item, the candidate's verdict minus the baseline's verdict, averaged over the items, with the interval bootstrapped over items. Because both runs answer the same questions, the items on which both runs agree cancel out of the difference.

The gate has one rule. It fails only when the upper bound of the interval is below minus the threshold. The upper bound of a confidence interval is its highest value. For the difference between a new version and an old one, where a higher score is better, it's the most favourable result for the new version that still fits the data reasonably well. If even that is a drop, there's good evidence that the new version is worse. The gate goes one step further, and fails when even that reading shows a drop bigger than the threshold.

A naive gate is a release check that blocks a change whenever its measured score drops by more than a set amount, ignoring chance. With a small test set it can block harmless changes and pass bad ones. It would read the point estimate of the difference alone, and it would fail on noise. The price of the book's rule is that it passes some real drops the data cannot yet prove, which is why a pass is read with its width, as the next paragraphs explain.

The threshold is five points. The example's comment says it is a choice for this book, not a standard. With the dev set at this size, one item is about 1.3 points, so five points is four items net.

The first run is a large drop, as this judge measures it. The second model, Qwen3-0.6B, is smaller than the 4B baseline, and it answered the same dev items. The judge is Qwen3-4B-Instruct-2507, the baseline's own model, so the gap can't separate a weaker assistant from self-preference. [Self-preference](when-the-judge-stops-being-reliable#self-preference) explains why this book cannot test that. Read the decision last, since it follows from the interval.

[Example: gate-real-drop](../examples/gate-real-drop.py)

The gate fails, and the reason is in the interval, not in the point estimates. The baseline passes {{out:gate-real-drop:baseline pass rate}}. The second model passes {{out:gate-real-drop:second-model pass rate}}.

The comparison covers {{out:gate-real-drop:dev items compared (n)}} items, not all of the dev items, because an item whose baseline verdict was unreadable is left out of both runs. A paired difference needs the same items under both. The difference, second model minus baseline, is {{out:gate-real-drop:difference, second-model minus baseline}}, and its 95% interval is {{out:gate-real-drop:95% interval of the difference}}.

The upper bound is {{out:gate-real-drop:upper bound of the interval}}, and the threshold is {{out:gate-real-drop:threshold}}, so even the upper bound sits well below the threshold. This drop is not one the interval can explain away, so the gate is built to fail on a drop of this kind, as this judge measures it. The decision reads: {{out:gate-real-drop:decision}}.

A smaller change gives a different result. Suppose the change drops the pass rate by less, or the set is smaller and the interval widens, so that the upper bound reaches above minus five points. The gate then passes. It has found no drop larger than the threshold, and it has not shown that the candidate is as good as the baseline. In this book, a weak pass is a change that gets through a release gate with a wide confidence interval. The test didn't prove a large drop, but it was so imprecise that a real one could have gone unseen. That makes the width of the interval something to read beside the decision. How wide an interval gets at a given size, and how many items a small paired difference needs before it resolves, is what [Chapter 8](intervals-and-sample-size#how-many-questions) works through.

The gate's limit is its size. On {{out:gate-real-drop:dev items compared (n)}} items, the upper bound has to fall well below minus the threshold before the gate fails, so small drops pass. [Chapter 8](intervals-and-sample-size#how-many-questions) estimates, at the disagreement it assumes, that {{out:sample-size:main estimate, items needed for a 10-point difference}} items are enough to show a ten-point difference with 80% power, and a five-point difference needs {{out:sample-size:main estimate, items needed for a 5-point difference}}. The gate is a stricter test than that power calculation, so a real ten-point drop can still pass. The threshold and the set size have to be chosen together.

Some gates check more than one metric. Each extra metric is another chance for noise to look like a drop, so the gate takes a count of comparisons. With m metrics, each interval is taken at the level 1 minus 0.05 divided by m: 97.5% for two metrics and about 98.3% for three. Together the checks keep the chance of a false fail at or below five percent. The adjusted level is the one [Chapter 8](intervals-and-sample-size#many-comparisons) gives, and the gate uses the same one. The resample count stays at 2,000, and the seed stays fixed, so a rerun gives the same interval.

The gate runs on the dev items for every change, because a gate has to run each time and the team may have tuned on those items. Held-out is run once per release decision, against rules fixed before the run, as [Held-out, once](intervals-and-sample-size#held-out-once) explains. A fresh held-out set is needed after that.

To put the gate in CI, a job computes the gate on the candidate's recording and fails the build when the decision is fail. The gate reads only the per-item values, so the job needs no other state. A job that fails to run counts as a failed gate, because a skipped gate would look like a pass. The gate's own tests check the rule above. They run with the rest of the evaluation's tests in [the evaluation's own tests](#the-evaluations-own-tests).

**Working rule:** Report every paired difference with its interval and its n, and let the decision follow from the upper bound. Don't call a change better or worse from a point estimate, and don't read a pass with a wide interval as proof that the candidate matches the baseline.

## Flag flaky items, never edit them {#flaky-cases}

An item [flips](#variance-within-one-item) when its sampled replies get different verdicts. Each dev item has five verdicts from the variance set, and an item is flaky when they are not all the same. The flip rate is the share of test items whose verdict changes, from pass to fail or the reverse, across a fixed number of repeated runs with nothing about the system changed. The higher it is, the more a score from a single run depends on chance. The variance set and its flip rate are introduced in [Variance within one item](intervals-and-sample-size#variance-within-one-item). A team watches the flip rate to see how far the verdicts move when the assistant's replies do.

Each flagged item comes with its PASS count out of five, in id order, and the rule it is held to is printed beside the list.

[Example: flaky-items](../examples/flaky-items.py)

Few items flip on this set. The flagged items come to {{out:flaky-items:flagged items}} of the {{out:flaky-items:dev items compared (n)}} dev items compared. Both flagged items are worth reading.

On q-0047, the verdicts across its five replies are {{out:flaky-items:q-0047}}, so most of its replies passed. On q-0058, the verdicts are {{out:flaky-items:q-0058}}, so most of its replies failed.

One item is set aside rather than used. The item q-0043 is left out, since its verdict was unreadable in {{out:flaky-items:left out, unreadable verdict, q-0043}}. An unreadable sample is not a fail. It is a sample the example cannot read, so the item is neither flagged nor counted on that basis.

The rule is that a flagged item stays flagged, never edited or deleted. It stays in the set with the verdicts the judge gave. Editing it until the judge agrees more often would hide the very signal the flag exists to show. Deleting it would shrink the set and make the pass rate look steadier than it is. The flag does its work when someone reads it. A flagged item with one PASS in five is a question about the item, the rubric, the judge or the assistant's replies, and it should be looked at before the next change is judged on it.

The count is small, and it describes this assistant, this judge and these dev items. It shows that few items flip in this set. It does not show that other assistants, sampling settings or judges flip as rarely. A team that changes any of them should run the variance set again before it trusts a low flip rate.

A flagged item can also move a paired difference from one run to the next. When a gate fails on a difference that depends on a flagged item, read the flag before the change.

**Working rule:** Flag an item whose verdicts differ across its samples, print its count beside the flag, and leave the item as it is. Report the flip rate with its denominator, and say that a low rate holds for this assistant, this judge and this set only.

## The evaluation's own tests {#the-evaluations-own-tests}

The evaluation is code, and its code can be wrong in ways that look like a result. A bug in the bootstrap, the verdict reader or the paired difference moves a number in the same way a change in the assistant would. So the evaluation has tests of its own, in a tests folder inside the book's library, and each module that the book adds brings its tests with it. The tests check the scoring code. They do not check the assistant. A passing test says that the code counts what it says it counts. It says nothing about whether the assistant answers well.

Those tests run in one process, and the outcomes are counted module by module. The example then prints pytest's exit code, from {{version:pytest}}. The [exit-code reference](https://raw.githubusercontent.com/pytest-dev/pytest/9.2.0/doc/en/reference/exit-codes.rst) lists 0 as every test collected and passed, and 5 as no tests collected. So a run that tests nothing shows up as 5, not as a silent pass.

[Example: own-tests-run](../examples/own-tests-run.py)

The table gives the outcome for each module, with what the module tests beside it.

| Module | What it tests | Result |
| --- | --- | --- |
| test_bench | The benchmark loaders and scorers | {{out:own-tests-run:test_bench}} |
| test_bias | The length bands, unreadable verdicts, the flip direction and the band gap | {{out:own-tests-run:test_bias}} |
| test_both_orders | The pairwise reader and both orders: the mapping back to the replies, and the four kinds | {{out:own-tests-run:test_both_orders}} |
| test_calibration | Judge-against-human counts, agreement, kappa, TPR, TNR and the corrected pass rate | {{out:own-tests-run:test_calibration}} |
| test_calibration_bootstrap | The crossover point and the bootstrap interval of the corrected pass rate | {{out:own-tests-run:test_calibration_bootstrap}} |
| test_contract | The reply and verdict formats that the judge and the assistant must keep | {{out:own-tests-run:test_contract}} |
| test_gate | The gate's rule: a fail only when the upper bound is below minus the threshold | {{out:own-tests-run:test_gate}} |
| test_guard | The decline guard's rule and its threshold, on hand-made rows | {{out:own-tests-run:test_guard}} |
| test_judging | Reading judge verdicts, and the paired difference type | {{out:own-tests-run:test_judging}} |
| test_stats | The printing helpers and the seeded bootstrap | {{out:own-tests-run:test_stats}} |
| test_support_verdict | The faithfulness verdict reader: SUPPORTED or UNSUPPORTED on the first line | {{out:own-tests-run:test_support_verdict}} |
| test_testset | Loading the test set, and the rules that look across items | {{out:own-tests-run:test_testset}} |
| test_variance | Per-item verdict counts over the variance set | {{out:own-tests-run:test_variance}} |

The totals come last: {{out:own-tests-run:total}}, and the exit code is {{out:own-tests-run:pytest exit code}}, the code for a run in which every collected test passed.

Read the table as a check on the instruments, not on the assistant. Run these tests first in the gate job, so that a broken scorer stops the job before it reads a pass rate. Nothing that varies between runs is printed: no timings and no paths. A reader can rerun the code and compare the output line for line.

**Working rule:** Run the evaluation's own tests before any run that reads a number, and treat exit code 5 as a failure, not a pass. A failing test in the scoring code means the numbers are not yet trustworthy, whatever they say.

## Running it as a framework task {#running-it-as-a-framework-task}

Teams that already use an evaluation framework can map the parts of this book onto its words, and it helps to see the mapping once. The example here is Inspect AI 0.3.291, dated 17 November 2026 in [its changelog](https://raw.githubusercontent.com/UKGovernmentBEIS/inspect_ai/0.3.291/CHANGELOG.md). A task, in the Inspect evaluation framework, is the definition of one evaluation: a dataset of test items, a solver that produces the model's answers and a scorer that grades them. [The framework's documentation at that version](https://raw.githubusercontent.com/UKGovernmentBEIS/inspect_ai/0.3.291/docs/tasks.qmd) calls it a recipe for an evaluation, and gives those three parts as the minimum. On that reading, the test set is the dataset, with one sample per item. The assistant's path of retrieving and then answering is the solver, and the checks and the judge make up the scorer. The book does not run that mapping, and it does not claim to. Instead, it keeps its own setup. In this book, the example environment is the one set of files, with pinned package versions, that the code examples in every chapter share. The replay model, the checks and the gate are therefore the same code in every chapter. This chapter describes where each part would go, so that a reader on a framework can move the parts over while the book's examples stay as they are.

**Working rule:** When you map an evaluation onto a framework, name the framework's version and the date of its documentation. Keep the test set, the checks and the replay model as the files the book's examples run, and treat the map as a reading of the documentation until someone runs it.

## Variants on traffic {#variants-on-traffic}

Offline, the test set and the replayed answers can say which variant is better on the items the team wrote. Once the assistant is live, a team may want to compare two variants on real questions, such as two prompts or two models, each sent to a share of users. That is a comparison, and it is only as good as the way users were assigned to the variants. If the people who see one variant are the ones who ask harder questions, the difference reflects them and not the variant. Random assignment, and an interval read the way the rest of this chapter reads one, are what turn a live comparison into a test. Kohavi and colleagues' guide, which [chapter 10](declining-when-the-docs-dont-say#what-to-accept) cites, recommends deciding the power and the effect to detect, and estimating the variability, before the test starts. Without that, a live comparison is a list of who saw which variant. A team that does test variants on live traffic can go on to *Experimentation and A/B Testing*, whose chapter on [testing many metrics and variants at once](https://rollingedition.com/experimentation-and-ab-testing/s/test-many-metrics-and-variants) covers several variants and guardrails, and whose chapter on [testing model-backed features](https://rollingedition.com/experimentation-and-ab-testing/s/test-model-backed-features-and-make-the-call) sets offline accuracy against the online effect.

The feedback table in this section is not traffic. Its rows are generated. Each dev item's vote is drawn from a stated model with a fixed seed. An answer is right with probability 0.85. A user who sees a wrong answer gives a thumbs-down with probability 0.5 and a thumbs-up with 0.05. A user who sees a right answer gives a thumbs-down with 0.03 and a thumbs-up with 0.15. Most items get no vote at all. Whether each answer was right is drawn and then dropped, as it would be in a real log, so the table holds only the votes. It is a teaching device, and its figures are what the stated model produces. They say nothing about this assistant.

[Example: feedback-table](../examples/feedback-table.py)

Under the stated model, only {{out:feedback-table:items with a vote}} of the {{out:feedback-table:dev items}} dev items get a vote, and {{out:feedback-table:items nobody voted on}} get none. So the table says little about the other items.

A vote is not a correctness label, and this table shows why. Under the stated model, answers are right 85% of the time, yet most votes are thumbs-down, because a wrong answer draws a vote far more often. Among the votes cast, thumbs-down is {{out:feedback-table:thumbs-down among those who voted}}. Thumbs-up is {{out:feedback-table:thumbs-up among those who voted}}.

A table of votes can show the share of each kind of vote, among the votes cast, with the count beside it, and the example's last lines say exactly that. It cannot show whether a thumbs-up answer was right, since the table has no column for correctness. It says nothing about the items nobody voted on, and a vote comes from someone who chose to vote on what they chose to read.

Joachims and colleagues studied clicks on search results in 2005 and found them informative but biased, so a click is not an absolute judgment of relevance. They report that relative preferences derived from clicks are reasonably accurate on average, [in their paper on interpreting clickthrough data](https://www.sigir.org/wp-content/uploads/2017/06/p003.pdf). This book uses that finding as an analogy only, and it is the book's own reading. A thumbs-up is a vote, not a label. A right answer can still draw a thumbs-down, and the table has no way to tell which votes those are.

Two groups of users are compared differently from the paired items above. Each user sees one variant, so the two groups are separate, and the interval for their difference is a different calculation from the paired one this chapter uses. [Chapter 8](intervals-and-sample-size#paired-comparisons) covers the paired comparison this chapter uses. It does not cover an interval for two separate groups.

A vote table also cannot compare variants unless each vote is tied to the variant the user saw. This table has no variant column, so it cannot compare anything. A live comparison would need that column, the random assignment above, and an interval. If few items get a vote, as in this generated table, the interval would be wide, and most items would have no vote to compare.

Before a real vote table could be trusted, it would need three things. Each vote would need to be tied to the variant the user saw. The share of items that get a vote would need to be reported with its count, since a table of votes speaks only to the items that were voted on. And a sample of its votes would need checking against correctness, so that a thumbs-up or a thumbs-down can be read against what it is meant to measure.

The book's parts add up to an evaluation for a feature of your own. A labelled test set comes first ([chapter 3](build-the-test-set)), then checks in code ([chapter 4](checks-in-code)). A judge with a rubric and a measured error follows ([chapter 5](a-judge-with-a-rubric), [chapter 6](calibrate-the-judge)). A comparison reports its interval and n ([chapter 8](intervals-and-sample-size)), and the gate in CI reads all of it. [Chapter 7](when-the-judge-stops-being-reliable) says where the judge stops being reliable. [Chapter 9](grounded-answers) and [chapter 10](declining-when-the-docs-dont-say) apply the same counts to grounding and declining.

The book leaves three subjects to others. [*A Primer on Search Relevance*](https://rollingedition.com/primer-on-search-relevance/) covers ranking metrics. [*Agent Harnesses*](https://rollingedition.com/agent-harnesses/) covers tasks that take several steps. *Observability for LLM Applications* covers tracing one request through retrieval and the model, and counting what each request costs. It is planned, so it is named here and not linked.

**Working rule:** Don't compare variants from traffic without random assignment and the variant recorded beside each vote or reply. Read a vote table as a share of the votes cast, with its count, and never as a measure of correctness.
