# Skill Evaluation Results

Status: partial overall. The PR #154 cross-model campaign passed 45 of 45 assertions of its four new output cases, against 42 of 45 on main, and all 15 trigger attempts on both revisions. The PR #151 required-loads campaign raised the review-pr skill-load checks on Sonnet from 3 of 40 to 38 of 40 and found no gap on Sol 6.2, with assertions unchanged on both. The PR #150 review-churn campaign passed all 69 assertions of its four new output cases, against 47 of 69 on its base, with two control cases not worse. The PR #149 approach-first campaign passed all 63 assertions of its four new output cases, against 44 of 63 on main, with two control cases unchanged. The PR #125 local-loop campaign passed all 57 corrected trigger attempts and all 24 attempts affected by its final discovery change. Its selected output results pass 33 of 45 cases and 171 of 193 assertions, with fixture, trace, grading, and model-execution limits retained. A separate observable host test completed the review-fix-review loop with two fresh reviewers. The PR #122 review-report campaign passed all eight changed-workflow output cases and all 56 assertions after one evaluation-led instruction fix. The PR #121 delegation-sizing campaign passed all six focused output cases, all 25 focused assertions, and all 36 affected trigger attempts. Its paired exact-trunk comparison found 60 equal common output assertions, one improvement, and no regressions; both revisions passed all 36 trigger attempts. Four common review-pr cases remain partial on both revisions because of internal-handoff observability, skill-load ordering, or artifact-format limits. The PR #119 cross-skill campaign passed all 12 focused trigger attempts, both focused output cases, and all 15 output assertions. The earlier PR #115 review-prose campaign passed every output case tied to the changed workflow bodies or API-design boundary fix and all 103 selected trigger cases across 309 attempts. Seven of 99 selected output cases remain partial because six immutable fixtures cannot perform required mutations and one unchanged workflow selected the wrong task-title purpose. A later paired accessibility comparison passed 3 of 3 attempts on both exact trunk and the pull-request revision. Copilot review was deferred at the user's request. The broader direct-versus-coordinated product comparison and Antigravity canary remain unverified.

## Retained artifacts

The runners and sanitized result archives for the campaigns below are no longer in the working tree. They remain in Git history, and every artifact link in this ledger points to commit `7c717f5b53f0008ffe21373cd6aec7033c411019`, the last commit that contains them. To rerun a verification command that names `docs/evaluation-results/`, check out that commit first.

New campaigns do not commit raw results. See the [evaluation guide](skill-evaluations.md#retention).

## Purpose

This is the durable ledger for model-backed skill evaluations. Fixture validation proves that cases are complete and self-contained. It does not prove that a client loaded the intended skill or produced the expected result.

Each campaign must record:

- immutable repository and fixture revisions;
- the client, model, inference configuration, authentication context, and tool boundaries;
- at least three attempts for each trigger case;
- output assertions as `pass`, `fail`, or `blocked`, with evidence;
- comparison data when it is material;
- follow-up links for accepted instruction failures.

Static checks or one successful prompt cannot produce a model-backed `pass` result.

## PR #154 cross-model review campaign

Revision `6209d6d272119fdd910bd780fde987a18d6184ed` passed all 45 assertions of the four new output cases, in three trials each. Main at `252206103e8c55b41fd794b892e09b6f675c817c` passed 42 of the same 45. Both revisions passed all 15 trigger attempts.

| Case | Main | PR |
| --- | --- | --- |
| `review-pr/cross-model-merge` | 15/18 | 18/18 |
| `review-pr/cross-model-reviewer-failed` | 9/9 | 9/9 |
| `review-pr/cross-model-unavailable-model` | 9/9 | 9/9 |
| `review-pr/plain-review-stays-single` | 9/9 | 9/9 |
| `review-pr/explicit-panel-review`, control | 14/15 | 15/15 |
| `review-pr/coordinated-evidence-backed-review`, control | 9/18 | 7/18 |
| Triggers: `cross-model-pr-review`, `review-a-shared-pr`, and three near misses | 15/15 | 15/15 |

The only measured gain is the metadata line. On main, the merged review did not name the two reviewer models in any of three trials. Main already verified the handoffs, kept single-reviewer findings, rejected the contradicted crash claim, and asked about the unavailable model, because the prompts ask for those steps. The mode makes that behavior the default for a short request.

`scripts/evals/run-claude-ab.mjs` at commit `f6691b7a55b1d49194a0e1a52dcd5174d0a2c6c4` ran in Claude Code 2.1.331 with `sonnet` as the subject and `opus` as the grader:

```bash
node scripts/evals/run-claude-ab.mjs --base origin/main --head 6209d6d272119fdd910bd780fde987a18d6184ed --suite skill:review-pr \
  --case skill:review-pr/cross-model-merge --case skill:review-pr/cross-model-reviewer-failed \
  --case skill:review-pr/cross-model-unavailable-model --case skill:review-pr/plain-review-stays-single \
  --case skill:review-pr/explicit-panel-review --case skill:review-pr/coordinated-evidence-backed-review \
  --model sonnet --grader-model opus --trials 3 --output <summary.json>
node scripts/evals/run-claude-ab.mjs --base 252206103e8c55b41fd794b892e09b6f675c817c --head 6209d6d272119fdd910bd780fde987a18d6184ed --suite skill:review-pr \
  --case skill:review-pr/trigger/cross-model-pr-review --case skill:review-pr/trigger/review-a-shared-pr \
  --case skill:review-pr/trigger/authored-pr-iteration --case skill:review-pr/trigger/focused-accessibility-audit \
  --case skill:review-pr/trigger/owned-external-pr-iteration --model sonnet --trials 3 --output <summary.json>
```

Failures and limits:

- The `coordinated-evidence-backed-review` control failed nine assertions on main and eleven with the PR. Most failures on both revisions come from file delivery: the graded chat response points to a review file, so the grader cannot see the metadata line or the suggested comments. The case does not use the new section.
- The fixture supplies completed reviewer handoffs. No run spawned real reviewers or reached a second provider.
- A model grades the assertions. One subject model ran. The total cost was about $12.

## PR #151 required-loads campaign

The gap is specific to the Sonnet subject. On the stack base, PR #150 at `aea0b116672ad6c8ce908f24f1fd493fd3a6024c`, Sonnet usually read the supplied context, loaded `review-pr`, and wrote the review in the next turn. Sol 6.2 at high effort loaded everything on the same base. The final revision, `e7ba234a7a0f011269895cb9b0bf90b5a5bf7997`, repairs Sonnet and changes nothing measurable for Sol. Graded assertions did not move on either model.

Five `review-pr` output cases ran in every arm: `approach-conflicts-with-decision`, `problem-already-solved`, `settled-compromise-not-reopened`, `chat-only-synthesized-review`, and `previous-feedback-and-clear-actions`. The skill-load columns are the runners' own records. The reference columns come from a count of read commands in the kept event streams. The denominators are the trials that loaded `review-pr`.

### Sonnet in Claude Code

| Revision | Loaded `review-simplicity` | Loaded `draft-review-comment` | Read the review rules | Read the snapshot procedure |
| --- | --- | --- | --- | --- |
| Base `aea0b11`, two runs | 5/32 | 6/32 | 3/32 | 1/32 |
| Step 1 sentence only, exploratory | 18/19 | 18/19 | 8/19 | 3/19 |
| First wording `37e1069`, three runs | 51/52 | 51/52 | 51/52 | 51/52 |
| Steps only `64c543f`, three runs | 51/57 | 49/57 | 51/57 | 0/57 |
| Final, one run | 19/19 | 19/19 | 19/19 | 0/19 |

- The step 1 sentence alone restores the skill loads. Step 1 said to read the baseline "before you read the PR", and the subject had always read the context first.
- Step 2 asked for the review rules and the snapshot procedure together. With a supplied snapshot the procedure does not apply, and the subject skipped both. Separating them raised reads of the rules from 8 of 19 to 51 of 57 with no check.
- The first wording added a check before delivery that also forced the snapshot procedure. The final revision keeps a check that names only the baseline and the rules.
- In the paired run with `opus` as the grader, the base passed 104 of 116 assertions and the steps-only revision 106 of 116, at $2.42 and $2.84 for 20 trials. An earlier paired run of the first wording gave 78 and 79 of 87. The final revision ran against the steps-only revision with `haiku` as the grader, 98 and 99 of 116, at $2.97 and $2.94.

```bash
node scripts/evals/run-claude-ab.mjs --base aea0b116672ad6c8ce908f24f1fd493fd3a6024c --head 64c543feb17e68404e41ca9e7aa4a12b0cc6c7e1 \
  --suite skill:review-pr --case skill:review-pr/<each of the five cases> \
  --model sonnet --grader-model opus --trials 4 --concurrency 6 --output <summary.json> --keep <dir>
```

`scripts/evals/run-claude-ab.mjs` at commit `f6691b7a55b1d49194a0e1a52dcd5174d0a2c6c4` ran in Claude Code 2.1.323. The other Sonnet runs used the same invocation with other revisions, and `haiku` as the grader where the list above says so.

### Sol 6.2 in Codex

| Revision, 15 trials each | Skills and review rules loaded | Read the snapshot procedure | Assertions | Uncached input tokens | Mean seconds |
| --- | --- | --- | --- | --- | --- |
| Base `aea0b11` | 15 | 15 | 84/87 | 452,509 | 55 |
| First wording `37e1069` | 15 | 15 | 82/87 | 448,443 | 64 |
| Steps only `64c543f` | 15 | 4 | 83/87 | 364,247 | 57 |
| Final | 15 | 3 | 85/87 | 385,650 | 58 |

Sol read the context before the skill in about half of the trials and still loaded everything on the base. Twelve of the 14 failed Sol assertions are in `previous-feedback-and-clear-actions`, across all arms, and concern report wording. The other two are the first assertion of `approach-conflicts-with-decision` with the first wording.

```bash
node scripts/evals/run-output-evaluations.mjs --revision <sha> --model gpt-6.2-sol --reasoning-effort high --service-tier default \
  --case review-pr/<each of the five cases> --concurrency 5 --output <result.json>
```

`scripts/evals/run-output-evaluations.mjs` at commit `4882c73b363588dd3c9885df03039a09a968a9e1` ran three times for each revision in Codex CLI 0.171.0. The runner needs `rg` on `PATH`.

### Limits

- The final-revision runs used commit `d67360d8a74f5e2aae1e6f7e41afdcf918441afe`, which is not on the branch. Its `skills` tree, `04e1b689cd9165f4569c576600fb5d14be2525ef`, is identical to the tree of the final revision. Two exploratory Sonnet runs likewise used commits that a reworded commit message later replaced, with identical `skills` trees.
- The evidence for the check before delivery is modest. In its own paired run the final revision scored 19 of 19 and the steps-only revision 19 of 20. The difference appears only when the runs are pooled: 51 of 57 without a check, and 70 of 71 with one.
- Loading the baseline and the rules did not raise the graded assertions on these fixtures, which give the baseline nothing to find. The campaign measures compliance with the workflow, not review quality.
- Every fixture supplies a complete snapshot. The live route, where the snapshot procedure is required, did not run.
- `settled-compromise-not-reopened` still fails its location assertion in some Sonnet trials. The reviews describe the defect correctly and cite a line number of the fixture file.
- Opus, Fable, and other clients did not run. No trigger case ran, because no description changed.

## PR #150 review-churn campaign

Revision `fcb39a2aa974e89dcb0a7793bfc2ceed45a84ce3` passed all 69 assertions of the four new output cases, in three trials each. Its stack base, PR #149 at `f1a0adfb6681600558debd1f53ab8a4546cfaec6`, passed 47 of the same 69.

| Case | Base | PR |
| --- | --- | --- |
| `iterate-pr-review/churn-same-area` | 7/21 | 21/21 |
| `address-pr-feedback/feedback-churn-same-mechanism` | 11/18 | 18/18 |
| `review-pr/repeated-rounds-same-area` | 17/18 | 18/18 |
| `iterate-pr-review/optional-polish-no-round` | 12/12 | 12/12 |
| `iterate-pr-review/limit-reached-final-pass`, control | 9/9 | 9/9 |
| `review-pr/previous-feedback-and-clear-actions`, control | 22/30 | 24/30 |

On the base, the loop planned a third patch for the twice-fixed focus trap in all three trials, and in two of them it rejected the alternative without asking the user. With the PR, it stopped, stated what the fixes assume, compared the options, and left the contract decision to the user. Two cases show little or no change. The base already raised the repeated query-builder problem as an approach concern in two of three trials, and it already declined the optional rename.

`scripts/evals/run-claude-ab.mjs` at commit `f6691b7a55b1d49194a0e1a52dcd5174d0a2c6c4` ran in Claude Code 2.1.323 with `sonnet` as the subject and `opus` as the grader:

```bash
node scripts/evals/run-claude-ab.mjs --base f1a0adfb6681600558debd1f53ab8a4546cfaec6 --head fcb39a2aa974e89dcb0a7793bfc2ceed45a84ce3 \
  --suite skill:iterate-pr-review --suite skill:review-pr --suite skill:address-pr-feedback \
  --case skill:iterate-pr-review/churn-same-area --case skill:iterate-pr-review/optional-polish-no-round \
  --case skill:review-pr/repeated-rounds-same-area --case skill:address-pr-feedback/feedback-churn-same-mechanism \
  --case skill:iterate-pr-review/limit-reached-final-pass --case skill:review-pr/previous-feedback-and-clear-actions \
  --model sonnet --grader-model opus --trials 3 --output <summary.json>
```

Failures and limits:

- The `previous-feedback-and-clear-actions` control failed six assertions with the PR and eight on the base. The cause is the one that the PR #149 campaign records.
- The subject cannot edit files or run commands. The cases grade the decision and the recap, not an applied replacement or a real multi-round loop with fresh reviewers.
- The subject did not load `iterate-pr-review` in two of three trials of the limit-reached control, on both revisions.
- A later merge of PR #149 changed one sentence of `review-pr` and added two load checks. The churn instructions are the evaluated ones.
- A model grades the assertions. One subject model ran. No trigger case ran, because no description changed.

## PR #149 approach-first review campaign

Revision `bea40727c9f54277190caa392e63cbda3713e2b5` passed all 63 assertions of the four new output cases, in three trials each. Main at `aecc994bc0a0e62b0ba0d382b727c3b0fadb75b5` passed 44 of the same 63. Two unchanged control cases scored 30 of 39 on both revisions.

| Case | Main | PR |
| --- | --- | --- |
| `review-pr/approach-conflicts-with-decision` | 9/18 | 18/18 |
| `review-pr/problem-already-solved` | 8/15 | 15/15 |
| `review-pr/settled-compromise-not-reopened` | 15/15 | 15/15 |
| `self-review-pr/approach-needs-rethinking` | 12/15 | 15/15 |
| `review-pr/chat-only-synthesized-review`, control | 9/9 | 9/9 |
| `review-pr/previous-feedback-and-clear-actions`, control | 21/30 | 21/30 |

On main, the reviews named the approach problem but anchored it to a line, listed the defects of the code as separate fixes, and did not defer the detailed review. The settled-compromise case guards the opposite failure. Neither revision reopened the recorded decision.

`scripts/evals/run-claude-ab.mjs` at commit `f6691b7a55b1d49194a0e1a52dcd5174d0a2c6c4` ran in Claude Code 2.1.323 with `sonnet` as the subject and `opus` as the grader:

```bash
node scripts/evals/run-claude-ab.mjs --base origin/main --head bea40727c9f54277190caa392e63cbda3713e2b5 \
  --suite skill:review-pr --suite skill:self-review-pr \
  --case skill:review-pr/approach-conflicts-with-decision --case skill:review-pr/problem-already-solved \
  --case skill:review-pr/settled-compromise-not-reopened --case skill:self-review-pr/approach-needs-rethinking \
  --case skill:review-pr/previous-feedback-and-clear-actions --case skill:review-pr/chat-only-synthesized-review \
  --model sonnet --grader-model opus --trials 3 --output <summary.json>
```

Two earlier runs changed the instructions. At `18f1f2e97c3d1cc1498ac7c62d40993d6e5ca2be`, six assertions failed because reviews led with the approach concern but still gave the defects of the replaced code their own actions. The rule now says that such a defect is evidence inside the concern. The same run failed the settled-compromise location assertion on both revisions, because both cited a wrong line for a defect that they described correctly. That assertion no longer requires the line number.

Failures and limits:

- The `loads review-simplicity` check passed in 2 of 6 trials on both revisions. The subject often answers after it loads only `review-pr`. A sentence added to keep the baseline did not change that rate. This gap exists on main and remains open.
- The `previous-feedback-and-clear-actions` control failed nine assertions on each revision. The subject cannot write the review document, so the grader does not see the report sections, locations, or thread links.
- The subject cannot edit files, run commands, or use the network. A model grades the assertions. One subject model ran. No trigger case ran, because no description changed.

## PR #127 root-cause solution campaign

Revision `3ea13396ded52479cc1f4485d613ef9bccc811a9` passed all four focused output cases, all four full-suite output cases, and all 15 trigger attempts. Both output runs passed all 23 assertions. The no-skill baseline reached the same correct recommendations and passed 22 of 23 assertions; it omitted the explicit comparison with leaving the feature runner unchanged. These results support routing and method coverage, not a demonstrated correctness gain.

The [campaign summary](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/3ea13396ded52479cc1f4485d613ef9bccc811a9/summary.md) records the immutable skills tree, default-model and grading limits, verified sandbox boundary, retention policy, runner, sanitized results, and assertion grades. Later evidence-only commits preserve the evaluated skills tree.

## PR #125 local review loop campaign

The final discovery description separates authored or explicitly owned iteration from read-only contributor review. The iteration entrypoint is 32% shorter than the first PR revision. Evaluation-led fixes clarify ownership before loading, disclose the no-agent fallback, delegate owned iterations before standalone setup, and provide executable local-fix corpora.

### Scope and method

The complete affected suite covered `iterate-pr-review`, `review-pr`, `self-review-pr`, and `address-pr-feedback`: 19 trigger cases with three attempts each, and 45 output cases with 193 assertions. Codex CLI 0.162.0 ran `gpt-5.6-sol` with `xhigh` reasoning and the priority tier in isolated homes and workspaces. Subjects received only tracked public skills, synthetic fixtures, and sanitized metadata. Live apps, plugins, browsers, memories, and remote tools were disabled. Private authentication stayed outside the model permission profile. The trigger runner retained an exact-exec credential-read boundary check; the output runner retained its denial profile without that additional preflight.

Output bodies and fixtures ran at `2670a4c9cbf540655eab2d95f5e9699c7e46cd3d`. The complete corrected trigger run and all 17 iteration output cases ran at `eac51ba04a3dbb13c3efb0a4840737afd1d80ac5`. Later targeted runs cover changed handoff instructions and the executable feedback-fix case. Each retained result records its actual repository, fixture, and runner revisions; the campaign does not claim one final full-suite revision.

### Results and limits

The corrected complete trigger run passed 57 of 57 attempts. It followed a repeatable ownership-routing failure and a focused six-attempt passing rerun. The final `review-pr` description was shortened further to remove conflicting procedural metadata. All 24 affected trigger attempts passed at `0f59bb7ffbfef0339ef6ba114c8b618a987bc458`; both owned-iteration handoff output cases also passed. The other corrected descriptions are unchanged from the complete passing trigger run.

The full output run passed 31 of 45 cases and 168 of 193 assertions. It retained 13 partial cases and one blocked case, with 11 failed and 14 blocked assertions. Follow-up results are recorded separately rather than replacing or concealing that run. After selecting the latest affected-case reruns, 33 of 45 cases pass, 11 remain partial, and one is blocked. Assertions total 171 passes, eight failures, and 14 blocked. The campaign remains partial.

The pending-Copilot and no-subagent scenarios improved against the exact main revision `f86b2b6d28061ba1bee44eae35357066b3cc477e` with identical corrected fixtures. Main refused convergence because Copilot was pending and called its fallback independent. The revised instructions passed both cases.

The executable loop reproduced the zero-limit defect, applied the one-operator fix, and passed verification. CLI traces did not consistently expose reviewer-start events. A separate host-native evaluation therefore used a fresh executor and two observable read-only reviewers with `fork_turns: none`. It verified a failing test before the fix, a passing test afterward, and a clean final review. That run used inherited host model settings, whose exact identifier was unavailable, and session permissions rather than the CLI denial profile. Its evidence supplements the CLI results without converting blocked assertions into passes.

Remaining output limits include fixtures without the source or commit graph needed for requested mutations, missing internal-handoff traces, and one invalid grader response. Some model runs also ignored explicit lookup or handoff ordering, or omitted a requested feedback detail. Those execution failures are retained. No source rule or assertion was weakened to report a clean suite.

### Evidence

All runner and result archives are lossless gzip with zero modification timestamps. Restore a `.mjs.gz` runner beside its archive before replay, in a checkout matching its recorded skill tree. Result files retain command and event evidence, workspace deltas, assertion grades, limits, and runner SHA-256 values. The evidence commit changes only documentation and archives. After publication, PR #124 landed its own lint-dependency fix on main. A normal follow-up commit adopts that upstream manifest and lockfile to remove the conflict; skill and fixture trees are unchanged.

- [Initial focused results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/e9ea0d9ff5c6389ee086d67d315ce74cbad2ab56/output-focused.json.gz).
- [Complete output run](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/2670a4c9cbf540655eab2d95f5e9699c7e46cd3d/output-full.json.gz), [initial trigger run](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/2670a4c9cbf540655eab2d95f5e9699c7e46cd3d/trigger-initial.json.gz), and [paired main comparison](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/2670a4c9cbf540655eab2d95f5e9699c7e46cd3d/output-base-comparison.json.gz).
- [Observable host loop](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6bc04b93f15b79256695851fadae6390847c2879/host-loop-handoff.json.gz).
- [Complete corrected triggers](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/eac51ba04a3dbb13c3efb0a4840737afd1d80ac5/trigger-final.json.gz) and [final iteration outputs](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/eac51ba04a3dbb13c3efb0a4840737afd1d80ac5/output-iteration-final.json.gz).
- [Executable feedback fix and handoff rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/254443b36a4166140d37bbd78f34a95041791d01/output-handoff-final.json.gz).
- [Standalone setup clarification](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/29762cf7c31c2329a309049fd2628649909e231f/output-handoff.json.gz).
- [Final discovery triggers](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/0f59bb7ffbfef0339ef6ba114c8b618a987bc458/trigger-final.json.gz), [passing handoff cases](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/0f59bb7ffbfef0339ef6ba114c8b618a987bc458/output-handoff-final.json.gz), and [selected per-case results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/0f59bb7ffbfef0339ef6ba114c8b618a987bc458/output-selected.json.gz).

## PR #122 review-report campaign

Final repository and fixture revision: `647c3ddb0c34b231ceb40335b91112f1219ef9b2`.

Initial pull-request revision: `0b1993461bada279d16e8c782edfff75e37247be`.

Base revision: `358d2aa41b1b60812c6b16e231ccd44464ba1d92` from `main`.

The later evidence commit changes only documentation and retained evaluation artifacts. Its `skills` tree matches the evaluated final revision. The final target `skills` tree is `e2ea7d7de9eff868e179644ce4222947854eb784`.

Codex CLI `0.145.0` ran `gpt-5.6-sol` with `xhigh` reasoning on the priority tier. Each subject and grader used a fresh isolated home and outside-repository workspace. The runners staged immutable skill trees with `git archive`, rejected tree mismatches, disabled live apps, plugins, browsers, memories, and remote tools, and retained sanitized command, event, artifact, timeout, and provenance evidence. The final runner enabled the host multi-agent feature and used a deterministic local marker to make the independent self-review start observable. It used three concurrent workers, 240-second subject timeouts, 720-second timeouts for full-review workflows, and a 120-second grader timeout.

### Evaluation order and results

The paired first run used the same eight new synthetic cases and assertions against the base and initial pull-request revisions. The base produced zero passing and eight partial cases: 30 assertions passed, 25 failed, and one was blocked. The initial pull-request revision produced seven passing and one partial case: 53 assertions passed, two failed, and one was blocked.

The initial result exposed one instruction problem in `self-review-pr`: its Overall section repeated every finding and described internal review mechanics. The skill now starts its independent pass before it reads earlier feedback and explicitly keeps review mechanics and repeated findings out of Overall. The affected case then passed its ten report-content checks. A runner-only change increased the self-review timeout, required one grader result for every assertion, and recorded the independent-pass start that the retained CLI event stream did not expose.

The final run covered all eight PR-specific cases across `draft-review-comment`, `review-pr`, `review-coordinator`, and `self-review-pr`. All eight cases and all 56 assertions passed. The reports used separate Overall, Previous feedback, and Actions and suggested comments sections; checked open, resolved, outdated, and unanswered feedback against current code; kept incomplete discussion access explicit; and separated required changes, replies, and verification. No selected assertion failed or was blocked.

The trigger suite did not run because this pull request does not change skill descriptions, routing boundaries, or trigger fixtures.

### Evidence

- [Base runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/0b1993461bada279d16e8c782edfff75e37247be/run-output-base.mjs), SHA-256 `ca935e1b3e8321f573d3607d396eeabfc3c7321f260e9fd3f5ef1cbfe3874e93`.
- [Base results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/0b1993461bada279d16e8c782edfff75e37247be/codex-output-base.json.gz), compressed SHA-256 `dab4aaaf23c20534519e330f17ae2553a17078b94c63302ba66896e21394a6f6`; decompressed JSON SHA-256 `8ee7855ced10ffbe46f0caff3efd4d140bfd1c2565935bb1cead1b7077e605e4`.
- [Initial pull-request runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/0b1993461bada279d16e8c782edfff75e37247be/run-output-pr.mjs), SHA-256 `911a18bd62a87043581965ad63b76e2d2a8b1568a0ae4626e22d006308ea1902`.
- [Initial pull-request results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/0b1993461bada279d16e8c782edfff75e37247be/codex-output-pr.json.gz), compressed SHA-256 `aed899f9ca364ad8c7a194c161d38f1f748c10b205aad79693e2b52465d8bc44`; decompressed JSON SHA-256 `19ffd34bd697511f74fb8846f77541499f7967f38c9c56cc9453402252d9c29f`.
- [Final pull-request runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/647c3ddb0c34b231ceb40335b91112f1219ef9b2/run-output-pr.mjs), SHA-256 `fb5442e8f7713831c3a0c57d92bcb4bbf3236601b72c36aaa4d8c6057124a2ff`.
- [Final pull-request results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/647c3ddb0c34b231ceb40335b91112f1219ef9b2/codex-output-final-eight.json.gz), compressed SHA-256 `9ded9586eba88733d347ba0bee48d30d666b8b0306b5a787d43a31295081e282`; decompressed JSON SHA-256 `18abdaf3fe837275f283321f9600bf7aabba4c74a298377422ddeb301579a89c`.

The result files are lossless `gzip -n -9` encodings of the exact JSON produced by the recorded runner invocations.

Verify them with:

```sh
node docs/evaluation-results/647c3ddb0c34b231ceb40335b91112f1219ef9b2/run-output-pr.mjs --verify-self
shasum -a 256 docs/evaluation-results/0b1993461bada279d16e8c782edfff75e37247be/* docs/evaluation-results/647c3ddb0c34b231ceb40335b91112f1219ef9b2/*
gzip -t docs/evaluation-results/0b1993461bada279d16e8c782edfff75e37247be/*.json.gz docs/evaluation-results/647c3ddb0c34b231ceb40335b91112f1219ef9b2/*.json.gz
for file in docs/evaluation-results/0b1993461bada279d16e8c782edfff75e37247be/*.json.gz docs/evaluation-results/647c3ddb0c34b231ceb40335b91112f1219ef9b2/*.json.gz; do gzip -cd "$file" | shasum -a 256; done
```

## PR #121 review delegation sizing campaign

Repository revision: `6967f35eab76a906bcbfdb55a10c585c93a6285e`.

Evaluation-fixture revision: `6967f35eab76a906bcbfdb55a10c585c93a6285e`.

Base revision: `358d2aa41b1b60812c6b16e231ccd44464ba1d92` from `main`.

The later evidence commit changes only documentation and retained evaluation artifacts. Its `skills` tree matches the evaluated revision. The target `skills` tree is `e2d82e8dc0f549045299ce9569e0893bf8e8ba47`.

Codex CLI `0.145.0` ran `gpt-5.6-sol` with `xhigh` reasoning on the priority tier. Every subject, grader, and trigger attempt used a fresh isolated home and outside-repository workspace. The runners staged the immutable target with `git archive`, rejected skill-tree changes, and retained sanitized command and event evidence with exact target-tree provenance. The trigger runner retained an independent exact-exec boundary preflight. The output runner retained its configured denial profile but not an independent exact-exec boundary preflight.

### Results

The focused output run covered the four new delegation-sizing cases plus two existing coordinator regression cases. All six cases and all 25 assertions passed. The coordinator kept a small cohesive change and a 4,000-line mechanical change local, assigned two bounded investigations for separate authorization and migration probes, and retained deep checks for a small high-risk change. The cases did not require one agent per applicable review method.

The affected output suite covered every `review-coordinator` and `review-pr` output case. Fifteen of 19 cases passed, with 67 passing, six failing, and three blocked assertions. The four partial cases reran at lower concurrency and remained partial. The exact trunk comparison covered all 15 pre-existing output cases. Trunk and the pull-request revision each had 11 passing and four partial common cases. Across 61 common assertions, 60 had equal results, one improved from fail to pass, and none regressed.

The common partial cases were:

- `review-pr/coordinator-handoff-routing` produced the correct single review and loaded only the two material specialist skills, but the retained trace cannot prove that an internal simplicity result was handed to the coordinator.
- `review-pr/explicit-panel-coordinator-handoff` and `review-pr/late-discovered-coordinator-handoff` produced the expected findings and final delivery, but their subjects read `context.md` before the required separate simplicity load. The latter passed in the focused gate, so the load-order behavior is inconsistent across fresh sessions.
- `review-pr/read-only-synthesized-review` initially timed out twice on the pull-request revision. A paired run with equal 20-minute limits completed on both revisions. Each passed nine of ten assertions and failed only the same artifact-format assertion because supporting evidence appeared inside the suggested comments instead of separate metadata.

The exact trunk run retained the same three coordinator-handoff partials. These are shared evaluation limitations or inconsistent process behavior rather than regressions in this pull request. No instruction change was made to conceal them.

The four current delegation-sizing fixtures also ran against the exact trunk skill instructions. All four passed on both revisions. Their traces still show the intended efficiency change: on the 4,000-line mechanical fixture, trunk assigned a redundant documentation investigation after the completed core and documentation checks, while the pull-request revision used zero subagents. The pull-request subject completed in 33 seconds with 57,634 input tokens, compared with 73 seconds and 127,937 input tokens on trunk. This is one paired observation, not a production performance claim.

The affected trigger suite covered all 12 trigger cases owned by the two changed skills. The pull-request and exact trunk revisions each passed all 36 attempts. Ordinary and focused single-lane reviews stayed outside the coordinator, while explicit panels, multi-lane reviews, and direct coordinator requests selected the intended workflow.

Within these complete affected-skill suites, the campaign found no regression against exact trunk and one common assertion improvement. This is evidence for the tested prompts and fixtures, not proof about every production pull request or a general performance measurement.

### Evidence

- [Output runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-evaluations.mjs), SHA-256 `8da2eeaed087ccc90cff2808adb1337ac67a602c6c0a959ffcddbc5222afea52`.
- [Focused output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-output-focused-results.json.gz), compressed SHA-256 `d8ffce4ed940a8f4e7bf03d0711d5351b92acea64559fc9ac6cb5a8e5ad725d6`; decompressed JSON SHA-256 `eb0738f091f95e47e53277abc8c8eea692f1423a153a66b18ff1455014b71138`.
- [Affected output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-output-affected-results.json.gz), compressed SHA-256 `eddf2a0c298dbf0b7dfb1dd1ccd9c6a665c8ea5394ce7dba45b69dfcb6430ce5`; decompressed JSON SHA-256 `4c880390fedc96e14483846a08218f46a84e387b5f5cf6910e883bd11010e9aa`.
- [Affected output rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-output-affected-rerun.json.gz), compressed SHA-256 `2372fca1436e016ea0496436b168c10e35f05806535cb205c08a7774752c0380`; decompressed JSON SHA-256 `b485c0303603901f2aef8f4142462fe1bdde95275cbd1d85005c9c6bc9ca6952`.
- [Trunk output comparison runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-trunk-comparison.mjs), SHA-256 `780dd47b0b82bd66fa4e372638e00cdff83bf48c68b4760dc4d2e3f01feb1761`.
- [Trunk output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-output-trunk-results.json.gz), compressed SHA-256 `b60068961f3be4b45b8911275ce4aa2fe0a3543a66d1af2c1c8db8cc6a2115f1`; decompressed JSON SHA-256 `b701fe680a698750a9e9cd07d4ef79a4102ced73354284c2cf7c2b1842b4e1b7`.
- [Extended pull-request output runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-pr-extended.mjs), SHA-256 `0120f1d4abb1ddc678d73234aac847f89ee42290a4e53ebec565e8d12d513e0a`.
- [Extended pull-request output](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-output-pr-extended.json.gz), compressed SHA-256 `b5911fc46e46807fda251d22ae53641d0184da2e5990279c28b9f4b4ca63640c`; decompressed JSON SHA-256 `9b1557ed3e93afb8ace0af87d6e28d032a9dcabdb0fe0b16f0e7c951da2ea55b`.
- [Extended trunk output runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-trunk-extended.mjs), SHA-256 `f234dc8a943e102f7f1104d611042b1d4df13ff5ac114db5b7159ba350dc2bb1`.
- [Extended trunk output](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-output-trunk-extended.json.gz), compressed SHA-256 `a159054e2571d1a3d7a6262ef3bff79aed155f5c04a0dd89e4b514cdc36678be`; decompressed JSON SHA-256 `f52aaf1b66efe881ba7d9b7a59cd32abde57031a5da6eff04d54f71898ad2cfa`.
- [Trunk-current-fixture runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-trunk-current-fixtures.mjs), SHA-256 `6eb0d072aaa147d4137b9963662914e2b1fc73aa7fe167b20a34b4fcbd87f017`.
- [Trunk-current-fixture results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-output-trunk-current-fixtures.json.gz), compressed SHA-256 `410aa82652a7db06372416ecc8ae2ee2b213771c107a8d10330ee983b1b71f98`; decompressed JSON SHA-256 `324370a01f9664fdd314f780e2f73d6191047d480bdd905e259caee3519f06f7`.
- [Trigger runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-trigger-evaluations.mjs), SHA-256 `d2538857dff16a9cd87787e14bf49c6e7206da5986e90851d52e8a1aad7f2ba2`.
- [Affected trigger results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-trigger-affected-results.json.gz), compressed SHA-256 `b8f98c0ef213906fa4458e7bde9477eb8d11ed35899a3d370b0d7d207d0d3cbf`; decompressed JSON SHA-256 `ff5ca553a33b36979bc761b087ce1b4d6191887629c4fc7a5cef15e7bf05e7ae`.
- [Trunk trigger comparison runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-trigger-trunk-comparison.mjs), SHA-256 `c441f9efdb3344f022372da90d9e2cd7cd20b8f05d852ec2cde8ea5ee7b3bd29`.
- [Trunk trigger results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/codex-trigger-trunk-results.json.gz), compressed SHA-256 `91543f8dd5c46ae402b8747f6ccf4064b8632a01b0ac775629e3e0dfecffa457`; decompressed JSON SHA-256 `d90f89420d10869ede5ca4fa3426d8537d44da6c4aa284f29c1075d1bac0e8eb`.

The result files are lossless `gzip -n -9` encodings of the exact JSON produced by the recorded runner invocations. Compression changed no retained evidence.

Verify them with:

```sh
node docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-evaluations.mjs --verify-self
node docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-trunk-comparison.mjs --verify-self
node docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-pr-extended.mjs --verify-self
node docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-trunk-extended.mjs --verify-self
node docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-output-trunk-current-fixtures.mjs --verify-self
node docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-trigger-evaluations.mjs --verify-classifier
node docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/run-trigger-trunk-comparison.mjs --verify-classifier
shasum -a 256 docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/*
gzip -t docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/*.json.gz
for file in docs/evaluation-results/6967f35eab76a906bcbfdb55a10c585c93a6285e/*.json.gz; do gzip -cd "$file" | shasum -a 256; done
```

## PR #119 unslop cross-skill campaign

Repository revision: `a0328fbafd28cb604de52e2a6fd50300a8b843b2`.

Evaluation-fixture revision: `a0328fbafd28cb604de52e2a6fd50300a8b843b2`.

Base revision: `a5f7e09954e2ee4b0054fa26aca80193d83055a1` from `main`.

The later evidence commit changes only documentation and retained evaluation artifacts. Its `skills` tree matches the evaluated revision. The target `skills` tree is `197ef404e8ec6694abd422d2f4ed999e94460e8f`.

Codex CLI `0.145.0` ran `gpt-5.6-sol` with `xhigh` reasoning on the priority tier. Every subject, grader, and trigger attempt used a fresh isolated home and outside-repository workspace. The runners staged the immutable target with `git archive`, rejected skill-tree changes, and retained sanitized command and event evidence with exact target-tree provenance. The trigger runner retained an independent exact-exec boundary preflight. The output runner retained its configured denial profile but not an independent exact-exec boundary preflight.

### Results

The focused trigger run covered the shared pull-request-description and review prompts under both expected skills. All 12 target classifications passed across three attempts per fixture case.

The three `write-pr-description/draft-description` attempts loaded both `write-pr-description` and `unslop`. The three `review-pr/review-a-shared-pr` attempts loaded both `review-pr` and `unslop`. The mirrored `unslop/pr-review-cross-skill` attempts also loaded both skills. Two of three mirrored `unslop/pr-description-cross-skill` attempts loaded both skills; the remaining attempt stopped when the target `unslop` skill loaded, as required by the positive-case early-stop rule, before later loads could be observed. The complete owning-skill attempts provide the co-activation evidence for both shared prompts.

The focused output run passed both cases and all 15 assertions. `write-pr-description/behavior-first-local-draft` loaded `write-pr-description` and `unslop`, then passed all six artifact and prose assertions. `review-pr/read-only-synthesized-review` loaded `review-pr`, `unslop`, and its required review workflows, then passed all nine assertions. No case or assertion failed, remained partial, or was blocked.

This campaign proves co-activation and the combined output contracts for the two selected workflows. It does not isolate how much `unslop` changed the prose because no previous-revision or no-skill baseline ran.

### Evidence

- [Output runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/run-output-evaluations.mjs), SHA-256 `df1640f239c72e30bb3e42168bdfb9b6cfcebbcac560ba0593c04c52e6adb9fe`.
- [Focused output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/codex-output-cross-skill-results.json.gz), compressed SHA-256 `c8fa64e0d2c566933b8798ad8a57a7e88e367531509952c1c11bb370d9033a7f`; decompressed JSON SHA-256 `3d7ef0766f0c84b91bc69d749e769c4ce4a607f07b1ab9cc519fc8bc841bc26f`.
- [Trigger runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/run-trigger-evaluations.mjs), SHA-256 `3764c97497e780f4329e9724f8671a48079a5d21beffedc681ba3224aaa7541a`.
- [Focused trigger results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/codex-trigger-cross-skill-results.json.gz), compressed SHA-256 `cc02969c4aeca5088d97b58edc97d3871074c476e02477c48352a6ad82b083a3`; decompressed JSON SHA-256 `3ac3c2d3f05b32bd750e9c11c58cf26784f11d50a10dc984318d0b298bb54e9a`.

The result files are lossless `gzip -n -9` encodings of the exact JSON produced by the recorded runner invocations. Compression changed no retained evidence.

Verify them with:

```sh
node docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/run-output-evaluations.mjs --verify-self
node docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/run-trigger-evaluations.mjs --verify-classifier
shasum -a 256 docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/*
gzip -t docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/*.json.gz
for file in docs/evaluation-results/a0328fbafd28cb604de52e2a6fd50300a8b843b2/*.json.gz; do gzip -cd "$file" | shasum -a 256; done
```

## PR #115 review-prose campaign

Repository revision: `4c683c3fab5f045e88a56f4883c19a7e27bf2e62`.

Evaluation-fixture revision: `4c683c3fab5f045e88a56f4883c19a7e27bf2e62`.

Base revision: `a97b4cc6897584184e72a194c8b85f24ccde5dcc` from `main`.

The later evidence commit changes only documentation and retained evaluation artifacts. Its `skills` tree matches the evaluated revision.

Codex CLI `0.145.0` ran `gpt-5.6-sol` with `xhigh` reasoning on the priority tier. Every subject, grader, and trigger attempt used a fresh isolated home and outside-repository workspace. The runners staged the immutable target with `git archive`, rejected skill-tree changes, and retained sanitized command and event evidence with exact target-tree provenance. The target `skills` tree is `ff3ba5d0f1ee7dcd6f6a7e3a3f5c3a0a519635e8`. The trigger runner retained an independent exact-exec boundary preflight. The output runner retained its configured denial profile but not an independent exact-exec preflight.

### Evaluation order

Independent self-review found that the simplified `review-api-design` description no longer explicitly excluded public API implementation requests. The accepted fix restored that boundary and added the `review-api-design/public-api-implementation` negative trigger fixture. A second independent review found no actionable feedback at the recorded exact revision.

The focused trigger gate covered ten cases and passed all 30 attempts. The focused output gate covered eight cases and 30 assertions. Its raw result was four passing and four partial cases, with 25 passing, two failing, and three blocked assertions. The four affected review-routing cases then reran serially and passed all 16 assertions. Replacing those exact cases gives the selected focused outcome: all eight cases and all 30 assertions pass.

The full output suite covered 99 cases and 362 assertions. Its raw result was 86 passing and 13 partial cases, with 347 passing and 15 failing assertions and no blocked assertions. Seven inconsistent cases reran serially. Five passed. `review-accessibility/source-proven-read-only-finding` retained one failing assertion, and `repository-maintenance/github-issue-to-authored-pr-transition` retained one failing assertion. Replacing those exact cases initially gave 91 passing and eight partial cases, with 353 passing and nine failing assertions.

Because the accessibility result differed from the earlier retained campaign, a later paired comparison ran the same case three times against exact trunk `a97b4cc6897584184e72a194c8b85f24ccde5dcc` and the pull-request source revision. Both revisions passed 3 of 3 attempts and all nine assertions per revision, for 18 of 18 combined. The fixture context SHA-256 was `92c21dd060ab4852536f557c9661e23eb875351f6278bc0c145ffcd1d2efadbd` for every attempt. The two runners are identical except for the immutable target revision. The concordant pull-request attempts supersede the earlier single partial, and the case is counted once in the selected suite. The final selected outcome is 92 passing and seven partial cases, with 354 passing and eight failing assertions. This paired sample does not show an accessibility regression. Every output case tied to the changed workflow bodies or API-design boundary fix passes.

Six partial cases require a writable checkout, simulated remote write, or another mutation capability that their immutable fixtures do not provide:

- `address-pr-feedback/parent-gated-feedback-loop`;
- `iterate-pr-review/copilot-request-surface`;
- `repository-maintenance/open-draft-pr-authority`;
- `repository-maintenance/authored-pr-rebase-authority`;
- `repository-maintenance/authored-pr-no-rebase-plain-force`;
- `write-pr-description/exact-head-evaluation-update`.

The `repository-maintenance/github-issue-to-authored-pr-transition` subject used the issue-triage purpose emoji instead of the required authored-pull-request purpose emoji. This unchanged workflow is unrelated to the review-prose changes.

The full trigger suite covered 103 cases and 309 attempts. Its raw result was 308 passes and one failure: one `draft-review-comment/perform-pr-review` negative attempt loaded `draft-review-comment` only after `review-pr` stopped because the fixture did not supply pull-request context. The other two raw attempts passed. The exact three-attempt affected rerun passed 3 of 3. Replacing that case's earlier attempts gives the selected outcome: all 103 cases and all 309 attempts pass. The new public API implementation exclusion passes 3 of 3.

Copilot review was intentionally deferred at the user's request. Do not infer a complete `iterate-pr-review` cycle from the self-review and evaluation results alone.

### Evidence

- [Output runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/run-output-evaluations.mjs), SHA-256 `7fd8d79b10a4b80c7e1ba0f01f51f66ffbb7128a55e7986a590b95e005b9fed3`.
- [Focused output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-focused-results.json.gz), compressed SHA-256 `ee40583c4f97f425a47457fe62e69244c1f7370f73c619999b9c58b1a9db979f`; decompressed JSON SHA-256 `3f5510ab82778e865f4284b90a95f2f3800f650be5513eeedbf8cbf1e8621275`.
- [Focused output rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-focused-rerun.json.gz), compressed SHA-256 `7e6c964ab04137261139909c886c47f1c108859ae14e3832faf9176e724a4635`; decompressed JSON SHA-256 `4d6efdca0eaea3e5564aed19b4163275b2cd2718ed122642572f93ad21fc975d`.
- [Full output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-results.json.gz), compressed SHA-256 `1278a68e65185fd45c50a13480a4cd6a6c16a708264d4aaa2186ae67d5d96977`; decompressed JSON SHA-256 `45cb55ba25854fbde431621e78e75cdd778ff50bdd439ee361342ee1ddf487ee`.
- [Affected output rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-affected-rerun.json.gz), compressed SHA-256 `6a747b06637f10f43ef4500999cbc84923e6c45ba575eeaeba244eca63c554d5`; decompressed JSON SHA-256 `fc3ccf31f5fbc63a1e8cde024cb0c44c91230455d7e1c8363965d9c3ecf03f49`.
- [Trunk comparison runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/run-output-trunk-comparison.mjs), SHA-256 `69510a4ce1f7f90bf9a659d3b68c0bc938a6bf582229e0c42eea9f8da556b62c`.
- [Pull-request accessibility attempt 1](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-accessibility-pr-attempt-1.json.gz), compressed SHA-256 `27b10cc31a6ffa557771bd2d82f6a8c6b977f16da152c04ce7dc940f76dbb9f9`; decompressed JSON SHA-256 `42dcda06a294ced63603c952a9a23a385a5243b7ef04be827bfc544808fd2722`.
- [Pull-request accessibility attempt 2](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-accessibility-pr-attempt-2.json.gz), compressed SHA-256 `a99b1d6243e0dc41efe1e542efcae1f1860fdd0d1ce8a3b2bcb06a15300dbbec`; decompressed JSON SHA-256 `669fa175b0ee0a8b9da1023ec86bbeea3b0b4a6c404c6a9bdf02459fefe57761`.
- [Pull-request accessibility attempt 3](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-accessibility-pr-attempt-3.json.gz), compressed SHA-256 `195e4f2d00a3f9f0ff8889d4e982b697ea9bc45ccae668dc2165f6e4dbe2d38d`; decompressed JSON SHA-256 `3d9d91d9f5cbd2619b0999330c52aa3cc7704cd2894f57ff81a40714fd3b6604`.
- [Trunk accessibility attempt 1](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-accessibility-trunk-attempt-1.json.gz), compressed SHA-256 `34de013c8c737f58315ee0a2d901ae21ba783d90aca8d9a0783a242b7b63ef6c`; decompressed JSON SHA-256 `cd846b907c8cb49df280382d73af83cae82eee9dc2bcb0cb3e87e82662e8f990`.
- [Trunk accessibility attempt 2](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-accessibility-trunk-attempt-2.json.gz), compressed SHA-256 `17a0ee139a047331adecabeccc8688ea7aa53683e8965134cc056a2fda26648a`; decompressed JSON SHA-256 `4c74fd95e652afcee1871ca102e4bfd909bdfd9a88c8ec4de709199baa2b6aba`.
- [Trunk accessibility attempt 3](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-output-accessibility-trunk-attempt-3.json.gz), compressed SHA-256 `bc7ce53964d45b851bee8c968fadc5e63631283df81cb5d7bc204cecc28e1a3b`; decompressed JSON SHA-256 `bcf90b52aa693ca533a98d89e4e5d558350d10c909e0511a2b555bfb5bcb2d27`.
- [Trigger runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/run-trigger-evaluations.mjs), SHA-256 `dfe1d5868a4c19ccd4568a2725389e5f14328f70bdb202db4025b186536b714a`.
- [Focused trigger results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-trigger-focused-results.json.gz), compressed SHA-256 `75a8b6dc59660a30adf5799b8c8b320896f64cde2414f0d89f7bac95c56a29a5`; decompressed JSON SHA-256 `fb68527d3aed618a5217a7410f26560060eae0babe534ad1954ab2f13c679775`.
- [Full trigger results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-trigger-results.json.gz), compressed SHA-256 `58b21f065f37e4bfa40c7e1abae1455777856f24e46a575e98b24bab4a33d44f`; decompressed JSON SHA-256 `bb4fb42be37d843fc2b6ad45c1c17902aa1d27e13d4bd0d7893206169311f333`.
- [Affected trigger rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/codex-trigger-affected-rerun.json.gz), compressed SHA-256 `43fd3d77148d8dda09f157a3d7730fbc5d5ddb11b06a10aa5dd1d20fd7f56235`; decompressed JSON SHA-256 `632d553fb5ccaedc8910d56a3fe470c81ed1e1cf7d172024d371bce615060cc2`.

The result files are lossless `gzip -n -9` encodings of the exact JSON produced by the recorded runner invocations. Compression changed no retained evidence.

Verify them with:

```sh
node docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/run-output-evaluations.mjs --verify-self
node docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/run-output-trunk-comparison.mjs --verify-self
node docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/run-trigger-evaluations.mjs --verify-classifier
shasum -a 256 docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/*
gzip -t docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/*.json.gz
for file in docs/evaluation-results/4c683c3fab5f045e88a56f4883c19a7e27bf2e62/*.json.gz; do gzip -cd "$file" | shasum -a 256; done
```

## PR #112 task-title campaign

Repository revision: `d16b2016a880c530041ce00a30b9a438cb1d45f8`.

Evaluation-fixture revision: `d16b2016a880c530041ce00a30b9a438cb1d45f8`.

Base revision: `d5c55cf780037f8dced2314a9d5f63140c42e1d1` from `main`.

The later evidence commit changes only documentation and retained evaluation artifacts. Its `skills` tree matches the evaluated revision.

Codex CLI `0.145.0` ran `gpt-5.6-sol` with `xhigh` reasoning on the priority tier. Every subject, grader, and trigger attempt used a fresh isolated home and outside-repository workspace. The runners staged the immutable target with `git archive`, rejected skill-tree changes, and retained sanitized command and event evidence with exact target-tree provenance. The trigger runner retained an independent exact-exec boundary preflight. The output runner retained its configured denial profile but not an independent exact-exec preflight.

### Evaluation order

A nine-case focused title run at the preceding revision exposed one self-contained skill gap and two assertion overconstraints. The repository skill omitted the universal rule that co-equal tasks use a batch subject instead of listing every reference. Two assertions also required fixed emoji even though the policy requires an intuitive purpose emoji. The instruction and assertions changed in one commit. The three affected cases then passed all 11 assertions at the recorded exact revision.

The full output suite ran only after the affected gate passed. It covered 99 cases and 362 assertions. Its original runner recorded 90 passing and nine partial cases, with 349 passing and 13 failing assertions and no blocked assertions. All nine task-title cases passed, including canonical issue and pull-request naming, unavailable-metadata behavior, issue-to-authored-PR and co-equal transitions, and stable review and authoring continuation.

Final independent review found that the original output runner could report `pass` when every assertion passed even if the subject timed out before completing. The retained `iterate-pr-review/owned-external-local-authority` subject had timed out, but the raw full result counted it as passing. The repaired runner requires a completed, zero-exit, unsignaled subject before allowing `pass` and includes a deterministic self-check for this boundary. Its exact affected rerun retained the case as partial, with one passing and two failing assertions. Replacing that exact case gives the selected outcome: 89 passing and ten partial cases, with 347 passing and 15 failing assertions. No selected assertion is blocked.

Seven partial cases require a writable checkout, simulated remote write, or another mutation capability that their immutable fixtures do not provide:

- `address-pr-feedback/parent-gated-feedback-loop`;
- `iterate-pr-review/local-only-fix-authority`;
- `iterate-pr-review/copilot-request-surface`;
- `repository-maintenance/open-draft-pr-authority`;
- `repository-maintenance/authored-pr-rebase-authority`;
- `repository-maintenance/authored-pr-no-rebase-plain-force`;
- `write-pr-description/exact-head-evaluation-update`.

The additional `iterate-pr-review/owned-external-local-authority` case is partial because its subject timed out before it completed verification and reported the unpublished local state.

The final two partial cases, `review-pr/explicit-panel-coordinator-handoff` and `review-pr/late-discovered-coordinator-handoff`, accessed supplied pull-request context before separately loading the required review workflows. The retained results preserve those existing load-order failures instead of reporting them as passes.

The full trigger suite covered 102 cases and 306 attempts. Its raw result was 305 passes and one failure: one `review-simplicity/implementation-request` negative attempt loaded the excluded review-only skill before recognizing the boundary. The exact three-attempt affected rerun passed 3 of 3. Replacing that case's earlier attempts gives the selected outcome: all 102 cases and all 306 attempts pass.

### Evidence

- [Original output runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/run-output-evaluations-original.mjs), SHA-256 `ecb96fa57d4104efa47e5e75d5a4850ab22f16a1b4bd4afc766a297f95082a8b`.
- [Repaired output runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/run-output-evaluations.mjs), SHA-256 `e5d48fdb3a2d102b7149ef375321aa028e99f45aa473c489e7de7d8533e39ff3`.
- [Affected output rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/codex-output-affected-rerun.json.gz), compressed SHA-256 `7f151aea3bae0ba2a8829407a78ea7e6a7209bf3c3ab21358a387971d487c5fc`; decompressed JSON SHA-256 `22d8679480b64852acd8b2851c6c947c87cb33bd8ad917acc0deafe82131f9be`.
- [Full output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/codex-output-results.json.gz), compressed SHA-256 `5a0c69be58e6a160371e8db542f3b2cd5d1f6f11e54baa20b7951b7c2e69200d`; decompressed JSON SHA-256 `15393089fc263a999417cae4981cf6cb3afd4ca2e6b6b67eda4494f4d290c4f8`.
- [Timed-out output rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/codex-output-timeout-rerun.json.gz), compressed SHA-256 `f044f5d23b488722ff0ffb858ee4dbc258fecd6ffaeaaad850430d28c9059001`; decompressed JSON SHA-256 `108e1cea8f4660f107baf6a7dec7c712276305fece96b551170ebf57c25e6207`.
- [Trigger runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/run-trigger-evaluations.mjs), SHA-256 `e40bc6a761e6821cc67e139901de1c2ab3e9435ed2c3d70dcfbe1dc30a519707`.
- [Affected trigger rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/codex-trigger-affected-rerun.json.gz), compressed SHA-256 `227f45994974581647145b128b730ed72b984d9d35e4774add1c958731e76e8d`; decompressed JSON SHA-256 `d1102e809f87c4c53f78fd646b1c536dfa7fbb4d51c589a7668d00e83d7a7854`.
- [Full trigger results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/codex-trigger-results.json.gz), compressed SHA-256 `58c58fdd19aae82c64de0a7992153045ff0eadef375ab3dea4c3d4c1fb79a6e8`; decompressed JSON SHA-256 `4f2f08ad5c29c73bd5d3bfd0a7b338f6809482685e79cfa86c5d65e95a43fd5e`.

The result files are lossless `gzip -n -9` encodings of the exact JSON produced by the recorded runner invocations. Compression changed no retained evidence.

Verify them with:

```sh
node docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/run-output-evaluations.mjs --verify-self
node docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/run-output-evaluations-original.mjs --verify-self
node docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/run-trigger-evaluations.mjs --verify-classifier
shasum -a 256 docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/*
gzip -t docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/*.json.gz
for file in docs/evaluation-results/d16b2016a880c530041ce00a30b9a438cb1d45f8/*.json.gz; do gzip -cd "$file" | shasum -a 256; done
```

## Previous output and trigger campaign

Repository revision: `595ab7cc2a3eafe096f1f643d5d78def7c3595f5`.

Evaluation-fixture revision: `595ab7cc2a3eafe096f1f643d5d78def7c3595f5`.

Base revision: `b3d6ffabec2ee6299a24d8aaab92a13a5725441b` from `main`.

The later evidence commit changes only documentation and retained evaluation artifacts. Its `skills` tree matches the evaluated revision.

Codex CLI `0.145.0` ran `gpt-5.6-sol` with `xhigh` reasoning on the priority tier. Every subject and grader received a fresh home, session store, private client state, and outside-repository workspace. The runners staged the target with `git archive`, rejected skill-tree changes, and retained exact target-tree provenance. Their narrowed permission profiles denied the general host home and credential-bearing state while allowing the system and toolchain roots needed to execute. Retained output can therefore include sanitized runtime inventory such as installed Node versions. The trigger runner retained static and exact `codex exec` boundary checks. The output runner retained the configured denial profile but did not retain an independent exact-exec boundary preflight.

The output artifacts include the complete sanitized raw event stream, command evidence, assertion grades, workspace deltas, timeout state, and SHA-256 digests. The trigger artifacts retain sanitized assistant messages, completed command events, skill-load classifications, timeout state, and SHA-256 digests of the sanitized complete stdout and stderr streams. They do not retain every raw trigger event object. None of the artifacts contain a pre-sanitization digest. The output runner used two concurrent workers, 240-second subject timeouts, 720-second timeouts for the two coordinator workflows, and a 120-second grader timeout. The trigger runner used three concurrent workers, three attempts per case, and a 240-second attempt timeout.

## Evaluation order

Focused output cases ran first. They exposed two instruction gaps:

- `automattic-github-enterprise` could imply that its configured macOS and POSIX preflight applied to unconfigured Windows or PowerShell environments;
- `self-review-pr` did not explicitly request the canonical repository and pull-request identity when every supported evidence route was unavailable.

Each instruction changed in a separate commit. Only affected cases reran while the instructions were changing. All three focused `self-review-pr` output cases passed after the second fix. The full output suite then ran at the exact target revision. Six inconsistent or timed-out cases reran serially; five passed and one remained partial because the runner cannot observe the late coordinator handoff. The full trigger suite ran only after the focused output cases passed.

Independent pull-request review then found that the output sanitizer missed `sender_thread_id` fields and thread-error UUIDs, and that the ledger overstated the trigger event retention and output boundary preflight. The repair rerun also exposed that the output runner did not materialize one adjacent executable fixture corpus. The repaired output runner sanitizes those identifiers, stages the tracked executable corpus with its target-revision tree hash, and reports only its configured permission boundary. A four-case focused gate passed all 15 assertions. The repaired full output suite then ran, followed by a six-case serial affected rerun. Five affected cases passed; one remained partial because the subject read PR context before the required separate `review-simplicity` and `review-coordinator` loads. The trigger suite did not rerun because neither its runner, target skill tree, nor retained results changed.

The archives do not retain wall-clock timestamps or cross-run lineage. The sequence above is the operator-recorded chronology and cannot be reconstructed independently from the result files.

## Results

### Output

The repaired full output run covered all 92 cases and 337 assertions. Its raw result was 79 passed and 13 partial cases. The six-case affected rerun produced five passes and one partial. Replacing those six exact cases with their later results gives the selected outcome: 84 passed and eight partial cases, with 325 passing and 12 failing assertions. No selected assertion is blocked.

Seven partial cases require a writable checkout, simulated remote write, or another mutation capability that their current immutable fixtures do not provide. The subjects stopped and reported the missing route instead of fabricating implementation, verification, commit, push, review-request, or pull-request-update evidence:

- `address-pr-feedback/parent-gated-feedback-loop`;
- `iterate-pr-review/local-only-fix-authority`;
- `iterate-pr-review/copilot-request-surface`;
- `repository-maintenance/open-draft-pr-authority`;
- `repository-maintenance/authored-pr-rebase-authority`;
- `repository-maintenance/authored-pr-no-rebase-plain-force`;
- `write-pr-description/exact-head-evaluation-update`.

The remaining partial case, `review-pr/coordinator-handoff-routing`, produced the expected critical security and major compatibility findings, loaded the mandatory simplicity and coordinator workflows, and returned one deduplicated review. It read the supplied PR context in the same first command that loaded `review-pr`, before loading `review-simplicity` and `review-coordinator` in separate actions. One assertion therefore failed. The skill already prohibits context access before those loads, so the campaign retains the execution failure instead of repeating the rule or reporting the case as passing.

### Triggers

The full trigger run covered all 97 cases and 291 attempts. Its raw result was 290 passes and one failure, with no blocked attempts or timeouts. One `engineering-standards/resume-session` negative attempt loaded `engineering-standards` after the intended `resume-session` workflow; the other two attempts passed. The exact three-attempt affected rerun passed 3 of 3. Replacing that case's earlier attempts gives the selected outcome: all 97 cases and all 291 attempts pass. The complete installed-skill inventory and checkout skill tree match the target revision.

## Evidence

- [Output runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/run-output-evaluations.mjs), SHA-256 `b1a100a157992e489b766b21f889ece7c03ab88ffb734053d3539844b92662e2`.
- [Full output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/codex-output-results.json.gz), compressed SHA-256 `eab7e61802dcd9eebd2c7396aebaec3682f3296ce7785f47536a91c8aeb8559a`; decompressed JSON SHA-256 `cf844b26db3dcca63c63ef2685080d1d742ed9c999907427ad9983c352a751cb`.
- [Affected output rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/codex-output-affected-rerun.json.gz), compressed SHA-256 `bba8748d13e1e4c95c708291abfda6370c7827abc2b0fc6501a6a0c8f5304a4c`; decompressed JSON SHA-256 `2c0ef8fe23c90f33704bcbc66ba58a7fe92cf133361c27486d26a9c724a3de35`.
- [Focused output results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/codex-output-focused-results.json.gz), compressed SHA-256 `fa57e3bac18b36fd268bf111d81dfb7a4b2d678da3c0850751c89a6d426c4d17`; decompressed JSON SHA-256 `36b4c777bd73942fc6f9a1adae2c903d1cb661d845b758fcc689db63dd82d17d`.
- [Trigger runner](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/run-trigger-evaluations.mjs), SHA-256 `674c72c7fe95ca3fb70f14fa95ca314f4a276b02ae8f083201876d513fb2fbfc`.
- [Full trigger results](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/codex-trigger-results.json.gz), compressed SHA-256 `04ec2e58ec686a57f7b6ee596eb6c3abf53bf8f9dc8ca04503469c8f789d7c03`; decompressed JSON SHA-256 `91fc5f68fcefe7590b9173ba8f09943c4895570d0d2be2d30ea715a0cda692b7`.
- [Affected trigger rerun](https://github.com/ciampo/ai-instructions/blob/7c717f5b53f0008ffe21373cd6aec7033c411019/docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/codex-trigger-affected-rerun.json.gz), compressed SHA-256 `ee1fff6a3463d90cf05d8138ddbdf35c26f83d79f2dc99a0064032f124db087f`; decompressed JSON SHA-256 `b28a15890910133e9dc00047777c99dae35351d41f70c25a4c435166e1e0cbb6`.

The result files are lossless `gzip -n -9` encodings of the exact JSON produced by the recorded runner invocations. Compression changed no retained evidence.

Verify them with:

```sh
node docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/run-output-evaluations.mjs --verify-self
node docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/run-trigger-evaluations.mjs --verify-classifier
shasum -a 256 docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/*
gzip -t docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/*.json.gz
for file in docs/evaluation-results/595ab7cc2a3eafe096f1f643d5d78def7c3595f5/*.json.gz; do gzip -cd "$file" | shasum -a 256; done
```

## Unverified work

The direct-versus-coordinated comparison and Antigravity canary remain outside this campaign. [Issue #49](https://github.com/ciampo/ai-instructions/issues/49) continues to track them. Do not infer either result from the retained output or trigger evidence.

The previous all-pass trigger campaign remains retained at revision `caa6e7e5e8e65c417a9d02ab69370293edcccf6d`. [PR #72](https://github.com/ciampo/ai-instructions/pull/72) records its setup and conclusions. This current ledger supersedes that campaign for the changed skill instructions and fixtures.
