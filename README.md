# Awesome Team Agents for Multi-User Collaboration

<!-- Paper badge and official URL -->
<!-- Slides badge and public URL -->
<!-- GitHub Stars and Forks badges -->

A curated collection of papers, benchmarks, and open-source projects accompanying **Team Agents for Multi-User Collaboration: A Survey of Methods, Settings, and Open Problems**.

<!-- Authors, affiliations, and contact -->

## Contents

- [Overview](#overview)
- [Related Surveys](#related-surveys)
- [Taxonomy](#taxonomy)
  - [Information Sharing and Communication Mechanisms in Teams](#information-sharing-and-communication-mechanisms-in-teams)
  - [Team Memory and Information Retrieval](#team-memory-and-information-retrieval)
  - [Requirement Processing and Task Planning](#requirement-processing-and-task-planning)
  - [Collaborative Execution and Dynamic Coordination](#collaborative-execution-and-dynamic-coordination)
  - [Privacy Protection and Permission Governance](#privacy-protection-and-permission-governance)
  - [Result Verification and Feedback-Driven Improvement](#result-verification-and-feedback-driven-improvement)
- [Benchmarks](#benchmarks)
- [Selected Code and Data Resources](#selected-code-and-data-resources)
- [Full Reference Index](docs/references.md)
- [Contributing](#contributing)

<!-- News and dated release entries -->

## Overview

A **team agent** supports interdependent work involving at least two human members. Members may contribute different information, hold different preferences or permissions, and share responsibility for a joint outcome. The repository includes studies with human participants, simulated-user evaluations, and agent-only studies of supporting mechanisms.

The survey compares systems across six themes and examines the outcomes each study measures, including information coverage, decision quality, coordination costs, and the effort members spend checking results.

For a formulation that represents multiple users’ private contexts, goals, and authority, see **Multi-User Large Language Model Agents** [[Paper]](https://arxiv.org/abs/2604.08567)

## Related Surveys

- (DIS 2026) **Group Conversational Agents: A Review of Designs that Support and Shape Group Interaction** [[Paper]](https://doi.org/10.1145/3800645.3812934)
- (arXiv 2025) **Beyond self-talk: A communication-centric survey of LLM-based multi-agent systems** [[Paper]](https://arxiv.org/abs/2502.14321)
- (2023) **The role of shared mental models in human-AI teams: a theoretical review** [[Paper]](https://doi.org/10.1080/1463922X.2022.2061080)
- (2017) **Cooperative Multi-Agent Planning: A Survey** [[Paper]](https://doi.org/10.1145/3128584)
- (Findings of ACL 2025) **LLMs as Planning Formalizers: A Survey for Leveraging Large Language Models to Construct Automated Planning Models** [[Paper]](https://aclanthology.org/2025.findings-acl.1291/)
- (2006) **Market-Based Multirobot Coordination: A Survey and Analysis** [[Paper]](https://doi.org/10.1109/JPROC.2006.876939)
- (2026) **Agents That Know Too Much: A Data-Centric Survey of Privacy in LLM Agents** [[Paper]](https://arxiv.org/abs/2606.26627)
- (2024) **When combinations of humans and AI are useful: A systematic review and meta-analysis** [[Paper]](https://doi.org/10.1038/s41562-024-02024-1)

## Taxonomy

<!-- Figure slot. Uncomment after adding the approved file.
<p align="center"><img src="figures/taxonomy.png" alt="Overview of the six survey themes" width="100%"></p>
-->

The lists below highlight representative papers. The [full reference index](docs/references.md) retains the manuscript’s reference numbers and shows where each work is first cited.

### Information Sharing and Communication Mechanisms in Teams

How do distributed knowledge, views, and intentions reach the right participants and become usable?

<!-- Figure slot. Uncomment after adding the approved file.
<p align="center"><img src="figures/information-sharing.png" alt="Communication relationships among humans and agents" width="100%"></p>
-->

#### Information Sharing Among Humans

- (PACM HCI 2026) **Bringing everyone to the table: An experimental study of LLM-facilitated group decision making** [[Paper]](https://doi.org/10.1145/3816907)
- (CHI 2020) **Bot in the bunch: Facilitating group chat discussion by improving efficiency and participation with a chatbot** [[Paper]](https://doi.org/10.1145/3313831.3376785)
- (PACM HCI 2023) **Improving non-native speakers' participation with an automatic agent in multilingual groups** [[Paper]](https://doi.org/10.1145/3567562)
- (PACM HCI 2021) **Moderator chatbot for deliberative discussion: Effects of discussion structure and discussant facilitation** [[Paper]](https://doi.org/10.1145/3449161)
- (PACM HCI 2022) **How should the agent communicate to the group? Communication strategies of a conversational agent in group chat discussions** [[Paper]](https://doi.org/10.1145/3555112)
- (PACM HCI 2023) **To Err is AI: imperfect interventions and repair in a conversational agent facilitating group chat discussions** [[Paper]](https://doi.org/10.1145/3579532)
- (PACM HCI 2021) **Bridging fluency disparity between native and nonnative speakers in multilingual multiparty collaboration using a clarification agent** [[Paper]](https://doi.org/10.1145/3479579)
- (PACM HCI 2025) **EchoMind: supporting real-time complex problem discussions through human-AI collaborative facilitation** [[Paper]](https://doi.org/10.1145/3757587)
- (PACM HCI 2025) **MeetMap: Real-time collaborative dialogue mapping with LLMs in online meetings** [[Paper]](https://doi.org/10.1145/3711030)
- (Science 2024) **AI can help humans find common ground in democratic deliberation** [[Paper]](https://doi.org/10.1126/science.adq2852)

#### Information Sharing Between Humans and Agents

- (CHI 1999) **Principles of mixed-initiative user interfaces** [[Paper]](https://doi.org/10.1145/302979.303030)
- (arXiv 2024) **Multi-user chat assistant (MUCA): a framework using LLMs to facilitate group conversations** [[Paper]](https://arxiv.org/abs/2401.04883)
- (arXiv 2026) **GroupGPT: A Token-efficient and Privacy-preserving Agentic Framework for Multi-User Chat Assistant** [[Paper]](https://arxiv.org/abs/2603.01059)
- (Findings of ACL 2025) **LLM agents for coordinating multi-user information gathering** [[Paper]](https://aclanthology.org/2025.findings-acl.916/)
- (arXiv 2026) **ProACT: Towards Breakdown-Aware Proactive Agent in Multi-User Collaboration** [[Paper]](https://arxiv.org/abs/2607.03730)
- (2026) **Should AI Teammates Give All the Answers? Examining the Role of Different AI Information-Sharing Techniques on Team Cognition in Human-AI Teams** [[Paper]](https://doi.org/10.1080/10447318.2025.2528988)
- (PACM HCI 2022) **Let's think together! Assessing shared mental models, performance, and trust in human-agent teams** [[Paper]](https://doi.org/10.1145/3492832)

#### Information Sharing Among Agents

- (NeurIPS 2023) **CAMEL: Communicative Agents for “Mind” Exploration of Large Language Model Society** [[Paper]](https://arxiv.org/abs/2303.17760) [[Code]](https://github.com/camel-ai/camel)
- (arXiv 2023) **AutoGen: Enabling next-gen LLM applications via multi-agent conversation** [[Paper]](https://arxiv.org/abs/2308.08155) [[Code]](https://github.com/microsoft/autogen)
- (ICLR 2024) **MetaGPT: Meta programming for a multi-agent collaborative framework** [[Paper]](https://arxiv.org/abs/2308.00352) [[Code]](https://github.com/FoundationAgents/MetaGPT)
- (ACL 2024) **ChatDev: Communicative agents for software development** [[Paper]](https://arxiv.org/abs/2307.07924) [[Code]](https://github.com/OpenBMB/ChatDev)
- (NeurIPS 2016) **Learning to communicate with deep multi-agent reinforcement learning** [[Paper]](https://arxiv.org/abs/1605.06676)
- (arXiv 2023) **A dynamic LLM-powered agent network for task-oriented agent collaboration** [[Paper]](https://arxiv.org/abs/2310.02170)
- (ICML 2019) **TarMAC: Targeted multi-agent communication** [[Paper]](https://proceedings.mlr.press/v97/das19a.html)
- (ICLR 2025) **Cut the crap: An economical communication pipeline for LLM-based multi-agent systems** [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbc461518c59a2a8d64e70e2c38c4a0e-Abstract-Conference.html)

### Team Memory and Information Retrieval

How can teams recover the source of a contribution, distinguish active decisions from superseded ones, and retrieve evidence for the current task?

<!-- Figure slot. Uncomment after adding the approved file.
<p align="center"><img src="figures/team-memory.png" alt="Attribution, revision, and evidence retrieval in team memory" width="100%"></p>
-->

#### Representing and Organizing Team Memory

- (EACL 2026) **Amory: Building coherent narrative-driven agent memory through agentic reasoning** [[Paper]](https://aclanthology.org/2026.eacl-long.183/)
- (arXiv 2025) **Zep: a temporal knowledge graph architecture for agent memory** [[Paper]](https://arxiv.org/abs/2501.13956)
- (arXiv 2026) **SpeakerMem-R1: Speaker-Centered Dual-Track Memory for Multi-Party Dialogue** [[Paper]](https://arxiv.org/abs/2609.26780)
- (2023) **Generative agents: Interactive simulacra of human behavior** [[Paper]](https://arxiv.org/abs/2304.03442)
- (arXiv 2025) **Collaborative memory: Multi-user memory sharing in LLM agents with dynamic access control** [[Paper]](https://arxiv.org/abs/2505.18279)
- (arXiv 2026) **AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems** [[Paper]](https://arxiv.org/abs/2609.12320)
- (NeurIPS 2024) **Autonomous agents for collaborative task under information asymmetry** [[Paper]](https://arxiv.org/abs/2406.14928) [[Code]](https://github.com/thinkwee/iAgents)
- (arXiv 2026) **Memory as Asset: From Agent-centric to Human-centric Memory Management** [[Paper]](https://arxiv.org/abs/2603.14212)

#### Updating and Maintaining Team Memory

- (arXiv 2026) **SimpleMem: Efficient lifelong memory for LLM agents** [[Paper]](https://arxiv.org/abs/2601.02553) [[Code]](https://github.com/aiming-lab/SimpleMem)
- (NeurIPS 2023) **Reflexion: language agents with verbal reinforcement learning** [[Paper]](https://doi.org/10.52202/075280-0377) [[Code]](https://github.com/noahshinn/reflexion)
- (ICLR 2026) **LightMem: Lightweight and efficient memory-augmented generation** [[Paper]](https://arxiv.org/abs/2510.18866) [[Code]](https://github.com/zjunlp/LightMem)
- (2026) **Consistent Conversational State for Virtual Agents: Slot-Based Memory for Accurate Fact Retrieval** [[Paper]](https://doi.org/10.1145/3806774.3832787)
- (2025) **PROV-AGENT: Unified provenance for tracking AI agent interactions in agentic workflows** [[Paper]](https://doi.org/10.1109/eScience65000.2025.00093)
- (arXiv 2026) **ESAA-Conversational: An Event-Sourced Memory Layer for Continuity, Handoff, and Curation Across Heterogeneous LLM Coding Agents** [[Paper]](https://arxiv.org/abs/2606.23752)
- (2024) **MemoryBank: Enhancing large language models with long-term memory** [[Paper]](https://arxiv.org/abs/2305.10250)
- (2023) **Memory sandbox: Transparent and interactive memory management for conversational agents** [[Paper]](https://doi.org/10.1145/3586182.3615796)
- (arXiv 2026) **AtomMem: Learnable Dynamic Agentic Memory with Atomic Memory Operation** [[Paper]](https://arxiv.org/abs/2601.08323)
- (arXiv 2023) **MemGPT: Towards LLMs as operating systems** [[Paper]](https://arxiv.org/abs/2310.08560) [[Code]](https://github.com/letta-ai/letta)

#### Retrieving and Using Evidence

- (NeurIPS 2020) **Retrieval-augmented generation for knowledge-intensive NLP tasks** [[Paper]](https://arxiv.org/abs/2005.11401)
- (arXiv 2026) **Beyond Memory Construction: Rethinking Memory Access for LLM-based Conversational Agents** [[Paper]](https://arxiv.org/abs/2609.33226)
- (arXiv 2026) **ConvMemory v3: A Validity Context Layer for Conversational Memory via Target-Conditioned Relation Verification** [[Paper]](https://arxiv.org/abs/2606.26753)
- (ICLR 2024) **Self-RAG: Learning to retrieve, generate, and critique through self-reflection** [[Paper]](https://arxiv.org/abs/2310.11511)
- (arXiv 2026) **SelRoute: Query-Type-Aware Routing for Long-Term Conversational Memory Retrieval** [[Paper]](https://arxiv.org/abs/2604.02431)
- (arXiv 2024) **From local to global: A graph RAG approach to query-focused summarization** [[Paper]](https://arxiv.org/abs/2404.16130) [[Code]](https://github.com/microsoft/graphrag)
- (ICLR 2024) **Raptor: Recursive abstractive processing for tree-organized retrieval** [[Paper]](https://arxiv.org/abs/2401.18059)
- (arXiv 2026) **Org-Agent: Beyond Personal Assistants Towards Organizational Agents** [[Paper]](https://arxiv.org/abs/2609.34392)
- (NeurIPS 2024) **HippoRAG: Neurobiologically inspired long-term memory for large language models** [[Paper]](https://arxiv.org/abs/2405.14831) [[Code]](https://github.com/OSU-NLP-Group/HippoRAG)
- (NeurIPS 2025) **A-MEM: Agentic Memory for LLM Agents** [[Paper]](https://arxiv.org/abs/2502.12110)
- (arXiv 2026) **EviMem: Evidence-Gap-Driven Iterative Retrieval for Long-Term Conversational Memory** [[Paper]](https://arxiv.org/abs/2604.27695)
- (arXiv 2026) **Rashomon Memory: Towards Argumentation-Driven Retrieval for Multi-Perspective Agent Memory** [[Paper]](https://arxiv.org/abs/2604.03588)

#### Evaluation and Observed Team Use

- (arXiv 2026) **GroupMemBench: Benchmarking LLM Agent Memory in Multi-Party Conversations** [[Paper]](https://arxiv.org/abs/2605.14498)
- (2026) **Evaluating long-horizon memory for multi-party collaborative dialogues** [[Paper]](https://doi.org/10.1145/3770855.3817589)
- (2025) **RAGTrace: Understanding and refining retrieval-generation dynamics in retrieval-augmented generation** [[Paper]](https://doi.org/10.1145/3746059.3747741)
- (CHI 2026) **Collaborative Document Editing with Multiple Users and AI Agents** [[Paper]](https://arxiv.org/abs/2509.11826)

### Requirement Processing and Task Planning

How do individual preferences and constraints become feasible team plans, confirmed commitments, and revisable assignments?

<!-- Figure slot. Uncomment after adding the approved file.
<p align="center"><img src="figures/task-planning.png" alt="Requirements elicitation, task planning, and plan confirmation" width="100%"></p>
-->

#### Requirements Elicitation and Constraint Modeling

- (arXiv 2026) **Org-Agent: Beyond Personal Assistants Towards Organizational Agents** [[Paper]](https://arxiv.org/abs/2609.34392)
- (arXiv 2026) **GroupTravelBench: Benchmarking LLM Agents on Multi-User, Multi-Turn Travel Planning** [[Paper]](https://arxiv.org/abs/2605.25200)
- (2024) **Decision-Oriented Dialogue for Human-AI Collaboration** [[Paper]](https://doi.org/10.1162/tacl_a_00679)
- (arXiv 2023) **Leveraging Large Language Models for Collective Decision-Making** [[Paper]](https://arxiv.org/abs/2311.04928)

#### Task Decomposition, Validation, and Assignment

- (arXiv 2023) **Plan-and-Solve Prompting: Improving Zero-Shot Chain-of-Thought Reasoning by Large Language Models** [[Paper]](https://arxiv.org/abs/2305.04091)
- (arXiv 2023) **ADaPT: As-Needed Decomposition and Planning with Language Models** [[Paper]](https://arxiv.org/abs/2311.05772)
- (arXiv 2023) **LLM+P: Empowering Large Language Models with Optimal Planning Proficiency** [[Paper]](https://arxiv.org/abs/2304.11477)
- (arXiv 2024) **LLMs Can't Plan, But Can Help Planning in LLM-Modulo Frameworks** [[Paper]](https://arxiv.org/abs/2402.01817)
- (2004) **A Formal Analysis and Taxonomy of Task Allocation in Multi-Robot Systems** [[Paper]](https://doi.org/10.1177/0278364904045564)
- (1980) **The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver** [[Paper]](https://doi.org/10.1109/TC.1980.1675516)

#### Plan Selection, Confirmation, and Revision

- (2024) **Enhancing AI-Assisted Group Decision Making through LLM-Powered Devil's Advocate** [[Paper]](https://doi.org/10.1145/3640543.3645199)
- (2022) **RADAR-X: An Interactive Mixed Initiative Planning Interface Pairing Contrastive Explanations and Revised Plan Suggestions** [[Paper]](https://doi.org/10.1609/icaps.v32i1.19837)
- (2004) **MAPGEN: mixed-initiative planning and scheduling for the Mars Exploration Rover mission** [[Paper]](https://doi.org/10.1109/MIS.2004.1265878)
- (2006) **Plan Stability: Replanning versus Plan Repair** [[Paper]](https://strathprints.strath.ac.uk/2776/)

### Collaborative Execution and Dynamic Coordination

How can a team coordinate handoffs and dependencies, respond to breakdowns, and transfer control when needed?

<!-- Figure slot. Uncomment after adding the approved file.
<p align="center"><img src="figures/collaborative-execution.png" alt="Execution handoffs, dependency recovery, and human oversight" width="100%"></p>
-->

#### Execution Organization and Handoffs

- (arXiv 2026) **DocuTeam: Mixed-Initiative Multi-Agent Discussions around Evolving Documents** [[Paper]](https://arxiv.org/abs/2609.29309)
- (ICLR 2024) **MetaGPT: Meta programming for a multi-agent collaborative framework** [[Paper]](https://arxiv.org/abs/2308.00352) [[Code]](https://github.com/FoundationAgents/MetaGPT)
- (ACL 2024) **ChatDev: Communicative agents for software development** [[Paper]](https://arxiv.org/abs/2307.07924) [[Code]](https://github.com/OpenBMB/ChatDev)
- (arXiv 2023) **AutoGen: Enabling next-gen LLM applications via multi-agent conversation** [[Paper]](https://arxiv.org/abs/2308.08155) [[Code]](https://github.com/microsoft/autogen)
- (ICLR 2024) **AgentVerse: Facilitating multi-agent collaboration and exploring emergent behaviors** [[Paper]](https://arxiv.org/abs/2308.10848) [[Code]](https://github.com/OpenBMB/AgentVerse)
- (arXiv 2026) **Beyond Rule-Based Workflows: An Information-Flow-Orchestrated Multi-Agents Paradigm via Agent-to-Agent Communication from CORAL** [[Paper]](https://arxiv.org/abs/2601.09883)
- (arXiv 2026) **AgentRadio: Passive Awareness for Long-Horizon Multi-Agent Collaboration** [[Paper]](https://arxiv.org/abs/2607.28430)

#### Dependency and Breakdown Coordination

- (arXiv 2026) **ProACT: Towards Breakdown-Aware Proactive Agent in Multi-User Collaboration** [[Paper]](https://arxiv.org/abs/2607.03730)
- (AAMAS 2008) **Continual collaborative planning for mixed-initiative action and interaction** [[Paper]](https://ifaamas.org/Proceedings/aamas08/proceedings/pdf/paper/AAMAS08_0665.pdf)
- (2025) **Adaptive task allocation in multi-human multi-robot teams under team heterogeneity and dynamic information uncertainty** [[Paper]](https://doi.org/10.1109/ICRA55743.2025.11127646)
- (arXiv 2026) **Worse Together: How Performance Breaks Down in Multi-User Multi-Agent Teams** [[Paper]](https://arxiv.org/abs/2610.00583)
- (NeurIPS 2026) **Why do multi-agent LLM systems fail?** [[Paper]](https://arxiv.org/abs/2503.13657)
- (2023) **Adaptation and communication in human-robot teaming to handle discrepancies in agents’ beliefs about plans** [[Paper]](https://doi.org/10.1609/icaps.v33i1.27226)
- (arXiv 2024) **Magentic-One: A generalist multi-agent system for solving complex tasks** [[Paper]](https://arxiv.org/abs/2411.04468)
- (CHI 2026) **Exploring the impact of proactive generative AI agent roles in time-sensitive collaborative problem-solving tasks** [[Paper]](https://doi.org/10.1145/3772318.3791592)

#### Human Oversight and Control Transfer

- (2025) **AgentCoord: Visually exploring coordination strategy for LLM-based multi-agent collaboration** [[Paper]](https://doi.org/10.1016/j.cag.2025.104338)
- (arXiv 2021) **Observable and attention-directing BDI agents for human-autonomy teaming** [[Paper]](https://doi.org/10.4204/EPTCS.348.12)
- (2022) **Teammates instead of tools: The impacts of level of autonomy on mission performance and human–agent teaming dynamics in multi-agent distributed teams** [[Paper]](https://doi.org/10.3389/frobt.2022.782134)
- (2017) **Human-robot mutual adaptation in shared autonomy** [[Paper]](https://arxiv.org/abs/1701.07851)
- (2002) **Towards adjustable autonomy for the real world** [[Paper]](https://doi.org/10.1613/jair.1037)
- (2021) **Mixed-initiative variable autonomy for remotely operated mobile robots** [[Paper]](https://doi.org/10.1145/3472206)

### Privacy Protection and Permission Governance

How can agents decide what may be disclosed, constrain access and actions, and preserve or reassess permissions as information moves?

<!-- Figure slot. Uncomment after adding the approved file.
<p align="center"><img src="figures/privacy-governance.png" alt="Disclosure decisions, system controls, and permission continuity" width="100%"></p>
-->

#### Disclosure Decisions and Contextual Integrity

- (Stanford University Press 2009) **Privacy in Context: Technology, Policy, and the Integrity of Social Life** [[Book]](https://doi.org/10.1515/9780804772891)
- (2025) **Understanding Privacy Norms Around LLM-Based Chatbots: A Contextual Integrity Perspective** [[Paper]](https://doi.org/10.1609/aies.v8i3.36735)
- (2025) **Can LLMs Make (Personalized) Access Control Decisions?** [[Paper]](https://arxiv.org/abs/2511.20284)
- (EMNLP 2026) **Need to Know: Contextual-Integrity-Grounded Query Rewriting for Privacy-Conscious LLM Delegation** [[Paper]](https://aclanthology.org/2026.emnlp-main.300/)
- (Findings of EMNLP 2025) **Privacy in Action: Towards Realistic Privacy Mitigation and Evaluation for LLM-Powered Agents** [[Paper]](https://aclanthology.org/2025.findings-emnlp.925/)

#### System Controls and Permission Continuity

- (arXiv 2026) **GroupGPT: A Token-efficient and Privacy-preserving Agentic Framework for Multi-User Chat Assistant** [[Paper]](https://arxiv.org/abs/2603.01059)
- (arXiv 2026) **AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems** [[Paper]](https://arxiv.org/abs/2609.12320)
- (ACL 2026) **Privacy-R1: Privacy-Aware Multi-LLM Agent Collaboration via Reinforcement Learning** [[Paper]](https://aclanthology.org/2026.acl-long.2130/)
- (2026) **SuperLocalMemory: Privacy-Preserving Multi-Agent Memory with Bayesian Trust Defense Against Memory Poisoning** [[Paper]](https://arxiv.org/abs/2603.02240)
- (NeurIPS 2025) **Permissioned LLMs: Enforcing Access Control in Large Language Models** [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/754612bde73a8b65ad8743f1f6d8ddf6-Abstract-Conference.html)
- (2025) **DOMBA: Double Model Balancing for Access-Controlled Language Models via Minimum-Bounded Aggregation** [[Paper]](https://doi.org/10.1609/aaai.v39i23.34695)
- (Findings of ACL 2026) **Differentially Private Synthetic Text Generation for Retrieval-Augmented Generation (RAG)** [[Paper]](https://aclanthology.org/2026.findings-acl.62/)
- (ICLR 2026) **Pisces: Cryptography-Based Private Retrieval-Augmented Generation with Dual-Path Retrieval** [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6529ad2d7e2cf7bbc76785684b794d57-Abstract-Conference.html)
- (2025) **AgentCrypt: Advancing Privacy and Secure Computation in AI Agent Collaboration** [[Paper]](https://eprint.iacr.org/2025/2216)

#### Evaluation of Privacy and Permissions

- (NeurIPS 2025) **AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents** [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c9826b9ea5e1b49b256329934a578d83-Abstract-Datasets_and_Benchmarks_Track.html)
- (Findings of EACL 2026) **Role-Conditioned Refusals: Evaluating Access Control Reasoning in Large Language Models** [[Paper]](https://aclanthology.org/2026.findings-eacl.316/)
- (ICLR 2026) **CIMemories: A Compositional Benchmark for Contextual Integrity in LLMs** [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9a2bcfaf383638e166162a25b6dff125-Abstract-Conference.html)
- (2026) **AgentLeak: A Benchmark for Internal-Channel Privacy Leakage in Multi-Agent LLM Systems** [[Paper]](https://doi.org/10.1109/ACCESS.2026.3704541)
- (ACL 2025) **PrivaCI-Bench: Evaluating Privacy with Contextual Integrity and Legal Compliance** [[Paper]](https://aclanthology.org/2025.acl-long.518/)
- (arXiv 2026) **PrivacyAlign: Contextual Privacy Alignment for LLM Agents** [[Paper]](https://arxiv.org/abs/2606.21710)
- (arXiv 2026) **PiSAs: Benchmarking Contextual Integrity in Multi-User Agentic Systems** [[Paper]](https://arxiv.org/abs/2607.05318)

### Result Verification and Feedback-Driven Improvement

How can teams verify shared deliverables, confirm acceptance, and reuse feedback in later tasks?

<!-- Figure slot. Uncomment after adding the approved file.
<p align="center"><img src="figures/verification-feedback.png" alt="Verification criteria, collaborative review, and feedback reuse" width="100%"></p>
-->

#### Verification Criteria and Evaluation

- (Science 2024) **AI can help humans find common ground in democratic deliberation** [[Paper]](https://doi.org/10.1126/science.adq2852)
- (Findings of ACL 2025) **LLM agents for coordinating multi-user information gathering** [[Paper]](https://aclanthology.org/2025.findings-acl.916/)
- (CHI 2025) **MAP: Multi-user Personalization with Collaborative LLM-powered Agents** [[Paper]](https://doi.org/10.1145/3706599.3719853)
- (2026) **RovoDev Code Reviewer: A Large-Scale Online Evaluation of LLM-based Code Review Automation at Atlassian** [[Paper]](https://doi.org/10.1145/3786583.3786851)
- (2026) **When ChatGPT joins the team: a mixed-methods study of AI-mediated collaborative lesson design** [[Paper]](https://doi.org/10.3389/feduc.2026.1751618)
- (EMNLP 2023) **FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation** [[Paper]](https://aclanthology.org/2023.emnlp-main.741/) [[Code]](https://github.com/shmsw25/FActScore)
- (EMNLP 2023) **G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment** [[Paper]](https://aclanthology.org/2023.emnlp-main.153/)

#### Collaborative Review, Revision, and Acceptance

- (ICLR 2024) **CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing** [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/file/fef126561bbf9d4467dbb8d27334b8fe-Paper-Conference.pdf)
- (Findings of ACL 2024) **Chain-of-Verification Reduces Hallucination in Large Language Models** [[Paper]](https://aclanthology.org/2024.findings-acl.212/)
- (2026) **Generative AI in simulation debriefings: an exploratory study using the Team-FIRST framework and qualitative feedback from simulation experts and learners** [[Paper]](https://doi.org/10.1186/s41077-026-00407-0)
- (2025) **BitsAI-CR: Automated Code Review via LLM in Practice** [[Paper]](https://doi.org/10.1145/3696630.3728552)
- (2025) **MAMM-Refine: A Recipe for Improving Faithfulness in Generation with Multi-Agent Collaboration** [[Paper]](https://aclanthology.org/2025.naacl-long.498/)
- (ICLR 2024) **ChatEval: Towards Better LLM-based Evaluators through Multi-Agent Debate** [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/file/25cc3adf8c85f7c70989cb8a97a691a7-Paper-Conference.pdf) [[Code]](https://github.com/thunlp/ChatEval)
- (Findings of ACL 2025) **Voting or Consensus? Decision-Making in Multi-Agent Debate** [[Paper]](https://aclanthology.org/2025.findings-acl.606/)
- (CHI 2019) **Guidelines for Human-AI Interaction** [[Paper]](https://doi.org/10.1145/3290605.3300233)
- (2021) **To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making** [[Paper]](https://doi.org/10.1145/3449287)
- (NeurIPS 2023) **Self-Refine: Iterative Refinement with Self-Feedback** [[Paper]](https://doi.org/10.52202/075280-2019) [[Code]](https://github.com/madaan/self-refine)
- (ACL 2023) **RL4F: Generating Natural Language Feedback with Reinforcement Learning for Repairing Model Outputs** [[Paper]](https://aclanthology.org/2023.acl-long.427/)
- (ICLR 2024) **Large Language Models Cannot Self-Correct Reasoning Yet** [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html)

#### Feedback Attribution and Conditional Reuse

- (NeurIPS 2023) **Reflexion: language agents with verbal reinforcement learning** [[Paper]](https://doi.org/10.52202/075280-0377) [[Code]](https://github.com/noahshinn/reflexion)
- (2024) **When combinations of humans and AI are useful: A systematic review and meta-analysis** [[Paper]](https://doi.org/10.1038/s41562-024-02024-1)
- (2024) **ExpeL: LLM Agents Are Experiential Learners** [[Paper]](https://doi.org/10.1609/aaai.v38i17.29936)
- (EMNLP 2022) **Memory-Assisted Prompt Editing to Improve GPT-3 after Deployment** [[Paper]](https://aclanthology.org/2022.emnlp-main.183/)
- (NeurIPS 2024) **AutoGuide: Automated Generation and Selection of Context-Aware Guidelines for Large Language Model Agents** [[Paper]](https://doi.org/10.52202/079017-3811)
- (CHI 2026) **Feedback by Design: Understanding and Overcoming User Feedback Barriers in Conversational Agents** [[Paper]](https://doi.org/10.1145/3772318.3791600)
- (NeurIPS 2017) **Deep Reinforcement Learning from Human Preferences** [[Paper]](https://papers.nips.cc/paper_files/paper/2017/hash/d5e2c0adad503c91f91df240d0cd4e49-Abstract.html)

## Benchmarks

| Benchmark | Area | What it evaluates | Paper | Code / Data |
| --- | --- | --- | --- | --- |
| GroupMemBench | Team memory | Synthetic multi-party conversations with speaker- and asker-specific queries and knowledge updates. | [[Paper]](https://arxiv.org/abs/2605.14498) | [GitHub](https://github.com/UCSB-NLP-Chang/GroupMemBench) · [Data](https://huggingface.co/datasets/kimperyang/GroupMemBench) |
| EverMemBench | Team memory | Collaborative dialogue with multi-hop recall and temporal reasoning. | [[Paper]](https://doi.org/10.1145/3770855.3817589) | [GitHub](https://github.com/EverMind-AI/EverMemBench) |
| LongMemEval | Conversational memory | Long-term recall, temporal reasoning, updates, and abstention across chat sessions. | [[Paper]](https://arxiv.org/abs/2410.10813) | [GitHub](https://github.com/xiaowu0162/LongMemEval) |
| LoCoMo | Conversational memory | Very long multi-session dialogue with question answering, event summarization, and dialogue generation. | [[Paper]](https://arxiv.org/abs/2402.17753) | [Project](https://snap-research.github.io/locomo/) |
| MemoryArena | Agent memory | Interdependent tasks that test whether earlier sessions inform later actions. | [[Paper]](https://arxiv.org/abs/2602.16313) | [Project](https://memoryarena.github.io/) |
| Mem-Gallery | Multimodal memory | Long-term multimodal conversational memory for MLLM agents. | [[Paper]](https://aclanthology.org/2026.acl-long.1892/) | [GitHub](https://github.com/YuanchenBei/Mem-Gallery) |
| MemLens | Multimodal memory | Long-term visual–language memory. | [[Paper]](https://arxiv.org/abs/2605.14906) | [GitHub](https://github.com/xrenaf/MEMLENS) |
| TREC iKAT 2025 | Conversational search | Offline and interactive evaluation with conversational topics and personalization context. | [[Paper]](https://doi.org/10.1145/3805712.3808591) | [Website](https://www.trecikat.com/) |
| GroupTravelBench | Multi-user planning | Preference elicitation and itinerary outcomes in multi-turn group travel planning. | [[Paper]](https://arxiv.org/abs/2605.25200) | [GitHub](https://github.com/small-xiangcheng/GroupTravelbench) |
| MUSES-Bench | Organizational tasks | Simulated multi-user organizational tasks, including meeting coordination. | [[Paper]](https://arxiv.org/abs/2609.34392) |  |
| PlanBench | Planning | Formal planning and reasoning about state changes. | [[Paper]](https://arxiv.org/abs/2206.10498) | [GitHub](https://github.com/karthikv792/LLMs-Planning) |
| TravelPlanner | Planning | Travel itineraries under real-world constraints. | [[Paper]](https://arxiv.org/abs/2402.01622) | [GitHub](https://github.com/OSU-NLP-Group/TravelPlanner) |
| AgentDAM | Privacy evaluation | Disclosure behavior of web agents under contextual privacy requirements. | [[Paper]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c9826b9ea5e1b49b256329934a578d83-Abstract-Datasets_and_Benchmarks_Track.html) | [GitHub](https://github.com/facebookresearch/ai-agent-privacy) |
| CIMemories | Privacy evaluation | Compositional contextual integrity across information flows. | [[Paper]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9a2bcfaf383638e166162a25b6dff125-Abstract-Conference.html) | [GitHub](https://github.com/facebookresearch/CIMemories) |
| PrivaCI-Bench | Privacy evaluation | Contextual integrity and legal compliance in privacy assessment. | [[Paper]](https://aclanthology.org/2025.acl-long.518/) |  |
| HUSH-Bench | Privacy and memory | Boundaries on using sensitive conversational history. | [[Paper]](https://arxiv.org/abs/2606.06055) |  |
| PiSAs | Multi-user privacy | Task-contextual appropriateness and per-user visibility scopes. | [[Paper]](https://arxiv.org/abs/2607.05318) |  |

## Selected Code and Data Resources

Appendix A (Table II) of the survey lists selected code implementations, datasets, and benchmarks for the mechanisms reviewed in Sections III–VIII. Method–benchmark pairings follow the evaluations reported in the cited studies. Bracketed numbers refer to the paper's references.

| Method | Method description | Dataset / benchmark | Dataset / benchmark description |
| --- | --- | --- | --- |
| [PeopleJoin (Reactive)](https://github.com/microsoft/peoplejoin) | Decides whom to contact and what to ask as teammates provide new information [33]. | [PeopleJoin-QA](https://github.com/microsoft/peoplejoin/tree/main/data) | Tests tabular question answering when evidence is distributed across simulated teammates. |
| [iAgents](https://github.com/thunlp/iAgents) | Lets each person’s agent retrieve local evidence and exchange relevant clues with other agents [56]. | [InformativeBench](https://github.com/thunlp/iAgents/tree/main/data) | Tests information retrieval, reasoning, and scheduling when collaborators hold different information. |
| [SpeakerMem-R1](https://github.com/2022hpsk/SpeakerMemR1) | Retrieves evidence from speaker-attributed messages and derived person- and group-level memories [48]. | [GroupMemBench](https://github.com/UCSB-NLP-Chang/GroupMemBench), [EverMemBench](https://github.com/EverMind-AI/EverMemBench) | GroupMemBench tests group-history QA. EverMemBench tests recall and reasoning over evolving multi-party conversations [131], [142]. |
| [Need to Know](https://github.com/QianFan625/Need2know) | Rewrites queries before delegation to preserve task-essential details and remove unnecessary sensitive content [212]. | [DelegateCI-Bench](https://huggingface.co/datasets/Qianfan625/DelegateCI) | Labels sensitive spans by task necessity to evaluate disclosure and preservation of essential information. |
| [Habermas Machine](https://github.com/google-deepmind/habermas_machine) | Ranks candidate group statements by predicted member preferences and revises them using member critiques [13]. | [Habermas Machine data](https://zenodo.org/records/13821140) | Deliberation prompts, individual opinions, candidate group statements, and human feedback for training and evaluation. |
| [SimpleMem](https://github.com/aiming-lab/SimpleMem) | Compresses dialogue into indexed memory units and consolidates related entries [62]. | [GroupMemBench](https://github.com/UCSB-NLP-Chang/GroupMemBench) | The Org-Agent study uses this group-history QA benchmark to evaluate SimpleMem on cross-user memory and knowledge use [15]. |
| [ChatDev](https://github.com/OpenBMB/ChatDev/tree/chatdev1.0) | Coordinates design, coding, and testing through role-specific dialogues and artifact handoffs [40]. | [SRDD](https://github.com/OpenBMB/ChatDev/tree/chatdev1.0/SRDD) | Software requirement prompts spanning education, work, daily life, games, and creative tools. |
| [ADaPT](https://github.com/archiki/ADaPT) | Recursively decomposes tasks when a single executor cannot complete them [157]. | [WebShop](https://github.com/princeton-nlp/WebShop) | Interactive shopping tasks that require searching and selecting products under user-specified constraints. |
| [AgentRadio](https://github.com/Coral-Protocol/AgentRadio) | Delivers teammates’ messages in the background so agents can incorporate new findings during execution [179]. | [SWE-Atlas QnA](https://huggingface.co/datasets/ScaleAI/SWE-Atlas-QnA) | Read-only codebase questions over production repositories, scored against task-specific answer rubrics. |
| [Magentic-One](https://github.com/microsoft/autogen/tree/v0.4.4/python/packages/autogen-magentic-one) | Uses a progress ledger to detect stalls, revise plans, and select the next specialist agent [191]. | [AssistantBench](https://huggingface.co/datasets/AssistantBench/AssistantBench) | Realistic web tasks that require finding information across pages and synthesizing answers. |

## Contributing

Open an issue or pull request to suggest a paper, benchmark, correction, or project. Include the title, a link to the primary source, and the survey theme it fits.

<!-- Citation. Add the official BibTeX once the public version is available. -->
