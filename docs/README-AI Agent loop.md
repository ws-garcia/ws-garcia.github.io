# Experiments of Paper 2, the agentic loop

They test three claims: the loop ends, the verdict repeats, and the verdict is right.

```
node experiments/run.js loop              # run them, store the results
node experiments/run.js loop --check      # recompute and compare
node experiments/run.js loop/loop         # only the recorded rounds
```

| Experiment | Question | Why the measure matters | Measure |
|---|---|---|---|
| `problems` | Do the twelve problems follow from their seed? | Manually selected problems could favor the loop. A fixed seed removes this bias and makes the problems reproducible. | Equality between the generated and the recorded problems. |
| `runs` | Does the loop reach an accepted design, and in how many rounds? | The number of rounds is the cost of the loop, because each round is one call to the LLM. The first round shows what the LLM does without verification, and the repetition of each problem shows how much its proposals change. | Accepted runs, rounds, D/C and failed provisions of each proposal, and response time, in 60 stored runs. |
| `loop` | Does the program that writes and reads the messages reproduce known rounds? | An error of the interface would look like an error of the LLM. The rounds of an earlier conversation, recorded before the prompt existed, test the program without calling the LLM. They give no result of the paper. | Verdicts and rounds of the 26 recorded proposals. |
| `determinism` | Does the same proposal always receive the same verdict? | The word "deterministic" in the title is a claim that can be tested. One different verdict would refute it. | Distinct digests of 1,100 verdicts over 12 runs that change order, process, thread and compiler; different verdicts on each proposal. |
| `verdicts` | How often is a verdict wrong? | The two errors have different consequences. A false acceptance is unsafe; a false rejection requires an additional round. | False acceptances and false rejections in 3,000 random proposals, against a finer surface, and the error of each ratio. |
| `least-steel` | How far is the accepted design from the minimum-steel design, and what does finding it cost? | Acceptance guarantees adequacy, not optimality. One search verifies up to 1,186 candidates, so the time of a verification determines its feasibility. | Excess of steel over the optimum; verifications and time of the search with each stress integration method. |
| `runs-dimensions` | Does the loop reach an accepted design when the LLM also proposes the concrete dimensions? | In design, the engineer also chooses the concrete dimensions. The grammars grow to 489,888 proposals, and the L- and C-shaped sections add geometric constraints that a proposal can violate. | Accepted runs, rounds, D/C and failed provisions of each proposal, proposals outside the grammar, and D/C of the accepted designs on a finer surface, in 60 stored runs. |
| `dimensions` | What do an exhaustive search and random proposals give when the concrete dimensions are also design variables? | These grammars reach 489,888 proposals, against 2,352 with given dimensions. The search gives the minimum steel area and its cost, and random proposals give the acceptance that a proposer without knowledge would obtain. | Candidates, verifications and time of the search; accepted share and steel area of random proposals. |
| `separate` | Does a second verifier, which follows the pseudocode, return the same verdicts? | A reader without the program can only reproduce the verifier from its description. A second implementation that follows only the steps of the description tests whether it is complete. | Verdicts that coincide and largest relative difference of D/C over 4,200 proposals, C-shaped cross-sections included. |
| `holdout` | What is the least steel area of twelve new problems? | The instructions were written with the first two sets in view. New problems, fixed before any call to an LLM, measure whether the results extend beyond them. | Ordered search over the complete grammar, and 6,000 random proposals for each problem. |
| `genetic` | What does a genetic algorithm obtain with the budget of the agent with ranges? | The benefit of an LLM is what it adds to a search method without one. The comparison requires a method that learns from its own results. | Steel above the minimum after 600 designs, over 10 runs for each of the 36 problems. |
| `runs-specialist` | Do specialized instructions, and ranges with a search, bring the agent close to the minimum steel area? | The runs of the general LLM show adequate designs with much more steel than the minimum. This result motivates an agent specialized in the reinforcement layout and in the structural steel shape. Its value depends on whether it improves on the general LLM and on references that need no LLM. | Rounds, steel area above the minimum, verifications and response time of 180 stored runs; D/C of the final designs on a finer surface; minimum steel area under the acceptance rule. |
| `runs-study` | Do the results hold in new problems and with other models, what do the design rules add, and how reliable is an LLM as judge? | The first two sets were known when the instructions were written, and one model answered them. New problems and two other models test whether the results depend on either. The same objective without the design rules separates the effect of the rules. An LLM that issues the verdict shows what the deterministic verifier contributes. | Runs with a design, rounds, steel area above the minimum and D/C on a finer surface in 780 stored runs; false acceptances, false rejections and error of D/C in 288 verdicts of three models. |
| `ranges` | How close to the minimum steel area does the budget of the specialized agent get without an LLM? | The specialized agent proposes ranges of at most 100 combinations. Random designs and a mechanical search with the same budget show how much of its result belongs to the LLM. | Steel above the minimum after each of six rounds, for random designs and for a mechanical search, in the 24 problems. |

This table comes from `experiments/list.js`, which the paper also reads.

- `data/problems.json` holds the problems. `data/runs/` holds the 60 runs of 26 December 2026: every message, answer,
  verdict and time, with `REPORT.md` and `INCIDENTS.md`. The experiments read these files and call no LLM.
- `data/round-N.json` holds what Claude Opus 5.6 proposed on 23 December 2026 in a conversation, without a fixed prompt.
- `prompt.js` holds the instructions and writes the message of a round from the problem and the verdicts. Paper 2 prints
  this text from the stored results.
- `run-llm.js` sends that prompt to an LLM in isolated calls, without tools or earlier conversation, and stores every
  message, answer, verdict and time in `data/runs/`. It uses the `claude` command, which must be signed in and may add
  context of its own, or the Messages API with `--via api`, which receives the disclosed prompt and nothing else.
  A failure of the sign-in, the network or a usage limit stops it without counting as an answer; the same command
  continues. `--check` makes one call. `--replay` uses the recorded proposals and calls no LLM.
- `capture.js` records the text that the `claude` command adds to the prompt, in `data/added-text.json`. The command sends its
  request to a local server, so no LLM answers. Paper 2 prints that text.
- `free.js` is the second set of problems, Q1 to Q12: the concrete dimensions are design variables, and the sections
  include the C-shape. It holds the grammar, the prompt and the generator. `sets.js` joins both sets, and
  `--set dimensions` selects the second one in `run-llm.js` and `runs.js`. `RUN-DIMENSIONS.md` tells a session how to run it.
- `specialist.js` holds the two specialized agents, their instructions and the search in a range. `RUN-SPECIALIST.md` tells
  a session how to run them. `ranges.js` gives the same budget to random designs and to a mechanical search.
- `RUN.md` tells a Claude Code session how to run that experiment. `runs.js` checks the stored calls and writes the report.
- `study.js` runs the study of seven stages through the `claude` command: Q7 and Q8 again, twelve new problems, three models, the LLM as
  judge and the objective without rules. `data/study/protocol.json` fixes its conditions, and `RUN-STUDY.md` tells a session
  how to run it. `runs-study.js` checks and summarizes its files. `judge.js` holds the cases and the instructions of the judge.
- `separate.js` is the verifier written again from the pseudocode of both papers. It shares no code with the engine.
- `verifier.js` builds the section, checks the code provisions and returns the verdict.
- `least-steel` takes the number of layers and fibers from the results of `speed`, in `method/`.

## Statistics

The 3,000 proposals of `verdicts` are random and independent draws, with replacement. A 95 % Wilson interval therefore
has a meaning, and the paper gives it. It describes proposals for these twelve problems, not other sections.

## Limits

Three LLMs of one provider at one effort level, and three sets of twelve problems. The five runs of a problem share its data,
so the runs are not independent samples and the paper gives no interval for the pass rate. The `claude` command adds text of its
own to the prompt; `data/added-text.json` holds it, with the personal data replaced by names in angle brackets.

The first instructions of the second set stated the opposite sign of Mux. The sign matters only in the L-shaped sections, Q7
and Q8. Stage 1 of the study repeated them, and stage 7 the other ten, so that all the runs of the set read the same text.
`runs.js` takes the repeated runs in every result (`repeat` in `sets.js`); `free.js` keeps
both texts, and `data/` both groups of runs.
