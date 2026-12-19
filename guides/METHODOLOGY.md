# PACE methodology scope and operating practices

## Purpose

Purposeful Agentic Continuous Engineering (PACE) gives software teams a way to delegate work to agents while keeping humans accountable for outcomes. Use this guide to decide where PACE applies, what evidence and records teams need, and how to tell whether the work delivered value. The [lifecycle](LIFECYCLE.md) explains when these practices apply, and the [roles guide](ROLES.md) defines who makes each decision.

## Scope

PACE applies when an agent is delegated an engineering action whose output may inform a team decision, change a shared artifact, or affect a running system. It covers discovery and planning, implementation, verification, release, and operation. A scoped documentation fix may need only a short work item and automated checks. A change with material consequences may require documented impact analysis, independent human review, and explicit release approval.

A team can adopt PACE within its existing delivery workflow. Use the team's issue tracker, repository, delivery pipeline, and operational records for PACE artifacts. Keep the controls required by organisational policy, including security, privacy, separation of duties, and release authorisation. Teams may continue to use their planning cadence and choose when to release to production.

PACE's distinctive practice is **risk-based delegation tied to an outcome**. The Outcome Owner confirms the intended outcome and how to measure it. The Engineering Owner, or another authorised human, approves the scope of agent autonomy. An agent can proceed within that scope when the required checks and approvals are satisfied. The Outcome Owner decides whether the outcome was achieved, and the results inform future delegation.

## The paradigm shift

When agents increase execution capacity, unclear intent, weak context, architectural limits, verification capacity, and human judgement can become the constraints on delivery. PACE starts with an outcome and authorises work in proportion to risk, reversibility, and demonstrated capability. Agent capacity can expand within the team's compute, review, and operational limits.

| Planning or feedback practice | PACE emphasis |
| --- | --- |
| Sprint goals and backlog prioritisation | Manage a changing portfolio of outcomes in the Intent Registry. Start eligible work as priorities, readiness, and dependencies allow. |
| User stories and detailed implementation tasks | Describe the outcome, constraints, and evidence in an Intent Contract. Delegate implementation choices within the Agent Delegation Plan. |
| Story points and capacity planning | Assess complexity, risk, and confidence separately. Use observed flow for forecasts and account for both agent capacity and available human review. |
| Sprint planning and standups | Coordinate ready work continuously. Use shared status, telemetry, and escalation to surface dependencies and blockers. |
| Reviews, retrospectives, and the definition of done | Verify against agreed evidence, compare actual outcomes with intent, and capture findings as they arise. |

Teams can retain Agile practices that help them collaborate and learn. The [comparison with Agile, DevOps and AI-DLC](LIFECYCLE.md#how-pace-relates-to-agile-devops-and-ai-dlc) explains how the approaches fit together.

## The PACE development lifecycle

![PACE lifecycle: Define, Execute, Verify, and Adapt, with human accountability at the centre](images/PACE_Lifecycle_Diagram.png)

- **Define intent.** Humans set outcomes, constraints, acceptance criteria, and delegated authority.
- **Plan and execute.** Arrange work around dependencies and delegate ready work within explicit limits.
- **Verify and release.** Gather independent evidence and obtain the applicable approvals before release.
- **Observe and adapt.** Measure the result, contain adverse effects, and feed verified learning into the next decision.

The activities can overlap where dependencies and risk allow. The [lifecycle guide](LIFECYCLE.md#the-pace-development-lifecycle) shows the work, evidence, and human decisions at each activity.

## The new team structure

Human leadership owns strategy, product intent, and accountability. Human engineering and architecture own system design, technical constraints, and consequential engineering decisions. An orchestrator can coordinate dependencies and route authorised work to agents with specialised capabilities. The [roles guide](ROLES.md#the-new-team-structure) describes the decision rights and how a multi-agent handoff works.

## Concepts and artifacts

An **Agent Delegation Plan** is the human-approved record of what an agent may do independently, what evidence it must produce, and when it needs approval. At minimum, record the intent and Outcome Owner, the applicable plan and its authoriser, evidence and any required approvals for the action, and the outcome decision. One work item can hold or link to these records. Use an existing backlog as the Intent Registry and add separate artifacts when they make complex decisions easier to inspect.

| Concept or artifact | What to record | Accountable role |
| --- | --- | --- |
| **Intent Contract** | Desired outcome, people affected, scope, constraints, acceptance criteria, and how the team will measure success. Define the baseline where practical. | Outcome Owner |
| **Intent Registry** | Prioritised work items with owners, status, and dependencies. An existing backlog can serve this purpose. | Outcome Owner for their items |
| **Agent Delegation Plan** | Permitted actions and environments, resource limits, assumptions about impact and reversibility, required evidence, and escalation and approval triggers. Use the [template and worked examples](../templates/AGENT_DELEGATION_PLAN.md). | Engineering Owner or other authorised human |
| **Collaboration contract** | Deliverables, assumptions, and handoffs between participants. Record who sends each deliverable, who receives it, and what evidence or open questions must accompany it. The agent works within the permissions in the Agent Delegation Plan. | Engineering Owner, with the participants responsible for each handoff |
| **Dynamic Execution Graph** | Work dependencies and readiness conditions. Use links between work items when they make the dependencies clear. Re-plan when a dependency or assumption changes. | Engineering Owner |
| **Context Fabric** | Shared, maintained engineering context such as architecture, decisions, requirements, policies, and prior evidence. Record the authoritative source and protect sensitive material. | Engineering Owner with relevant context owners |
| **Verification contract** | The acceptance criteria, applicable checks, evidence format, and who verifies it. Keep it in the work item or link to the applicable policy and test plan. | Engineering Owner for the verification approach, with acceptance criteria owned by the Outcome Owner |
| **Assurance Gate** | Criteria for proceeding, the checks and decision required, and the exact artifact, action, and environment covered. Preserve the result and any approval in the work item or pipeline. A passing check satisfies an evidence requirement. It cannot override a required human approval. | Engineering Owner for the gate. Named approver for each reserved decision. |
| **Proof of Outcome** | The observed result against the intended outcome, with baseline, measurement window, and limitations where applicable. Record the decision to close, continue observing, or iterate. | Outcome Owner |
| **Evolution Loop** | Findings, unexpected effects, and changes to intent, workflow, controls, or future delegation that follow from the evidence. Record who owns each follow-up. | Outcome Owner and Engineering Owner within their respective mandates |

**Intent Debt** is an observed gap between stated intent and actual behaviour. Record the affected outcome, evidence, impact, and owner as a work item. Reconcile it by changing the system or explicitly revising the intent.

## Replace Agile artifacts and terminology

Start with the team's existing tools. The right column describes what to capture when a team chooses to change how it plans, coordinates, or verifies work.

| Familiar artifact or term | PACE equivalent or use |
| --- | --- |
| Product backlog | **Intent Registry** with current outcomes, owners, priorities, and readiness. |
| User story | **Intent Contract** for the intended outcome, constraints, and acceptance evidence. Keep useful stories as supporting context. |
| Sprint backlog | **Dynamic Execution Graph** for ready work, dependencies, and safe parallel execution. |
| Story points | **Complexity, risk, and confidence assessment** for delegation decisions. Complexity describes how difficult or uncertain the work is. Risk describes consequences and reversibility. Confidence reflects the quality of context and evidence of capability. Keep the reasoning visible instead of collapsing all three into a single score. |
| Scrum board | **Agent orchestration dashboard** or tracker view showing ready, active, blocked, awaiting approval, and verified work, with its owners and dependencies. |
| Definition of done | **Verification contract** for the criteria, checks, evidence and reviewers required for acceptance. An Assurance Gate applies those criteria to the proposed action. |
| Retrospective notes | **Organisational memory** that captures verified findings in reusable specifications, architecture decision records, evaluation suites, and playbooks. |
| Burndown chart | **Outcome and assurance dashboard** showing intended versus observed results, evidence status, approvals, and guardrail breaches. |

## Verification requirements

1. **Agree on evidence before execution.** Specify what establishes readiness to release and what later shows the outcome was achieved. Identify where the checks run, who or what verifies them, and who measures the outcome. Cover expected behaviour and relevant failure cases. Select functional validation, regression tests, independent review, security and compliance checks, architectural fitness checks, and accessibility or operational checks as applicable. Record which checks are required in the verification contract.
2. **Scale independence to risk.** For scoped, reversible work covered by standing authorisation, independent automated checks can satisfy the evidence requirements in the delegation plan. For material or hard-to-reverse work, have a qualified human review independently gathered evidence. Obtain explicit approval at the decision points defined by the delegation plan and applicable policy.
3. **Bind evidence to the decision.** Record the exact change or artifact version, environment, checks run, results, known limitations, and any approval. Repeat affected checks and reassess approval when the artifact, scope, or risk changes. Pause the affected action when required evidence is missing, stale, or contradictory.
4. **Separate release readiness from outcome acceptance.** Proceed after the Assurance Gate records that the required evidence, approvals, and any standing authorisation conditions are satisfied. After release, use observations over the agreed measurement window to assess actual value and unintended effects. Keep the outcome open while evidence is still pending.

## Risk-based autonomy instead of blanket approvals

Assess risk for the action and environment. Consider affected users and systems, reversibility, data sensitivity, impact on rights or obligations, and applicable controls. Use demonstrated capability and confidence in the available evidence to decide how much autonomy the action can support. Record the tier and rationale in the [Agent Delegation Plan](../templates/AGENT_DELEGATION_PLAN.md).

![Four risk tiers: Low, agent acts within limits. Medium, verify before acting. High, human approves the action. Critical, human leads and acts.](images/PACE_Risk_Based_Autonomy.png)

| Tier | Conditions | Default authority and evidence |
| --- | --- | --- |
| **Low** | Limited effect, easily reversible, and suitable for a standing policy. | The agent may act independently within the approved scope after the required automated checks pass and the standing conditions hold. |
| **Medium** | Bounded but meaningful impact, manageable recovery, or work needing stronger checks. | The agent may act within explicit permissions after independent verification and policy checks. Obtain human approval where the delegation plan or applicable policy reserves the action. |
| **High** | Significant user, operational, financial, or governance impact. | The agent may prepare work and supply evidence within the plan. An independent verifier checks the candidate, and a named human reviews the evidence and explicitly approves the consequential action before it proceeds. |
| **Critical** | Severe, widespread, or hard-to-reverse consequences requiring direct human control. | A human leads and executes the consequential action after required approvals. Agents may assist with preparation, simulation, or evidence within approved limits. |

These are default decision profiles. Applicable policies may impose stricter controls. If the impact, reversibility, evidence, or assigned authority changes, pause the affected action and have the authorised human reassess it. See the [lifecycle approval rules](LIFECYCLE.md#when-human-review-and-approval-are-required) for how review, approval, and escalation work in practice.

## Governance practices

- **Name the decision-makers.** Assign an Outcome Owner and Engineering Owner, plus any domain, release, or operational approvers required by the work. Identify who can suspend delegated authority and who handles escalation.
- **Enforce the delegation plan in the tools.** Limit write access, credentials, environments, tools, and execution resources to the approved scope. Put required checks and approvals in the path to production or other consequential actions.
- **Use standing authorisation for defined routine work.** Record the human authoriser, qualifying conditions, required independent checks, and review date or expiry where applicable. Reference the standing policy from each work item. Escalate work outside those conditions to an authorised human. Record exceptions with a reason, scope, approver, and expiry or review date.
- **Keep decisions traceable.** Link the intent, delegation plan, evidence, approvals, release, and outcome in the work record. Follow the team's retention and access rules for sensitive information.
- **Respond and learn.** Contain failures through the agreed procedure. An agent may execute a recovery action covered by its delegation plan. Escalate recovery outside that authority and suspend or reduce delegation when the evidence warrants it. Review what happened before widening authority. Reassess standing delegation plans when incidents, changes in capability, or new policy affect their assumptions.

## Weekly coordination and release cadence

Start with a weekly coordination cycle for priorities, blockers, release readiness, and learning. Work starts when its dependencies and delegated authority are clear. Release and outcome review follow their own evidence and timing. Use ceremonies as needed to resolve ambiguity, coordinate a consequential decision, or act on lessons. Record decisions and approvals in the work record.

Keep the default branch releasable. Every passing merge to it deploys automatically to testing/UAT after required pipeline checks. At a weekly production window, tag the approved commit and promote its tested artifact when evidence, approvals, and recovery arrangements are in place. Where useful, feature flags let teams manage exposure and recover quickly within the agreed authority. The [PACE Guide](PACE_GUIDE.md#weekly-cycles-releases-and-ceremonies) gives the recommended steps and examples of when to meet.

## New engineering metrics

Choose an outcome measure and relevant guardrails when defining intent. Record the baseline, target, population, evidence source, review date or observation window, and accountable owner. Compare results for similar work and report sample sizes or evidence gaps where they affect interpretation.

| Measure | How to use it |
| --- | --- |
| **Primary user or business outcome** | Measure the change the item was meant to achieve. For a confirmation step, track journeys with a duplicate per 1,000 eligible journeys before and after release. Count each affected journey once. |
| **Quality and safety guardrails** | Track adverse effects that would change the acceptance decision. For the same feature, track successful completion rate and support contacts over the same observation window. |
| **Intent-to-production time** | Elapsed time from accepted intent to the first verified production availability for the intended cohort. Aggregate comparable changes using a median and report the observation period. |
| **Outcome realisation** | Compare the observed outcome with its baseline and target in the agreed window. Across items with a due review, report how many met their target, missed it, or still lack sufficient evidence. |
| **First-pass verification rate** | Divide work items whose first candidate passes all required verification checks without rework by the work items that submitted a first candidate in the cohort. Report pending initial checks separately. Report separately by work type or risk tier. |
| **Human intervention rate** | Divide started agent-led work items that need at least one unplanned human correction or takeover by all started agent-led items in the cohort. Report planned reviews and approvals separately. |
| **Cost per verified outcome** | Divide attributable agent, compute, and human costs for a comparable cohort by the number of outcomes accepted against evidence. Count shared or bundled charges once. Include costs of unsuccessful attempts in the numerator and state how shared costs are allocated. If none were accepted, report the cost and zero accepted outcomes separately. |
| **Autonomous completion rate** | Divide work items completed by agents with the required evidence, without human implementation or takeover, by work items declared eligible for agent execution before they started. Record planned human reviews and approvals separately. Include incomplete and escalated items in the denominator and report their status. |
| **Escaped defect rate** | Count defects attributed to released changes and discovered after production exposure, per 100 released changes. Compare cohorts using the same post-release window and report severity. |
| **Context reuse rate** | Divide agent-led items with recorded use of an existing, validated context artifact by agent-led items eligible to reuse such an artifact. Count use that informed a decision, implementation, or check. |
| **Time to verified outcome** | Measure elapsed time from accepted intent until the owner has sufficient evidence to assess the outcome. Track release lead time separately when post-release observation takes longer. |
| **Human effort and rework** | Track human time spent on review, intervention, and correction for comparable work. Use it to see whether delegation reduces effort or moves it elsewhere. |
| **Autonomy and control signals** | Track escalations, delegation plan exceptions, and rollbacks by risk category, with the number of applicable work items or releases as the denominator. Review useful escalations as evidence that controls are working. |
| **Cost and resource use** | Track agent cost and material infrastructure or operational effort for comparable work. Read them alongside outcome and quality data. |

Code volume, task counts, and agent activity can help diagnose the workflow. Judge success by the observed outcome and the quality, safety, effort, and cost of achieving it. An inconclusive result calls for more evidence, a revised measurement plan, or a recorded decision to stop. The Outcome Owner records why the team stopped and whether the outcome remains unverified.
