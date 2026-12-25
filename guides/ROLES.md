# PACE roles and decision rights

## Purpose

Use this guide to assign decision rights and accountability before delegating engineering work to an agent. It defines who owns the outcome, who sets delegation boundaries, and who reviews evidence or approves consequential actions. Agent Scope in the [Intent template](../templates/INTENT.md) is the human-approved record of what an agent may do independently, what evidence it must produce, and when it needs approval. The [PACE lifecycle](LIFECYCLE.md) shows when those decisions occur. The [methodology guide](METHODOLOGY.md) describes the artifacts that record them.

## The new team structure

Human leadership sets strategy, prioritises outcomes, and remains accountable for results. Human engineering and architecture own system design, governance, and critical technical decisions. Their work includes implementation where appropriate, along with resolving ambiguity, supervising delegation, and assuring quality.

An **orchestrator** can be a human, a workflow, or an agent operating under delegated authority. It maps dependencies between Intents, makes authorised context available, assigns ready work, and surfaces blockers. It can adjust sequencing within the approved scope. Changes to permissions, acceptance criteria, or reserved decisions go to the relevant human owner.

| Specialised agent responsibility | Typical contribution |
| --- | --- |
| Architecture | Propose designs and trade-offs for human engineering review. |
| Build | Implement a scoped change and provide the artifact and its test evidence. |
| Test | Exercise agreed scenarios and report results independently of the producing agent where required. |
| Security | Run authorised defensive checks and report findings to the responsible human. |
| Review | Inspect the change against the Intent, constraints and applicable standards. |
| Documentation | Update user guidance, runbooks, and shared context with verified changes. |
| Operations | Observe production signals and carry out only the recovery actions explicitly delegated. |

A small team may combine responsibilities as long as it preserves required verification independence. For example, an orchestrator can assign a build agent to change a workflow and a separate test agent to check its acceptance criteria. The build agent supplies the candidate version and assumptions. Test and review agents can check that version independently in parallel. If a faulty candidate returns to Build, the orchestrator arranges fresh checks for the corrected version. A named human makes any required release decision. Each handoff records who owns the next action.

## Responsibilities and accountability

Assign named people to human responsibilities before work begins. One person can cover multiple roles where policy allows, while preserving the independence required for verification and any separation of duties required by the work.

| Role | Decision rights | Responsibilities and accountability |
| --- | --- | --- |
| **Outcome Owner · human** | Connects the typed Intent to the project Purpose and Goal. Sets priority and acceptance criteria, approves the Intent before execution and decides whether to accept the observed outcome. Coordinates approvals from other accountable owners. | Accountable for the business or user outcome and its consequences. Reviews outcome evidence after release or completion. Records the decision to accept, continue observing or request corrective work. Requests operational action through the named owner. |
| **Engineering Owner · human** | Defines technical constraints, authorises or confirms Agent Scope within their authority, and approves changes to delegated technical permissions. Escalates decisions reserved for domain or release approvers. | Accountable for engineering integrity, risk assessment and enforceable limits. Ensures the tools and environments match Agent Scope and that deliverables, assumptions and handoffs are agreed. When standing authorisation applies, ensures the pipeline verifies readiness and recovery conditions. |
| **Reviewer · qualified human, when required** | Records whether the evidence supports a decision and can request further checks. | Accountable for the review and its conclusions. Reviews against agreed criteria and flags evidence gaps. |
| **Release or domain approver · human, when required** | Authorises the specific action within their area of authority. Domain owners approve decisions such as billing or data handling. The named release approver authorises deployment and exposure when required. Record distinct decisions for reserved rollout changes. | Accountable for their approval and any conditions. Confirms operational readiness, recovery or correction arrangements, and ownership after release. |
| **Operational owner · human, when applicable** | Owns the operational response, can suspend delegation, and authorises recovery actions within operational policy. | Accountable for monitoring, containment, and recovery after release. Reports operational evidence to the Outcome Owner. |
| **Orchestrator · human, workflow, or agent** | Coordinates ready work and assigns it within approved permissions and dependencies. Escalates proposed changes to the Intent, risk or authority. | Keeps work status and handoffs traceable. The Engineering Owner remains accountable for how delegated coordination is configured and supervised. |
| **Execution agent** | Chooses and performs permitted implementation steps within its approved scope. Can pause work and request a decision. | Produces traceable artifacts, reports assumptions and failures, and escalates at the boundary. Humans remain accountable for delegation, acceptance and consequences. |
| **Independent verification · human, agent or automated check** | Reports pass, fail or insufficient evidence against the agreed criteria. An automated gate checks the evidence, readiness and approvals for the exact action. For standing authorisation, it also checks that the policy conditions hold. Explicit approvals still come from the named human. | Collects evidence with enough independence from the producing agent for the risk involved. A named human owns the adequacy of the verification method and resolves disputed findings. |

The pipeline deploys passing builds from default-branch merges to testing/UAT and automatically promotes the tested artifact to production once all checks, readiness and approvals are confirmed. Humans perform critical actions and control reserved exposure decisions. Review progress and blockers weekly by default.

Enforce delegated permissions in tool access and release controls. The agent’s output can inform the decision. Evidence such as independent checks, observations or qualified human review supports acceptance.
