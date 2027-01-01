# Awesome Team Agents for Multi-User Collaboration

A companion resource for **Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance**.

[arXiv:2612.42483](https://arxiv.org/abs/2612.42483) · [PDF](https://arxiv.org/pdf/2612.42483) · [Hugging Face Papers](https://huggingface.co/papers/2612.42483) · [Local manuscript](docs/team_agents_survey.pdf) · [Full reference index](docs/references.md) · [Empirical evidence](docs/evidence.md) · [Citation](#citation)

## 🚨News

- **[2026-12-26]** We release the **[team agents survey](https://arxiv.org/abs/2612.42483) and the [resources](https://github.com/hw082/awesome-team-agents)**.

## 📝Contents

- [Overview](#overview)
- [Related Surveys](#related-surveys)
- [Taxonomy](#taxonomy)
  - [Information Sharing and Communication Mechanisms in Teams](#information-sharing-and-communication-mechanisms-in-teams)
  - [Team Memory and Information Retrieval](#team-memory-and-information-retrieval)
  - [Requirement Processing and Task Planning](#requirement-processing-and-task-planning)
  - [Collaborative Execution and Dynamic Coordination](#collaborative-execution-and-dynamic-coordination)
  - [Privacy Protection and Permission Governance](#privacy-protection-and-permission-governance)
  - [Result Verification and Feedback-Driven Improvement](#result-verification-and-feedback-driven-improvement)
- [Empirical Evidence](#empirical-evidence)
- [Open Challenges and Future Directions](#open-challenges-and-future-directions)
- [Benchmarks](#benchmarks)
- [Selected Code and Data Resources](#selected-code-and-data-resources)
- [Comparison of Representative Approaches](#comparison-of-representative-approaches)
- [Full Reference Index](docs/references.md)
- [Citation](#citation)
- [Authors and Contact](#authors-and-contact)
- [Contributing](#contributing)

## 🔎Overview

A **multi-user setting** has at least two people in a shared context where one member's contribution or decision can affect another's options or outcomes. A **team agent** uses one or more software agents to support that interdependent work. A **team-agent task** requires contributions from at least two interdependent members toward a joint decision or shared deliverable. Members can differ in knowledge, preferences, roles, and decision authority. [Section II](docs/team_agents_survey.pdf#page=2)

The six themes in Sections III–VIII follow how teams share information, maintain shared state, plan work, and coordinate execution. Privacy governance and verification span those stages. The survey compares evidence from human teams, single-human settings, simulations and offline evaluations, and agent-only studies. [Table I](docs/team_agents_survey.pdf#page=16)

**Figure 1.** Representative work across the six themes, arranged by publication year from the center outward. Stars mark benchmarks. [Original PDF](figures/team-agent-evolution.pdf)

[![Timeline of representative team-agent research across the six survey themes](figures/team-agent-evolution.svg)](figures/team-agent-evolution.pdf)

## Related Surveys

- [1] **Group Conversational Agents: A Review of Designs that Support and Shape Group Interaction** (2026) [Paper](https://doi.org/10.1145/3800645.3812934)
- [2] **Multi-User Large Language Model Agents** (2026) [Paper](https://arxiv.org/abs/2604.08567)
- [23] **Beyond self-talk: A communication-centric survey of LLM-based multi-agent systems** (2026) [Paper](https://arxiv.org/abs/2502.14321)
- [24] **Agents That Know Too Much: A Data-Centric Survey of Privacy in LLM Agents** (2026) [Paper](https://arxiv.org/abs/2606.26627)
- [38] **The role of shared mental models in human-AI teams: a theoretical review** (2023) [Paper](https://doi.org/10.1080/1463922X.2022.2061080)
- [160] **Cooperative Multi-Agent Planning: A Survey** (2017) [Paper](https://doi.org/10.1145/3128584)
- [25] **LLMs as Planning Formalizers: A Survey for Leveraging Large Language Models to Construct Automated Planning Models** (2025) [Paper](https://aclanthology.org/2025.findings-acl.1291/)
- [165] **Market-Based Multirobot Coordination: A Survey and Analysis** (2006) [Paper](https://doi.org/10.1109/JPROC.2006.876939)
- [247] **When combinations of humans and AI are useful: A systematic review and meta-analysis** (2024) [Paper](https://doi.org/10.1038/s41562-024-02024-1)

## Taxonomy

**Figure 2.** Taxonomy of team agents for multi-user collaboration, organized around the six survey themes. [Original PDF](figures/team-agent-taxonomy-tree.pdf)

[![Team-agent taxonomy showing the six themes, research areas, and representative work](figures/taxonomy.svg)](figures/team-agent-taxonomy-tree.pdf)

The selected works below use the manuscript's reference numbers. See the [full reference index](docs/references.md) for all 252 references.

### Information Sharing and Communication Mechanisms in Teams

Teams surface distributed information, decide who should receive it and when, and preserve the context needed to inspect or correct it. The survey covers human–human, human–agent, and agent–agent communication, including message budgets and the work members spend checking what was shared.

**Figure 3.** Communication flows and evaluation dimensions for human–human, human–agent, and agent–agent information sharing. [Original PDF](figures/pictureA.pdf)

[![Information-sharing flows and evaluation dimensions for the three communication relationships](figures/information-sharing.svg)](figures/pictureA.pdf)

#### Information Sharing Among Humans

- [10] **Bringing everyone to the table: An experimental study of LLM-facilitated group decision making** (2026) [Paper](https://doi.org/10.1145/3816907)
- [11] **MeetMap: Real-time collaborative dialogue mapping with LLMs in online meetings** (2025) [Paper](https://doi.org/10.1145/3711030)
- [13] **AI can help humans find common ground in democratic deliberation** (2024) [Paper](https://doi.org/10.1126/science.adq2852)
- [26] **Bot in the bunch: Facilitating group chat discussion by improving efficiency and participation with a chatbot** (2020) [Paper](https://doi.org/10.1145/3313831.3376785)
- [27] **Improving non-native speakers' participation with an automatic agent in multilingual groups** (2023) [Paper](https://doi.org/10.1145/3567562)
- [28] **Moderator chatbot for deliberative discussion: Effects of discussion structure and discussant facilitation** (2021) [Paper](https://doi.org/10.1145/3449161)
- [29] **To Err is AI: imperfect interventions and repair in a conversational agent facilitating group chat discussions** (2023) [Paper](https://doi.org/10.1145/3579532)
- [31] **Bridging fluency disparity between native and nonnative speakers in multilingual multiparty collaboration using a clarification agent** (2021) [Paper](https://doi.org/10.1145/3479579)
- [32] **EchoMind: supporting real-time complex problem discussions through human-AI collaborative facilitation** (2025) [Paper](https://doi.org/10.1145/3757587)

#### Information Sharing Between Humans and Agents

- [3] **Multi-user chat assistant (MUCA): a framework using LLMs to facilitate group conversations** (2024) [Paper](https://arxiv.org/abs/2401.04883)
- [12] **GroupGPT: A Token-efficient and Privacy-preserving Agentic Framework for Multi-User Chat Assistant** (2026) [Paper](https://arxiv.org/abs/2603.01059)
- [17] **ProACT: Towards Breakdown-Aware Proactive Agent in Multi-User Collaboration** (2026) [Paper](https://arxiv.org/abs/2607.03730)
- [33] **Principles of mixed-initiative user interfaces** (1999) [Paper](https://doi.org/10.1145/302979.303030)
- [34] **LLM agents for coordinating multi-user information gathering** (2025) [Paper](https://aclanthology.org/2025.findings-acl.916/)
- [35] **Should AI Teammates Give All the Answers? Examining the Role of Different AI Information-Sharing Techniques on Team Cognition in Human-AI Teams** (2026) [Paper](https://doi.org/10.1080/10447318.2025.2528988)
- [36] **Let's think together! Assessing shared mental models, performance, and trust in human-agent teams** (2022) [Paper](https://doi.org/10.1145/3492832)

#### Information Sharing Among Agents

- [22] **MetaGPT: Meta programming for a multi-agent collaborative framework** (2024) [Paper](https://arxiv.org/abs/2308.00352) [Code](https://github.com/FoundationAgents/MetaGPT)
- [39] **CAMEL: Communicative Agents for “Mind” Exploration of Large Language Model Society** (2023) [Paper](https://arxiv.org/abs/2303.17760) [Code](https://github.com/camel-ai/camel)
- [40] **AutoGen: Enabling next-gen LLM applications via multi-agent conversation** (2024) [Paper](https://arxiv.org/abs/2308.08155) [Code](https://github.com/microsoft/autogen)
- [41] **ChatDev: Communicative agents for software development** (2024) [Paper](https://arxiv.org/abs/2307.07924) [Code](https://github.com/OpenBMB/ChatDev/tree/chatdev1.0)
- [42] **Learning to communicate with deep multi-agent reinforcement learning** (2016) [Paper](https://arxiv.org/abs/1605.06676)
- [43] **A dynamic LLM-powered agent network for task-oriented agent collaboration** (2024) [Paper](https://arxiv.org/abs/2310.02170)
- [44] **TarMAC: Targeted multi-agent communication** (2019) [Paper](https://proceedings.mlr.press/v97/das19a.html)
- [45] **Cut the crap: An economical communication pipeline for LLM-based multi-agent systems** (2025) [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbc461518c59a2a8d64e70e2c38c4a0e-Abstract-Conference.html)

#### Evaluation Dimensions and Research Evidence

- [10] **Bringing everyone to the table: An experimental study of LLM-facilitated group decision making** (2026) [Paper](https://doi.org/10.1145/3816907)
- [11] **MeetMap: Real-time collaborative dialogue mapping with LLMs in online meetings** (2025) [Paper](https://doi.org/10.1145/3711030)
- [17] **ProACT: Towards Breakdown-Aware Proactive Agent in Multi-User Collaboration** (2026) [Paper](https://arxiv.org/abs/2607.03730)
- [34] **LLM agents for coordinating multi-user information gathering** (2025) [Paper](https://aclanthology.org/2025.findings-acl.916/)

### Team Memory and Information Retrieval

Team memory records who contributed information, when it changed, and which decisions were approved. The survey follows those records through representation, updates, and retrieval, including checks for current validity and the source of each claim.

**Figure 4.** How a team decision becomes retrievable. The panels follow the original deadline (E1), conditional proposal (E2), and confirmation (E3) through representation, maintenance, and evidence-backed retrieval. [Original PDF](figures/B_team_memory_lifecycle_E3.pdf)

[![Team memory lifecycle from recording a proposed deadline to verifying the approved decision](figures/team-memory.svg)](figures/B_team_memory_lifecycle_E3.pdf)

#### Representing and Organizing Team Memory

- [14] **Collaborative memory: Multi-user memory sharing in LLM agents with dynamic access control** (2025) [Paper](https://arxiv.org/abs/2505.18279)
- **Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction** (2026) [Paper](https://arxiv.org/abs/2611.10439) — MixUA distills user-agent trajectories into lessons and assigns each one to a user-agent pair, user, agent, or global scope, based on whom it benefits and what it may disclose.
- [47] **Amory: Building coherent narrative-driven agent memory through agentic reasoning** (2026) [Paper](https://aclanthology.org/2026.eacl-long.183/)
- [48] **Zep: a temporal knowledge graph architecture for agent memory** (2025) [Paper](https://arxiv.org/abs/2501.13956)
- [49] **SpeakerMem-R1: Speaker-Centered Dual-Track Memory for Multi-Party Dialogue** (2026) [Paper](https://arxiv.org/abs/2609.26780)
- [54] **Generative agents: Interactive simulacra of human behavior** (2023) [Paper](https://arxiv.org/abs/2304.03442)
- [57] **Autonomous agents for collaborative task under information asymmetry** (2024) [Paper](https://arxiv.org/abs/2406.14928) [Code](https://github.com/thunlp/iAgents)
- [61] **Memory as Asset: From Agent-centric to Human-centric Memory Management** (2026) [Paper](https://arxiv.org/abs/2603.14212)

#### Updating and Maintaining Team Memory

- [63] **SimpleMem: Efficient lifelong memory for LLM agents** (2026) [Paper](https://arxiv.org/abs/2601.02553) [Code](https://github.com/aiming-lab/SimpleMem)
- [64] **Reflexion: language agents with verbal reinforcement learning** (2023) [Paper](https://doi.org/10.52202/075280-0377) [Code](https://github.com/noahshinn/reflexion)
- [68] **LightMem: Lightweight and efficient memory-augmented generation** (2026) [Paper](https://arxiv.org/abs/2510.18866) [Code](https://github.com/zjunlp/LightMem)
- [72] **Consistent Conversational State for Virtual Agents: Slot-Based Memory for Accurate Fact Retrieval** (2026) [Paper](https://doi.org/10.1145/3806774.3832787)
- [74] **PROV-AGENT: Unified provenance for tracking AI agent interactions in agentic workflows** (2025) [Paper](https://doi.org/10.1109/eScience65000.2025.00093)
- [75] **ESAA-Conversational: An Event-Sourced Memory Layer for Continuity, Handoff, and Curation Across Heterogeneous LLM Coding Agents** (2026) [Paper](https://arxiv.org/abs/2606.23752)
- [78] **MemoryBank: Enhancing large language models with long-term memory** (2024) [Paper](https://arxiv.org/abs/2305.10250)
- [80] **Memory sandbox: Transparent and interactive memory management for conversational agents** (2023) [Paper](https://doi.org/10.1145/3586182.3615796)
- [81] **AtomMem: Learnable Dynamic Agentic Memory with Atomic Memory Operation** (2026) [Paper](https://arxiv.org/abs/2601.08323)
- [83] **MemGPT: Towards LLMs as operating systems** (2023) [Paper](https://arxiv.org/abs/2310.08560) [Code](https://github.com/letta-ai/letta)

#### Retrieving and Using Evidence

- [15] **Org-Agent: Beyond Personal Assistants Towards Organizational Agents** (2026) [Paper](https://arxiv.org/abs/2609.34392)
- [85] **Retrieval-augmented generation for knowledge-intensive NLP tasks** (2020) [Paper](https://arxiv.org/abs/2005.11401)
- [89] **ConvMemory v3: A Validity Context Layer for Conversational Memory via Target-Conditioned Relation Verification** (2026) [Paper](https://arxiv.org/abs/2606.26753)
- [91] **Self-RAG: Learning to retrieve, generate, and critique through self-reflection** (2024) [Paper](https://arxiv.org/abs/2310.11511)
- [98] **From local to global: A graph RAG approach to query-focused summarization** (2024) [Paper](https://arxiv.org/abs/2404.16130) [Code](https://github.com/microsoft/graphrag)
- [99] **Raptor: Recursive abstractive processing for tree-organized retrieval** (2024) [Paper](https://arxiv.org/abs/2401.18059)
- [105] **HippoRAG: Neurobiologically inspired long-term memory for large language models** (2024) [Paper](https://arxiv.org/abs/2405.14831) [Code](https://github.com/OSU-NLP-Group/HippoRAG)
- [107] **A-MEM: Agentic Memory for LLM Agents** (2025) [Paper](https://arxiv.org/abs/2502.12110)
- [113] **EviMem: Evidence-Gap-Driven Iterative Retrieval for Long-Term Conversational Memory** (2026) [Paper](https://arxiv.org/abs/2604.27695)
- [128] **Rashomon Memory: Towards Argumentation-Driven Retrieval for Multi-Perspective Agent Memory** (2026) [Paper](https://arxiv.org/abs/2604.03588)

#### Evaluation Dimensions and Research Evidence

- [132] **GroupMemBench: Benchmarking LLM Agent Memory in Multi-Party Conversations** (2026) [Paper](https://arxiv.org/abs/2605.14498)
- [133] **LongMemEval: Benchmarking chat assistants on long-term interactive memory** (2025) [Paper](https://arxiv.org/abs/2410.10813)
- [134] **Evaluating very long-term conversational memory of LLM agents** (2024) [Paper](https://snap-research.github.io/locomo/)
- [135] **MemoryArena: Benchmarking agent memory in interdependent multi-session agentic tasks** (2026) [Paper](https://arxiv.org/abs/2602.16313)
- [143] **Evaluating long-horizon memory for multi-party collaborative dialogues** (2026) [Paper](https://doi.org/10.1145/3770855.3817589)
- [145] **RAGTrace: Understanding and refining retrieval-generation dynamics in retrieval-augmented generation** (2025) [Paper](https://doi.org/10.1145/3746059.3747741)
- [150] **HUSH-Bench: Measuring Memory-Use Boundaries for Sensitive History in Conversational Agents** (2026) [Paper](https://arxiv.org/abs/2606.06055)
- [151] **Collaborative Document Editing with Multiple Users and AI Agents** (2026) [Paper](https://arxiv.org/abs/2509.11826)

### Requirement Processing and Task Planning

Teams elicit member-specific requirements, validate task dependencies and constraints, and confirm who has authority and responsibility for each commitment. Plan repair can reopen confirmed handoffs, so the survey examines both feasibility and stability.

**Figure 5.** From member requirements to a revisable team plan. In the example, the team selects P1 to preserve a slot for recovery. [Original PDF](figures/pictureC.pdf)

[![Planning from an attributed requirements ledger through validation, scheduling, and revision](figures/task-planning.svg)](figures/pictureC.pdf)

#### Requirements Elicitation and Constraint Modeling

- [15] **Org-Agent: Beyond Personal Assistants Towards Organizational Agents** (2026) [Paper](https://arxiv.org/abs/2609.34392)
- [16] **GroupTravelBench: Benchmarking LLM Agents on Multi-Person Travel Planning** (2026) [Paper](https://arxiv.org/abs/2605.25200)
- [153] **Intention is choice with commitment** (1990) [Paper](https://doi.org/10.1016/0004-3702%2890%2990055-5)
- [154] **Decision-Oriented Dialogue for Human-AI Collaboration** (2024) [Paper](https://doi.org/10.1162/tacl_a_00679)
- [155] **Leveraging Large Language Models for Collective Decision-Making** (2025) [Paper](https://arxiv.org/abs/2311.04928)

#### Task Decomposition, Validation, and Assignment

- [156] **Plan-and-Solve Prompting: Improving Zero-Shot Chain-of-Thought Reasoning by Large Language Models** (2023) [Paper](https://arxiv.org/abs/2305.04091)
- [157] **Tree of Thoughts: Deliberate Problem Solving with Large Language Models** (2023) [Paper](https://arxiv.org/abs/2305.10601)
- [158] **ADaPT: As-Needed Decomposition and Planning with Language Models** (2024) [Paper](https://arxiv.org/abs/2311.05772)
- [25] **LLMs as Planning Formalizers: A Survey for Leveraging Large Language Models to Construct Automated Planning Models** (2025) [Paper](https://aclanthology.org/2025.findings-acl.1291/)
- [161] **LLM+P: Empowering Large Language Models with Optimal Planning Proficiency** (2023) [Paper](https://arxiv.org/abs/2304.11477)
- [162] **LLMs Can't Plan, But Can Help Planning in LLM-Modulo Frameworks** (2024) [Paper](https://arxiv.org/abs/2402.01817)
- [163] **A Formal Analysis and Taxonomy of Task Allocation in Multi-Robot Systems** (2004) [Paper](https://doi.org/10.1177/0278364904045564)
- [164] **The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver** (1980) [Paper](https://doi.org/10.1109/TC.1980.1675516)

#### Plan Selection, Confirmation, and Revision

- [168] **Enhancing AI-Assisted Group Decision Making through LLM-Powered Devil's Advocate** (2024) [Paper](https://doi.org/10.1145/3640543.3645199)
- [169] **RADAR-X: An Interactive Mixed Initiative Planning Interface Pairing Contrastive Explanations and Revised Plan Suggestions** (2022) [Paper](https://doi.org/10.1609/icaps.v32i1.19837)
- [170] **MAPGEN: mixed-initiative planning and scheduling for the Mars Exploration Rover mission** (2004) [Paper](https://doi.org/10.1109/MIS.2004.1265878)
- [171] **Plan Stability: Replanning versus Plan Repair** (2006) [Paper](https://strathprints.strath.ac.uk/2776/)

#### Evaluation Dimensions and Empirical Evidence

- [10] **Bringing everyone to the table: An experimental study of LLM-facilitated group decision making** (2026) [Paper](https://doi.org/10.1145/3816907)
- [16] **GroupTravelBench: Benchmarking LLM Agents on Multi-Person Travel Planning** (2026) [Paper](https://arxiv.org/abs/2605.25200)
- [172] **PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change** (2023) [Paper](https://arxiv.org/abs/2206.10498)
- [173] **TravelPlanner: A Benchmark for Real-World Planning with Language Agents** (2024) [Paper](https://arxiv.org/abs/2402.01622)

### Collaborative Execution and Dynamic Coordination

Collaborative execution depends on acknowledged handoffs, current inputs, and clear responsibility. The survey compares how teams detect breakdowns, repair affected dependencies, and transfer control with enough context for a human to act.

**Figure 6.** Versioned handoffs, dependency repair after an upstream edit, and human oversight with work resuming from a recorded checkpoint. [Original PDF](figures/pictureD_execution.pdf)

[![Collaborative execution mechanisms for handoffs, dependency repair, and human oversight](figures/collaborative-execution.svg)](figures/pictureD_execution.pdf)

#### Execution Organization and Handoffs

- [22] **MetaGPT: Meta programming for a multi-agent collaborative framework** (2024) [Paper](https://arxiv.org/abs/2308.00352) [Code](https://github.com/FoundationAgents/MetaGPT)
- [75] **ESAA-Conversational: An Event-Sourced Memory Layer for Continuity, Handoff, and Curation Across Heterogeneous LLM Coding Agents** (2026) [Paper](https://arxiv.org/abs/2606.23752)
- [174] **Towards flexible teamwork** (1997) [Paper](https://doi.org/10.1613/jair.433)
- [175] **COLLAGEN: A collaboration manager for software interface agents** (1998) [Paper](https://www.media.mit.edu/gnl/discint00/papers/rich-TR97-21a.pdf)
- [177] **AgentVerse: Facilitating multi-agent collaboration and exploring emergent behaviors** (2024) [Paper](https://arxiv.org/abs/2308.10848) [Code](https://github.com/OpenBMB/AgentVerse)
- [178] **Beyond Rule-Based Workflows: An Information-Flow-Orchestrated Multi-Agents Paradigm via Agent-to-Agent Communication from CORAL** (2026) [Paper](https://arxiv.org/abs/2601.09883)
- [179] **AgentRadio: Passive Awareness for Long-Horizon Multi-Agent Collaboration** (2026) [Paper](https://arxiv.org/abs/2607.28430)

#### Dependency and Breakdown Coordination

- [15] **Org-Agent: Beyond Personal Assistants Towards Organizational Agents** (2026) [Paper](https://arxiv.org/abs/2609.34392)
- [17] **ProACT: Towards Breakdown-Aware Proactive Agent in Multi-User Collaboration** (2026) [Paper](https://arxiv.org/abs/2607.03730)
- [180] **Continual collaborative planning for mixed-initiative action and interaction** (2008) [Paper](https://ifaamas.org/Proceedings/aamas08/proceedings/pdf/paper/AAMAS08_0665.pdf)
- [188] **Worse Together: How Performance Breaks Down in Multi-User Multi-Agent Teams** (2026) [Paper](https://arxiv.org/abs/2610.00583)
- [189] **Why do multi-agent LLM systems fail?** (2025) [Paper](https://arxiv.org/abs/2503.13657)
- [191] **Magentic-One: A generalist multi-agent system for solving complex tasks** (2024) [Paper](https://arxiv.org/abs/2411.04468)

#### Human Oversight and Control Transfer

- [176] **A disaster response system based on human-agent collectives** (2016) [Paper](https://doi.org/10.1613/jair.5098)
- [194] **AgentCoord: Visually exploring coordination strategy for LLM-based multi-agent collaboration** (2025) [Paper](https://doi.org/10.1016/j.cag.2025.104338)
- [195] **Observable and attention-directing BDI agents for human-autonomy teaming** (2021) [Paper](https://arxiv.org/abs/2110.12579)
- [198] **Teammates instead of tools: The impacts of level of autonomy on mission performance and human–agent teaming dynamics in multi-agent distributed teams** (2022) [Paper](https://doi.org/10.3389/frobt.2022.782134)
- [201] **Human-robot mutual adaptation in shared autonomy** (2017) [Paper](https://arxiv.org/abs/1701.07851)
- [205] **Considering human's non-deterministic behavior and his availability state when designing a collaborative human-robots system** (2016) [Paper](https://doi.org/10.1109/IROS.2016.7759646)

#### Evaluation Dimensions and Evidence

- [18] **DocuTeam: Mixed-Initiative Multi-Agent Discussions around Evolving Documents** (2026) [Paper](https://arxiv.org/abs/2609.29309)
- [151] **Collaborative Document Editing with Multiple Users and AI Agents** (2026) [Paper](https://arxiv.org/abs/2509.11826)
- [179] **AgentRadio: Passive Awareness for Long-Horizon Multi-Agent Collaboration** (2026) [Paper](https://arxiv.org/abs/2607.28430)
- [205] **Considering human's non-deterministic behavior and his availability state when designing a collaborative human-robots system** (2016) [Paper](https://doi.org/10.1109/IROS.2016.7759646)

### Privacy Protection and Permission Governance

Governance checks whether disclosure fits the context, whether a role can perform an action, and whether the task needs the information. The survey follows these checks through intake, storage, retrieval, transfer, and changes in a member's permissions.

**Figure 7.** Disclosure decisions, controls at each stage, and permission continuity in multi-user agent systems. [Original PDF](figures/E_privacy-governance.pdf)

[![Disclosure checks, stage-level privacy controls, and permission continuity](figures/privacy-governance.svg)](figures/E_privacy-governance.pdf)

#### Governance Methods and Their Intervention Points

- [12] **GroupGPT: A Token-efficient and Privacy-preserving Agentic Framework for Multi-User Chat Assistant** (2026) [Paper](https://arxiv.org/abs/2603.01059)
- [19] **AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems** (2026) [Paper](https://arxiv.org/abs/2609.12320)
- [211] **Can LLMs Make (Personalized) Access Control Decisions?** (2025) [Paper](https://arxiv.org/abs/2511.20284)
- [212] **Need to Know: Contextual-Integrity-Grounded Query Rewriting for Privacy-Conscious LLM Delegation** (2026) [Paper](https://aclanthology.org/2026.emnlp-main.300/)
- [213] **Privacy-R1: Privacy-Aware Multi-LLM Agent Collaboration via Reinforcement Learning** (2026) [Paper](https://aclanthology.org/2026.acl-long.2130/)
- [214] **PrivacySkills: How Privacy Guidance Shapes Source Selection in LLM Agents** (2026) [Paper](https://arxiv.org/abs/2609.35937)
- [215] **Privacy in Action: Towards Realistic Privacy Mitigation and Evaluation for LLM-Powered Agents** (2025) [Paper](https://aclanthology.org/2025.findings-emnlp.925/)
- [218] **Permissioned LLMs: Enforcing Access Control in Large Language Models** (2025) [Paper](https://proceedings.neurips.cc/paperfiles/paper/2025/file/754612bde73a8b65ad8743f1f6d8ddf6-Paper-Conference.pdf)
- [220] **Role-Conditioned Refusals: Evaluating Access Control Reasoning in Large Language Models** (2026) [Paper](https://aclanthology.org/2026.findings-eacl.316/)

#### Permission Continuity Across the Information Lifecycle

- [2] **Multi-User Large Language Model Agents** (2026) [Paper](https://arxiv.org/abs/2604.08567)
- [9] **AgentLeak: A Benchmark for Internal-Channel Privacy Leakage in Multi-Agent LLM Systems** (2026) [Paper](https://doi.org/10.1109/ACCESS.2026.3704541)
- [14] **Collaborative memory: Multi-user memory sharing in LLM agents with dynamic access control** (2025) [Paper](https://arxiv.org/abs/2505.18279)
- [19] **AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems** (2026) [Paper](https://arxiv.org/abs/2609.12320)
- [224] **AgentCrypt: Advancing Privacy and Secure Computation in AI Agent Collaboration** (2025) [Paper](https://eprint.iacr.org/2025/2216)

#### Evaluation Dimensions and Interpretation

- [208] **AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents** (2025) [Paper](https://proceedings.neurips.cc/paperfiles/paper/2025/file/c9826b9ea5e1b49b256329934a578d83-Paper-DatasetsandBenchmarksTrack.pdf)
- [212] **Need to Know: Contextual-Integrity-Grounded Query Rewriting for Privacy-Conscious LLM Delegation** (2026) [Paper](https://aclanthology.org/2026.emnlp-main.300/)
- [221] **AgentSecBench: Measuring Prompt Injection, Privacy Leakage, and Tool-Use Integrity in LLM Agents** (2026) [Paper](https://arxiv.org/abs/2605.26269)
- [225] **CIMemories: A Compositional Benchmark for Contextual Integrity in LLMs** (2026) [Paper](https://proceedings.iclr.cc/paperfiles/paper/2026/file/9a2bcfaf383638e166162a25b6dff125-Paper-Conference.pdf)
- [227] **PrivaCI-Bench: Evaluating Privacy with Contextual Integrity and Legal Compliance** (2025) [Paper](https://aclanthology.org/2025.acl-long.518/)
- [228] **PrivacyAlign: Contextual Privacy Alignment for LLM Agents** (2026) [Paper](https://arxiv.org/abs/2606.21710)
- [229] **PiSAs: Benchmarking Contextual Integrity in Multi-User Agentic Systems** (2026) [Paper](https://arxiv.org/abs/2607.05318)

### Result Verification and Feedback-Driven Improvement

Teams check deliverables against source evidence, member requirements, and task outcomes. The survey follows findings through revision and sign-off, then examines how feedback can be reused within its authorized scope.

**Figure 8.** Evidence checks on draft v1, traced revision and sign-off on v2, and feedback authorization for conditional reuse. [Original PDF](figures/pictureF_verification.pdf)

[![Deliverable verification, traced revision and sign-off, and authorized feedback reuse](figures/verification-feedback.svg)](figures/pictureF_verification.pdf)

#### Result Verification for Multi-User Deliverables

- [13] **AI can help humans find common ground in democratic deliberation** (2024) [Paper](https://doi.org/10.1126/science.adq2852)
- [20] **MAP: Multi-user Personalization with Collaborative LLM-powered Agents** (2025) [Paper](https://doi.org/10.1145/3706599.3719853)
- [21] **RovoDev Code Reviewer: A Large-Scale Online Evaluation of LLM-based Code Review Automation at Atlassian** (2026) [Paper](https://doi.org/10.1145/3786583.3786851)
- [34] **LLM agents for coordinating multi-user information gathering** (2025) [Paper](https://aclanthology.org/2025.findings-acl.916/)
- [230] **When ChatGPT joins the team: a mixed-methods study of AI-mediated collaborative lesson design** (2026) [Paper](https://doi.org/10.3389/feduc.2026.1751618)
- [231] **FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation** (2023) [Paper](https://aclanthology.org/2023.emnlp-main.741/) [Code](https://github.com/shmsw25/FActScore)
- [232] **G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment** (2023) [Paper](https://aclanthology.org/2023.emnlp-main.153/)
- [233] **CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing** (2024) [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/file/fef126561bbf9d4467dbb8d27334b8fe-Paper-Conference.pdf)
- [234] **Chain-of-Verification Reduces Hallucination in Large Language Models** (2024) [Paper](https://aclanthology.org/2024.findings-acl.212/)
- [235] **Generative AI in simulation debriefings: an exploratory study using the Team-FIRST framework and qualitative feedback from simulation experts and learners** (2026) [Paper](https://doi.org/10.1186/s41077-026-00407-0)
- [236] **BitsAI-CR: Automated Code Review via LLM in Practice** (2025) [Paper](https://doi.org/10.1145/3696630.3728552)
- [237] **MAMM-Refine: A Recipe for Improving Faithfulness in Generation with Multi-Agent Collaboration** (2025) [Paper](https://aclanthology.org/2025.naacl-long.498/)
- [238] **ChatEval: Towards Better LLM-based Evaluators through Multi-Agent Debate** (2024) [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/file/25cc3adf8c85f7c70989cb8a97a691a7-Paper-Conference.pdf) [Code](https://github.com/thunlp/ChatEval)
- [239] **Voting or Consensus? Decision-Making in Multi-Agent Debate** (2025) [Paper](https://aclanthology.org/2025.findings-acl.606/)
- **More Agents Is All You Need** (2024) [Paper](https://arxiv.org/abs/2402.05120) [Code](https://github.com/MoreAgentsIsAllYouNeed/AgentForest) — Agent Forest samples answers from multiple agents and selects the final answer by majority vote.
- [240] **Guidelines for Human-AI Interaction** (2019) [Paper](https://doi.org/10.1145/3290605.3300233)
- [241] **To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making** (2021) [Paper](https://doi.org/10.1145/3449287)
- [242] **Self-Refine: Iterative Refinement with Self-Feedback** (2023) [Paper](https://doi.org/10.52202/075280-2019) [Code](https://github.com/madaan/self-refine)
- [243] **RL4F: Generating Natural Language Feedback with Reinforcement Learning for Repairing Model Outputs** (2023) [Paper](https://aclanthology.org/2023.acl-long.427/)

#### Mechanisms for Continuous Feedback-Driven Improvement

- [64] **Reflexion: language agents with verbal reinforcement learning** (2023) [Paper](https://doi.org/10.52202/075280-0377) [Code](https://github.com/noahshinn/reflexion)
- [242] **Self-Refine: Iterative Refinement with Self-Feedback** (2023) [Paper](https://doi.org/10.52202/075280-2019) [Code](https://github.com/madaan/self-refine)
- [248] **ExpeL: LLM Agents Are Experiential Learners** (2024) [Paper](https://doi.org/10.1609/aaai.v38i17.29936)
- [249] **Memory-Assisted Prompt Editing to Improve GPT-3 after Deployment** (2022) [Paper](https://aclanthology.org/2022.emnlp-main.183/)
- [250] **AutoGuide: Automated Generation and Selection of Context-Aware Guidelines for Large Language Model Agents** (2024) [Paper](https://doi.org/10.52202/079017-3811)
- [251] **Feedback by Design: Understanding and Overcoming User Feedback Barriers in Conversational Agents** (2026) [Paper](https://doi.org/10.1145/3772318.3791600)
- [252] **Deep Reinforcement Learning from Human Preferences** (2017) [Paper](https://papers.nips.cc/paper_files/paper/2017/hash/d5e2c0adad503c91f91df240d0cd4e49-Abstract.html)

#### Evaluation Dimensions and Evidential Boundaries

- [21] **RovoDev Code Reviewer: A Large-Scale Online Evaluation of LLM-based Code Review Automation at Atlassian** (2026) [Paper](https://doi.org/10.1145/3786583.3786851)
- [236] **BitsAI-CR: Automated Code Review via LLM in Practice** (2025) [Paper](https://doi.org/10.1145/3696630.3728552)
- [245] **Large Language Models Cannot Self-Correct Reasoning Yet** (2024) [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html)
- [246] **Deep Learning-based Code Reviews: A Paradigm Shift or a Double-Edged Sword?** (2025) [Paper](https://doi.org/10.1109/ICSE55347.2025.00060)
- [247] **When combinations of humans and AI are useful: A systematic review and meta-analysis** (2024) [Paper](https://doi.org/10.1038/s41562-024-02024-1)

## Empirical Evidence

The survey compares findings and their limits across nine settings. It reports outcomes such as fact coverage, review workload, intervention quality, and privacy leakage alongside the conditions under which they were measured. [Evidence table](docs/evidence.md) · [Table I in the manuscript](docs/team_agents_survey.pdf#page=16)

## Open Challenges and Future Directions

- **Preserving decision status.** Track who made a proposal, who approved it, and how quickly corrections reach the people affected.
- **Maintaining permissions across stages.** Test whether access changes propagate to summaries, memory records, tools, and delegated tasks.
- **Measuring human effort and commitment stability.** Track model costs alongside checking and rework by role, and count the confirmed handoffs reopened by a repair.
- **Evaluating sustained collaboration.** Use settings with distinct roles and authority, and measure commitment fulfillment, memory drift, and the effects of feedback reuse over time. [Section IX](docs/team_agents_survey.pdf#page=15)

## Benchmarks

Selected evaluations from the survey. Appendix A's method–dataset pairings appear in the [next section](#selected-code-and-data-resources).

| Benchmark | Area | What it evaluates | Paper | Code / Data |
| --- | --- | --- | --- | --- |
| PEOPLEJOIN-QA | Information sharing | Question answering when relevant evidence is distributed across simulated teammates. | [[Paper]](https://aclanthology.org/2025.findings-acl.916/) | [GitHub](https://github.com/microsoft/peoplejoin/tree/main/data) |
| ProACT evaluation | Multi-user coordination | Appropriateness of interventions for coordination breakdowns in offline conversation turns. | [[Paper]](https://arxiv.org/abs/2607.03730) | — |
| GroupMemBench | Team memory | Synthetic multi-party conversations with speaker- and asker-specific queries and knowledge updates. | [[Paper]](https://arxiv.org/abs/2605.14498) | [GitHub](https://github.com/UCSB-NLP-Chang/GroupMemBench) · [Data](https://huggingface.co/datasets/kimperyang/GroupMemBench) |
| EverMemBench | Team memory | Collaborative dialogue with multi-hop recall and temporal reasoning. | [[Paper]](https://doi.org/10.1145/3770855.3817589) | [GitHub](https://github.com/EverMind-AI/EverMemBench) |
| LongMemEval | Conversational memory | Long-term recall, temporal reasoning, updates, and abstention across chat sessions. | [[Paper]](https://arxiv.org/abs/2410.10813) | [GitHub](https://github.com/xiaowu0162/LongMemEval) |
| LoCoMo | Conversational memory | Very long multi-session dialogue with question answering, event summarization, and dialogue generation. | [[Paper]](https://arxiv.org/abs/2402.17753) | [Project](https://snap-research.github.io/locomo/) |
| MemoryArena | Agent memory | Interdependent tasks that test whether earlier sessions inform later actions. | [[Paper]](https://arxiv.org/abs/2602.16313) | [Project](https://memoryarena.github.io/) |
| Mem-Gallery | Multimodal memory | Long-term multimodal conversational memory for MLLM agents. | [[Paper]](https://aclanthology.org/2026.acl-long.1892/) | [GitHub](https://github.com/YuanchenBei/Mem-Gallery) |
| TREC iKAT 2025 | Conversational search | Offline and interactive evaluation with conversational topics and personalization context. | [[Paper]](https://doi.org/10.1145/3805712.3808591) | [Website](https://www.trecikat.com/) |
| GroupTravelBench | Multi-user planning | Preference elicitation and itinerary outcomes in multi-turn group travel planning. | [[Paper]](https://arxiv.org/abs/2605.25200) | [GitHub](https://github.com/small-xiangcheng/GroupTravelbench) |
| MUSES-Bench | Organizational tasks | Instruction selection, meeting coordination, cross-user access, and personalized question answering. | [Benchmark paper](https://arxiv.org/abs/2604.08567) · [Org-Agent evaluation](https://arxiv.org/abs/2609.34392) | [Code](https://github.com/Kordi-AI/Multi-User-LLM-Agent/tree/main/muses_bench) · [Scenarios](https://github.com/Kordi-AI/Multi-User-LLM-Agent/tree/main/data/scenarios) |
| PlanBench | Planning | Formal planning and reasoning about state changes. | [[Paper]](https://arxiv.org/abs/2206.10498) | [GitHub](https://github.com/karthikv792/LLMs-Planning) |
| TravelPlanner | Planning | Travel itineraries under real-world constraints. | [[Paper]](https://arxiv.org/abs/2402.01622) | [GitHub](https://github.com/OSU-NLP-Group/TravelPlanner) |
| AIM evaluation | Governed multi-user memory | Visibility decisions and execution of authorized memory operations. | [[Paper]](https://arxiv.org/abs/2609.12320) | — |
| AgentLeak | Privacy evaluation | Leakage visible in final outputs, inter-agent messages, and other internal channels. | [[Paper]](https://doi.org/10.1109/ACCESS.2026.3704541) | [GitHub](https://github.com/Privatris/AgentLeak) |
| AgentDAM | Privacy evaluation | Disclosure behavior of web agents under contextual privacy requirements. | [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c9826b9ea5e1b49b256329934a578d83-Abstract-Datasets_and_Benchmarks_Track.html) | [GitHub](https://github.com/facebookresearch/ai-agent-privacy) |
| CIMemories | Privacy evaluation | Compositional contextual integrity across information flows. | [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9a2bcfaf383638e166162a25b6dff125-Abstract-Conference.html) | [GitHub](https://github.com/facebookresearch/CIMemories) |
| DelegateCI-Bench | Privacy in delegation | Whether delegated queries remove unnecessary sensitive details while preserving information needed for the task. | [[Paper]](https://aclanthology.org/2026.emnlp-main.300/) | [GitHub](https://github.com/QianFan625/Need2know) · [Data](https://huggingface.co/datasets/Qianfan625/DelegateCI) |
| PrivaCI-Bench | Privacy evaluation | Contextual integrity and legal compliance in privacy assessment. | [[Paper]](https://aclanthology.org/2025.acl-long.518/) | [GitHub](https://github.com/HKUST-KnowComp/PrivaCI-Bench) |
| HUSH-Bench | Privacy and memory | Boundaries on using sensitive conversational history. | [[Paper]](https://arxiv.org/abs/2606.06055) | — |
| PiSAs | Multi-user privacy | Task-contextual appropriateness and per-user visibility scopes. | [[Paper]](https://arxiv.org/abs/2607.05318) | [GitHub](https://github.com/ServiceNow/PiSAs) · [Data](https://huggingface.co/datasets/ServiceNow/PiSAs) |

## Selected Code and Data Resources

The method–benchmark pairings follow the evaluations reported in the cited studies. Bracketed numbers refer to the manuscript's bibliography. [Appendix A, Table II](docs/team_agents_survey.pdf#page=21)

| Method | Method description | Dataset / benchmark | Dataset / benchmark description |
| --- | --- | --- | --- |
| [PEOPLEJOIN (Reactive)](https://github.com/microsoft/peoplejoin) | Decides whom to contact and what to ask as teammates provide new information [34]. | [PEOPLEJOIN-QA](https://github.com/microsoft/peoplejoin/tree/main/data) | Tests tabular question answering when evidence is distributed across simulated teammates. |
| [iAgents](https://github.com/thunlp/iAgents) | Lets each person’s agent retrieve local evidence and exchange relevant clues with other agents [57]. | [InformativeBench](https://github.com/thunlp/iAgents/tree/main/data) | Tests information retrieval, reasoning, and scheduling when collaborators hold different information. |
| [SpeakerMem-R1](https://github.com/2022hpsk/SpeakerMemR1) | Retrieves evidence from speaker-attributed messages and derived person- and group-level memories [49]. | [GroupMemBench](https://github.com/UCSB-NLP-Chang/GroupMemBench), [EverMemBench](https://github.com/EverMind-AI/EverMemBench) | GroupMemBench tests group-history QA. EverMemBench tests recall and reasoning over evolving multi-party conversations [132], [143]. |
| [Need-to-Know](https://github.com/QianFan625/Need2know) | Rewrites queries before delegation to preserve task-essential details and remove unnecessary sensitive content [212]. | [DelegateCI-Bench](https://huggingface.co/datasets/Qianfan625/DelegateCI) | Labels sensitive spans by task necessity to evaluate disclosure and preservation of essential information. |
| [Habermas Machine](https://github.com/google-deepmind/habermas_machine) | Ranks candidate group statements by predicted member preferences and revises them using member critiques [13]. | [Habermas Machine data](https://zenodo.org/records/13821140) | Deliberation prompts, individual opinions, candidate group statements, and human feedback for training and evaluation. |
| [SimpleMem](https://github.com/aiming-lab/SimpleMem) | Compresses dialogue into indexed memory units and consolidates related entries [63]. | [GroupMemBench](https://github.com/UCSB-NLP-Chang/GroupMemBench) | The Org-Agent study uses this group-history QA benchmark to evaluate SimpleMem on cross-user memory and knowledge use [15]. |
| [ChatDev](https://github.com/OpenBMB/ChatDev/tree/chatdev1.0) | Coordinates design, coding, and testing through role-specific dialogues and artifact handoffs [41]. | [SRDD](https://github.com/OpenBMB/ChatDev/tree/chatdev1.0/SRDD) | Software requirement prompts spanning education, work, daily life, games, and creative tools. |
| [ADaPT](https://github.com/archiki/ADaPT) | Recursively decomposes tasks when a single executor cannot complete them [158]. | [WebShop](https://github.com/princeton-nlp/WebShop) | Interactive shopping tasks that require searching and selecting products under user-specified constraints. |
| [AgentRadio](https://github.com/Coral-Protocol/AgentRadio) | Delivers teammates’ messages in the background so agents can incorporate new findings during execution [179]. | [SWE-Atlas QnA](https://huggingface.co/datasets/ScaleAI/SWE-Atlas-QnA) | Read-only codebase questions over production repositories, scored against task-specific answer rubrics. |
| [Magentic-One](https://github.com/microsoft/autogen/tree/v0.4.4/python/packages/autogen-magentic-one) | Uses a progress ledger to detect stalls, revise plans, and select the next specialist agent [191]. | [AssistantBench](https://huggingface.co/datasets/AssistantBench/AssistantBench) | Realistic web tasks that require finding information across pages and synthesizing answers. |

## Comparison of Representative Approaches

The themes indicate which collaborative functions each mechanism addresses. The evaluation setting shows where it was studied and helps readers assess how far the evidence applies to human teams. [Appendix B, Table III](docs/team_agents_survey.pdf#page=22)

| Approach | Mechanism | Themes | Evaluation setting |
| --- | --- | --- | --- |
| MUCA [3] | Selects when to respond, whom to address, and what to say. | III | Small-group discussions with human participants |
| Reactive on PEOPLEJOIN [34] | Adapts follow-up questions to information gathered from users. | III | Question answering with simulated users |
| GroupGPT [12] | Gates replies locally and processes sensitive content before cloud generation. | III, VII | Annotated group chats and system tests |
| ProACT [17] | Detects coordination breakdowns and selects an intervention or stays silent. | III, VI | Offline evaluation of dialogue turns |
| SpeakerMem-R1 [49] | Links speaker-labeled messages to individual and group memory records. | IV | Multi-party dialogue memory benchmarks |
| Org-Agent [15] | Orders subtasks by dependency and uses cross-user memory and access constraints during execution. | IV, V, VI, VII | MUSES-Bench and GroupMemBench |
| AutoGen [40] | Coordinates tool use and code execution through agent conversations. | III, VI | Example applications, including coding tasks |
| MetaGPT [22] | Divides work among roles and passes structured artifacts between stages. | III, V, VI | Software engineering benchmarks |
| Habermas Machine [13] | Revises a group statement in response to members' critiques. | III, VIII | Human group deliberation |

III = information sharing, IV = team memory, V = planning, VI = execution and coordination, VII = privacy and permissions, VIII = verification and feedback.

## 💬Citation

[arXiv:2612.42483](https://arxiv.org/abs/2612.42483) · [PDF](https://arxiv.org/pdf/2612.42483)

```bibtex
@misc{liu2026teamagentsmultiusercollaboration,
      title={Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance}, 
      author={Jianxing Liu and Wan Huang and Siqi Meng and Yilin Xiao and Yu Liu and Lihong Wang and Xixi Rao and Xiangkun Wang and Chaofan Pan and Xuemei Cao and Chuang Zhou and Junnan Dong and Shengyuan Chen and Qinggang Zhang and Xiao Huang and Xin Yang and Lingfei Ren},
      year={2026},
      eprint={2612.42483},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2612.42483}, 
}
```

## 👥 Authors and Contact

Jianxing Liu†, Wan Huang†, Siqi Meng†, Yilin Xiao†‡, Yu Liu, Lihong Wang, Xixi Rao, Xiangkun Wang, Chaofan Pan, Xuemei Cao, Chuang Zhou, Junnan Dong, Shengyuan Chen, Qinggang Zhang, Xiao Huang, Xin Yang‡, and Lingfei Ren‡.

† Equal contribution. ‡ Corresponding authors. [Yilin Xiao](mailto:yilin.xiao@connect.polyu.hk) · [Lingfei Ren](mailto:renlf@swufe.edu.cn) · [Xin Yang](mailto:yangxin@swufe.edu.cn)

The authors are affiliated with Southwestern University of Finance and Economics, The Hong Kong Polytechnic University, Tencent YouTu Lab, and Jilin University. [Manuscript author affiliations](docs/team_agents_survey.pdf#page=1)

## Contributing

Open an issue or pull request to suggest a paper, benchmark, correction, or project. Include the title, a link to the primary source, and the survey theme it fits.
