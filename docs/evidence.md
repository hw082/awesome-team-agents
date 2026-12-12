# Representative Empirical Evidence

[Back to the repository overview](../README.md) · [Table I in the manuscript](team_agents_survey.pdf#page=18) · [Reference index](references.md)

Table I of the survey compares empirical evidence and its boundaries across four participant settings.

## A. Real Multi-User Team Studies

| Study (Themes) | Setting & Participants | Evaluation Focus and Findings | Evidential Boundary |
| --- | --- | --- | --- |
| Alsobay et al. [10] (III, V, VIII) | Real teams; 281 groups, 1,475 participants (hidden-profile task). | GPT-4o facilitator increased predefined fact coverage vs. no facilitation; final optimal choices showed no significant difference. | Better final team decisions; non-significance also does not prove zero effect. |
| MeetMap [11] (III) | Real teams comparing AI nodes linked by users vs. AI maps edited by users. | Node linking prompted more creation/linking; map editing prompted more revision and source checking; no significant task-load difference. | Lower total human workload or superior decision quality across team workflows. |
| Habermas Machine [13] (III, VIII) | Real human deliberation groups (separate critique-exclusion and mediation tests). | Critique-based statements ranked above no-critique statements; AI mediation reduced disagreement vs. unmediated opinion exposure. | Factual correctness, execution feasibility, or AI-specific mediation advantage under identical procedures. |
| Lehmann et al. [150] (IV, VI) | Real teams; 1-week writing study (30 participants in 14 groups). | Members reused agents and outputs while generally leaving colleagues' agent profiles untouched. | Verification time savings, handoff reliability to newcomers, or correction propagation speed. |

## B. Single-Human + Agent(s) and Production Review Studies

| Study (Themes) | Setting & Participants | Evaluation Focus and Findings | Evidential Boundary |
| --- | --- | --- | --- |
| DocuTeam [18] (V, VI) | Single human with multiple agents; within-subjects study (20 participants). | Evaluates iterative delegation, review, and shared-document editing with multiple agents. | Multi-human conflict resolution, shared authority, or cross-member coordination overhead. |
| MOMDP [205] (VI) | Single human operator in dual-task human–robot study (10 participants). | Availability-aware requests improved secondary-task scores and reduced perceived workload with no significant change in response ratio or expected task reward. | Multi-human handoff acceptance or downstream waiting across interdependent team members. |
| Tufano et al. [246] (VIII) | Human code reviewers in controlled AI code-review experiment. | AI-generated review comments shifted reviewer attention without reducing overall review time. | Net time savings or lower post-merge defect rates across multi-developer teams. |
| RovoDev / BitsAI-CR [21, 236] (VIII) | Production deployments (RovoDev: 77 weekly obs.; BitsAI-CR: 18 weeks of Go updates). | RovoDev reports resolution rate and PR cycle time; BitsAI-CR reports one-week comment outdated rate after subsequent commits. | Comment correctness or causal long-term improvement from feedback reuse. |

## C. Simulated Multi-User and Offline Multi-Party Benchmarks

| Study (Themes) | Setting & Participants | Evaluation Focus and Findings | Evidential Boundary |
| --- | --- | --- | --- |
| GroupGPT [12] (III, VII) | Group-chat logs and system evaluation (local gating, privacy rewriting, cloud LLM). | Reduced large-model calls with log-extrapolated token savings; complete-system latency exceeded the LLM-only baseline. | End-to-end cost reduction or lower human waiting, comprehension, and repair effort. |
| ProACT [17] (III, V, VI) | Offline turn-level benchmark (3,244 multi-party conversation examples). | Breakdown diagnosis produced more appropriate interventions than direct answering in offline evaluation. | Faster breakdown recovery or reduced member rework in live human teams. |
| GroupMemBench [131] (IV) | Synthetic multi-party dialogues with asker-attributed queries. | Hindsight scored 46.01% overall but 17.76% on updates; HippoRAG reached the highest update score (27.10%). | Attribution fidelity in live teams or reduced human verification effort. |
| EverMemBench [142] (IV) | Multi-party long-context memory QA benchmark (full context vs. gold evidence). | Gemini-3-Flash scored 26.51% (full context) vs. 88.37% (gold evidence) on multi-hop recall, and 54.33% on temporal reasoning with gold evidence. | Share of errors caused by speaker attribution or real-team record checking cost. |
| Org-Agent [15] (IV, V, VI) | Simulated organizational benchmark (MUSES-Bench, GPT-4o-mini backbone). | Against vanilla baseline, simulated meeting success rose from 37.04% to 60.19%, while cross-user access utility dropped from 64.96% to 56.52%. | Module-level attribution or real-team commitment fulfillment and coordination cost. |
| GroupTravelBench [16] (V) | Simulated multi-person travel planning benchmark (4 preference levels). | Separately records original, agent-inferred, and post-compromise preferences to distinguish elicitation from negotiated changes. | Real-team binding rules, authority delegation, or live human compromise acceptance. |
| AIM [19] (VII) | Multi-user memory benchmark evaluating visibility and memory operations separately. | Reported 96.0% visibility classification (GPT-5.4) and 58.8% strict operation accuracy (GPT-5.4-mini) on separate models and metrics. | A single-model classification-to-execution gap or live role-change revocation. |
| AgentLeak [9] (VII) | Multi-agent privacy benchmark (4,979 traces across channels C1, C2, C5). | Trace leakage rose from 27.2% (C1 final outputs only) to 68.9% when any of C1, C2 (inter-agent messages), or C5 (shared memory) leaked. | Proportion of all violations missed across channels or end-to-end role-change governance. |

## D. Pure-Agent Execution Studies

| Study (Themes) | Setting & Participants | Evaluation Focus and Findings | Evidential Boundary |
| --- | --- | --- | --- |
| AgentRadio [179] (VI) | Pure-agent SWE-Atlas QnA codebase tasks (Opus 4.6, DeepSeek V4 Pro). | Passive awareness with a revised phase prompt improved task accuracy by 10.5 and 11.3 percentage points. | Human handoff acceptance, responsibility transfer, or live team waiting costs. |
