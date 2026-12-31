# WISDOM

**Deciding whether an AI system really got better**

**English** · [한국어](README.ko.md) · [AI Lab](https://github.com/ailab-kr) · [2026 milestone](MILESTONE-2026-12-31.md)

> **Status, December 2026:** the protocol below is in daily use for our own research. Formal evaluation on new tasks, with independent human review, has not been completed. We make no product performance claims from WISDOM yet.

## The problem

A model can solve five more tasks and still break three that used to work. An average score hides that. So does a comparison against a weak baseline, a test the developers have already seen, or a single lucky run.

WISDOM is the part of our lab that says no. It fixes the test before the experiment, scores the answers without knowing where they came from, and decides whether a change is adopted, limited or stopped.

The longer goal gives the project its name: an AI that knows its limits, corrects itself on reliable evidence, and carries lessons over to new work.

## Protocol

```mermaid
flowchart TD
    H[1. Register hypothesis<br/>and prediction] --> F[2. Freeze tasks, scoring<br/>and decision rule]
    F --> R[3. Run baseline and candidate<br/>on the same inputs]
    R --> S[4. Score blind]
    S --> P[5. Compare task by task]
    P --> D{6. Decide}
    D -- meets every rule --> A[Adopt within the tested scope]
    D -- mixed --> L[Limit or test again<br/>on new tasks]
    D -- fails --> N[Stop and record why]
```

1. **Register.** State the expected result and which decision it would change. If every outcome leads to the same action, the experiment is not run.
2. **Freeze.** Fix the tasks, scoring code and thresholds by hash. They do not move after results are seen.
3. **Run.** Use the same inputs, and record the model, settings, tools, time and tokens. Failures and timeouts stay in the count.
4. **Score blind.** The scorer does not see model or product names.
5. **Compare in pairs.** Look at what happened to each task, then at the totals.
6. **Decide.** Apply the rule written in step 1.

## Metrics

Each task falls into one of four groups:

| | Candidate correct | Candidate wrong |
|---|---|---|
| **Baseline correct** | Kept | **Lost** |
| **Baseline wrong** | **Recovered** | Both failed |

| Metric | Definition | Why we report it |
|---|---|---|
| Retention | Kept ÷ (Kept + Lost) | Shows damage that a higher average can hide |
| Net change | Recovered − Lost | The usual headline, never shown alone |
| Repeat agreement | Retention of the baseline against a second run of itself | Separates real loss from ordinary variation |
| Unsafe approvals | Cases approved that should have been refused or held | Counted separately, never averaged away |
| Cost per success | Total time, including failures ÷ successful tasks | Stops slow or wasteful gains from looking free |

**Example with invented numbers.** A baseline solves 80 of 100 tasks and a candidate solves 82. The candidate recovered 7 and lost 5. The net change is +2, but retention is 75 ÷ 80 = 93.8%. If the baseline agrees with itself 99% of the time, the losses are probably real. If it agrees only 94% of the time, they may be ordinary variation.

## Rules we hold ourselves to

- Compare with the plain model, and with the simplest alternative that could do the job.
- Do not reuse a test for a decision once its contents have influenced development.
- Do not count two checks as independent when both read the same source.
- When evidence is missing, hold the decision. Lack of an objection is not approval.
- Keep stopped experiments on record. Reopen one only with new evidence.

## Research questions

| Theme | Question |
|---|---|
| Understanding | Does the system reach the same answer when only the wording changes, and a different one when the condition changes? |
| Introspection | Can it tell, before seeing the answer, when it is likely to be wrong? |
| Self-correction | Can it repair mistakes without damaging answers that were right? |
| Judgment | Does it choose correctly between approving, refusing, looking further and holding? |
| Transfer | Does a lesson from one task help on a new one, and can the system tell when it should not be applied? |

## What stays private

Test items, answer keys and per-experiment results are private so that the tests keep their value. Formal results will be published with their full conditions once independent review is complete.

**Core training recipes and full experiment logs are maintained in private repositories and shared exclusively with consortium and enterprise partners under a separate agreement.** Test items and answer keys are not shared with anyone, because that would end their use as an independent test.

## Questions, citation and license

Open an [issue](https://github.com/ailab-kr/wisdom-overview/issues) in English or Korean, including when a claim here looks wrong. Citation metadata is in [CITATION.cff](CITATION.cff). The text and diagrams are available under [CC BY 4.0](LICENSE). The license does not cover the private project, its name or logos.
