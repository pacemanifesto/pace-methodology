# PACE methodology scope and operating practices

## Purpose

Purposeful Agentic Continuous Engineering (PACE) gives software teams a way to delegate work to agents while keeping humans accountable for outcomes. Use this guide to decide where PACE applies, what evidence and records teams need, and how to tell whether the work delivered value. The [lifecycle](LIFECYCLE.md) explains when these practices apply, and the [roles guide](ROLES.md) defines who makes each decision.

## Scope

PACE applies when an agent is delegated an engineering action whose output may inform a team decision, change a shared artifact, or affect a running system. It covers discovery and planning, implementation, verification, release, and operation. A scoped documentation fix may need only a short Intent, automated checks and an owner’s confirmation that the published links work. A change with material consequences may require documented impact analysis, independent human review, and explicit release approval.

A team can adopt PACE within its existing delivery workflow. Use the team's issue tracker, repository, delivery pipeline, and operational records for PACE artifacts. Keep the controls required by organisational policy, including security, privacy, separation of duties, and release authorisation.

PACE's distinctive practice is **risk-based delegation tied to an outcome**. The Outcome Owner confirms the intended outcome and how to measure it. The Engineering Owner, or another authorised human, approves the scope of agent autonomy. An agent can proceed within that scope when the required checks and approvals are satisfied. The Outcome Owner decides whether the outcome was achieved, and the results inform future delegation.

## Purpose, Goal and Intent

Each project has a **Purpose**. Use **Goals** to describe measurable progress towards it. An **Intent** is the unit of work the team prioritises, assigns and verifies.

| Level | Question | Checkout example |
| --- | --- | --- |
| Purpose | Who benefits and why? | Help customers pay reliably and with confidence. |
| Goal | What measurable change do we want? | Reduce checkout abandonment after payment failures from 20% to 10%. |
| Intent | What result can an owner verify? | After a timeout, a customer can retry payment and receive one confirmation for one charge. |

A Goal can span several releases. Link each Intent to its Goal and record its priority, status and dependencies in the Intent Registry. Keep implementation steps in an optional checklist. Create a separate Intent when a step needs its own verifiable result, owner or approval. At review, compare the observed outcome with the Intent.

## Intent types

Record one **Intent Type** on each Intent in the Intent Registry. Use a single-select field in the tracker or a line in the record. Choose the type by the result the owner will accept.

| Intent Type | When to use it | Example |
| --- | --- | --- |
| Feature | Introduce a capability, service or control. | Let customers retry a failed payment. |
| Change | Revise agreed behaviour, requirements or policy. | Limit retries to three per order. |
| Defect | Restore agreed behaviour after a bug or regression. | Prevent a retry from creating a second charge. |
| Research | Resolve uncertainty through discovery, analysis or experiments. | By Friday, identify which orders were charged twice. |
| Design | Produce a decision, specification, prototype or plan. | Agree on the payment recovery flow and its failure states. |
| Improvement | Improve existing software or processes within agreed requirements. | Simplify retry logic while preserving payment checks. |
| Verification | Establish evidence through testing, review, audit or assessment. | Demonstrate that retries remain safe under peak load. |
| Setup | Provision an environment, integration, tool or access. | Configure a payment sandbox for the team. |
| Maintenance | Sustain an existing system through routine servicing or upgrades. | Update the payment library to a supported version. |
| Migration | Move or convert data, workloads or users. | Transfer payment records and reconcile totals. |
| Release | Make a verified change available to its intended audience. | Enable retries for the remaining customers. |
| Operations | Run, monitor or support a live service. | Reconcile unsettled payments at the end of the day. |
| Recovery | Contain an incident or restore service or data. | Restore payment processing after an outage. |
| Retirement | Remove a capability or decommission a system. | Shut down the old payment gateway after migration. |
| Documentation | Publish or update reference material or guidance. | Publish a tested recovery procedure for support staff. |
| Training | Develop and demonstrate a skill. | Have support staff complete a simulated recovery. |

Choose the type by the acceptance criteria. A security audit is Verification. A missing control that violates an agreed requirement is a Defect. Introducing a new control is a Feature. Record security, compliance, accessibility, urgency and risk separately when relevant. Apply the same types to infrastructure, data, integrations and internal tools.

Use a separate Intent for a release, test or document when it has an independently verifiable result. Otherwise include it in the parent Intent’s checks or checklist. For unfamiliar work, choose the closest result and describe the context in the record.

## Handling scope changes, defects and incidents

If agreed requirements change, link a new Change Intent to the original. Record the revised acceptance checks and reassess risk, Agent Scope and approvals before proceeding. Mark any superseded work explicitly.

If a check fails before outcome acceptance, keep the original Intent open. Hold deployment and return a faulty candidate to Build for correction within Agent Scope. Recheck the revised version and renew affected approvals. For a defect found after acceptance, link a Defect Intent to the original. In both cases, record the impact, discovery date and affected release where applicable. Add or update a regression check.

Count a defect attributable to a released change as an escaped defect if the team discovers it after production exposure, even while the original Intent is open.

During an incident, prioritise containment within the authorised recovery scope. If containment exceeds delegated authority, escalate immediately to the operational owner. Link the Recovery Intent to the incident and any follow-up Research or Defect Intents.

## The PACE development lifecycle

![PACE lifecycle. Humans define the Intent, agents execute within scope, the pipeline verifies and deploys when conditions pass, and humans review the outcome. Pause on conflicting evidence or changed risk.](images/PACE_Lifecycle_Diagram.png)

- **Define intent.** Humans set outcomes, constraints, acceptance criteria, and delegated authority.
- **Plan and execute.** Arrange work around dependencies and delegate ready work within explicit limits.
- **Verify and release.** Gather independent evidence, confirm readiness and obtain applicable approvals. For deployable changes, the pipeline then deploys the tested artifact automatically.
- **Observe and adapt.** The Outcome Owner reviews the result against the Intent. Contain adverse effects and apply what the team learns.

The activities can overlap where dependencies and risk allow. The [lifecycle guide](LIFECYCLE.md#the-pace-development-lifecycle) shows the work, evidence, and human decisions at each activity.

## The new team structure

Human leadership owns strategy, product intent, and accountability. Human engineering and architecture own system design, technical constraints, and consequential engineering decisions. An orchestrator can coordinate dependencies and route authorised work to agents with specialised capabilities. The [roles guide](ROLES.md#the-new-team-structure) describes the decision rights and how a multi-agent handoff works.

## Concepts and artifacts

Keep one record per Intent in the **Intent Registry**. Record the Purpose, Goal, Intent Type, expected result, owner, constraints, dependencies and acceptance checks. Link the evidence, approvals and outcome decision. For agent-led work, the authorised human uses the Intent to define **Agent Scope** in the same record. Include the authoriser and any standing policy reference.

For the checkout retry, the Engineering Owner can allow the agent to edit the payment handler and run tests. Require evidence that a retry creates one charge and one confirmation. Reserve live payment settings for a named human approver.

| Concept or artifact | What to record | Accountable role |
| --- | --- | --- |
| **Intent** | Purpose, Goal, Intent Type, expected result, people affected, scope, constraints, acceptance criteria and how the team will measure success. Define the baseline where practical. | Outcome Owner |
| **Intent Registry** | Prioritised Intents with owners, status and dependencies. An existing backlog can serve this purpose. | Outcome Owner for their items |
| **Agent Scope** | Permitted actions and environments, resource limits, assumptions about impact and reversibility, required evidence, and escalation and approval triggers. Use the [template and worked examples](../templates/INTENT.md). | Engineering Owner or other authorised human |
| **Collaboration contract** | Deliverables, assumptions, and handoffs between participants. Record who sends each deliverable, who receives it, and what evidence or open questions must accompany it. The agent works within Agent Scope. | Engineering Owner, with the participants responsible for each handoff |
| **Dynamic Execution Graph** | Work dependencies and readiness conditions. Use links between Intents when they make the dependencies clear. Re-plan when a dependency or assumption changes. | Engineering Owner |
| **Context Fabric** | Shared, maintained engineering context such as architecture, decisions, requirements, policies, and prior evidence. Record the authoritative source and protect sensitive material. | Engineering Owner with relevant context owners |
| **Verification contract** | The acceptance criteria, applicable checks, evidence format, and who verifies it. Keep it in the Intent or link to the applicable policy and test plan. | Engineering Owner for the verification approach, with acceptance criteria owned by the Outcome Owner |
| **Assurance Gate** | Criteria for proceeding, the checks and decision required, and the exact artifact, action, and environment covered. Preserve the result and any approval in the Intent or pipeline. Require all applicable approvals as well as passing checks. | Engineering Owner for the gate. Named approver for each reserved decision. |
| **Proof of Outcome** | The observed result against the Intent, with baseline, measurement window, and limitations where applicable. Record the decision to close, continue observing, or iterate. | Outcome Owner |
| **Evolution Loop** | Findings, unexpected effects, and changes to intent, workflow, controls, or future delegation that follow from the evidence. Record who owns each follow-up. | Outcome Owner and Engineering Owner within their respective mandates |

**Intent Debt** is an observed gap between agreed intent and actual behaviour. Record the evidence, impact and owner against the affected Intent. Follow the defect rules above to restore agreed behaviour. If the requirement itself changes, record the decision in a linked Change Intent.

## Mapping Agile practices to PACE

Start with the team's existing tools. The right column describes what to capture when a team chooses to change how it plans, coordinates, or verifies work.

| Familiar artifact or term | PACE equivalent or use |
| --- | --- |
| Project objective or product vision | **Purpose** for the project. |
| Epic | **Goal** with a measurable target. |
| Task or subtask | Checklist step or independently verifiable **Intent**. |
| Spike or research | Research **Intent** with a question, evidence and time limit. |
| Technical debt or refactoring | **Improvement** Intent with a measurable benefit and regression checks. |
| Testing, documentation or release work | Acceptance checks or a separate **Intent** for an independently valuable result. |
| Sprint planning and review | Continuous prioritisation and a weekly team review. |
| Product backlog | **Intent Registry** with typed Intents, owners, priorities and readiness. |
| Bug | A **Defect** Intent after acceptance. Before acceptance, correct the original Intent and repeat the affected checks. |
| User story | **Intent** for the intended outcome, constraints, and acceptance evidence. Keep useful stories as supporting context. |
| Sprint backlog | The **Intent Registry** shows ready work. Use dependency links to identify safe parallel execution. |
| Story points | Assess **complexity, risk and confidence** separately for delegation decisions. Complexity describes how difficult or uncertain the work is. Risk describes consequences and reversibility. Confidence reflects the quality of context and evidence of capability. Record the rationale for each assessment. Story points can still estimate effort. |
| Scrum board | A tracker view showing owners, dependencies and status, including awaiting approval, observing outcomes and accepted. |
| Definition of done | Shared completion standards for every Intent plus a **verification contract** for the criteria, checks, evidence and reviewers required for acceptance. An Assurance Gate applies those criteria to the proposed action. |
| Retrospective notes | **Organisational memory** that captures verified findings in reusable specifications, architecture decision records, evaluation suites, and playbooks. |
| Burndown chart | **Outcome and assurance dashboard** showing intended versus observed results, evidence status, approvals, and guardrail breaches. |

## Verification requirements

1. **Agree on evidence before execution.** Specify what establishes readiness to release and what later shows the outcome was achieved. Identify where the checks run, who or what verifies them, and who measures the outcome. Cover expected behaviour and relevant failure cases. Select functional validation, regression tests, independent review, security and compliance checks, architectural fitness checks, and accessibility or operational checks as applicable. Record which checks are required in the verification contract.
2. **Scale independence to risk.** For scoped, reversible work covered by standing authorisation, independent automated checks can satisfy the evidence requirements in Agent Scope. For material or hard-to-reverse work, have a qualified human review independently gathered evidence. Obtain explicit approval at the decision points defined by Agent Scope and applicable policy.
3. **Bind evidence to the decision.** Record the exact change or artifact version, environment, checks run, results, known limitations, and any approval. Repeat affected checks and reassess approval when the artifact, scope, or risk changes. Pause the affected action when required evidence is missing, stale, or contradictory.
4. **Separate release readiness from outcome acceptance.** Proceed after the Assurance Gate records that the required evidence, approvals, and any standing authorisation conditions are satisfied. After release, use observations over the agreed measurement window to assess actual value and unintended effects. Keep the Intent open while evidence is pending. For work without a deployment, verify the agreed result directly and record the Outcome Owner’s decision.

## Risk-based autonomy instead of blanket approvals

Assess risk for the action and environment. Consider affected users and systems, reversibility, data sensitivity, impact on rights or obligations, and applicable controls. Use demonstrated capability and confidence in the available evidence to decide how much autonomy the action can support. Record the tier and rationale in the risk field of the [Intent template](../templates/INTENT.md).

![PACE risk-based autonomy. Low: agents act within standing limits. Medium: independent checks and reserved approvals apply. High: a human reviews evidence and approves the action. Critical: a human leads and performs the action.](images/PACE_Risk_Based_Autonomy.png)

| Tier | Conditions | Default authority and evidence |
| --- | --- | --- |
| **Low** | Limited effect, easily reversible, and suitable for a standing policy. | The agent may act independently within the approved scope after the required automated checks pass and the standing conditions hold. |
| **Medium** | Bounded but meaningful impact, manageable recovery, or work needing stronger checks. | The agent may act within explicit permissions after independent verification and policy checks. Obtain human approval where Agent Scope or applicable policy reserves the action. |
| **High** | Significant user, operational, financial, or governance impact. | The agent may prepare work and supply evidence within Agent Scope. An independent verifier checks the candidate, and a named human reviews the evidence and explicitly approves the consequential action before it proceeds. |
| **Critical** | Severe, widespread, or hard-to-reverse consequences requiring direct human control. | A human leads and executes the consequential action after required approvals. Agents may assist with preparation, simulation, or evidence within approved limits. |

These are default decision profiles. Applicable policies may impose stricter controls. If the impact, reversibility, evidence, or assigned authority changes, pause the affected action and have the authorised human reassess it. See the [lifecycle approval rules](LIFECYCLE.md#when-human-review-and-approval-are-required) for how review, approval, and escalation work in practice.

## Governance practices

- **Name the decision-makers.** Assign an Outcome Owner and Engineering Owner, plus any domain, release, or operational approvers required by the work. Identify who can suspend delegated authority and who handles escalation.
- **Enforce Agent Scope in the tools.** Limit write access, credentials, environments, tools, and execution resources to the approved scope. Put required checks and approvals in the path to production or other consequential actions.
- **Use standing authorisation for defined routine work.** Record the human authoriser, qualifying conditions, required independent checks, and review date or expiry where applicable. Reference the standing policy from each Intent it covers. Escalate work outside those conditions to an authorised human. Record exceptions with a reason, scope, approver, and expiry or review date.
- **Keep decisions traceable.** Link the evidence, approvals, release and outcome in the Intent. Include Agent Scope for agent-led work. Follow the team's retention and access rules for sensitive information.
- **Respond and learn.** Contain failures through the agreed procedure. An agent may execute a recovery action covered by its approved scope. Escalate recovery outside that authority and suspend or reduce delegation when the evidence warrants it. Review what happened before widening authority. Reassess standing Agent Scope records when incidents, changes in capability, or new policy affect their assumptions.

## Weekly team review and continuous deployment

Review progress towards Goals weekly by default. Reprioritise Intents, resolve blockers and review evidence. Start work as soon as dependencies, readiness and authority allow. Intents can span several reviews. Record decisions as they happen.

Keep the default branch releasable. The pipeline builds each merge to the default branch and automatically deploys the artifact to testing/UAT when the required checks pass. The pipeline automatically promotes that same artifact to production once all required checks pass, operational readiness and recovery arrangements are confirmed, and all applicable approvals are recorded. Hold promotion if a check fails or evidence or approval is missing, conflicting, expired or stale. Recheck the exact candidate against the current production state before promotion. If a newer deployment supersedes it, prevent the older candidate from overwriting that release. A human performs critical actions. For example, the pipeline can deploy an inactive billing rule while a human controls its activation.

Use feature flags where appropriate to control exposure. After deployment, observe the result over the agreed window. The Outcome Owner accepts the Intent when the evidence supports it.

## Engineering metrics

Choose an outcome measure and relevant guardrails when defining intent. Record the baseline, target, population, evidence source, review date or observation window, and accountable owner. Compare results for similar work and report sample sizes or evidence gaps where they affect interpretation.

| Measure | How to use it |
| --- | --- |
| **Primary user or business outcome** | Measure the change the Intent was meant to achieve. For a confirmation step, track journeys with a duplicate per 1,000 eligible journeys before and after release. Count each affected journey once. |
| **Quality and safety guardrails** | Track adverse effects that would change the acceptance decision. For the same feature, track successful completion rate and support contacts over the same observation window. |
| **Intent-to-production time** | Elapsed time from the moment the Outcome Owner approves the Intent and its acceptance criteria to the first verified availability to the intended production cohort. For a staged rollout, state which cohort the measure covers. Start exposure when that cohort can use the change. Aggregate comparable changes using a median and report the observation period. |
| **Outcome realisation** | Compare the observed outcome with its baseline and target in the agreed window. Across Intents due for review, report how many met their target, missed it, or still lack sufficient evidence. |
| **First-pass verification rate** | Of Intents with a completed first verification decision, report the share whose first candidate passed all required checks without rework. Report pending initial checks separately and break down results by Intent Type or risk tier. |
| **Human intervention rate** | Report the share of started agent-led Intents that needed at least one unplanned human correction or takeover. Report planned reviews and approvals separately. |
| **Cost per verified outcome** | Divide attributable agent, compute, and human costs for a comparable cohort by the number of outcomes accepted against evidence. Count shared or bundled charges once. Include costs of unsuccessful attempts in the numerator and state how shared costs are allocated. If none were accepted, report the cost and zero accepted outcomes separately. |
| **Autonomous completion rate** | For Intents marked eligible for agent execution before work began, report the share of started Intents that agents completed with the required evidence and without human implementation or takeover. Record planned human reviews and approvals separately. Include incomplete and escalated Intents in the denominator and report their status. |
| **Escaped defect rate** | Count distinct defects attributed to released changes and discovered after production exposure, per 100 released changes. Compare cohorts using the same post-release window and report severity. |
| **Context reuse rate** | Of agent-led Intents eligible to reuse validated context, report the share that recorded such reuse. Count use that informed a decision, implementation, or check. |
| **Time to verified outcome** | Measure elapsed time from approval of the Intent and its acceptance criteria until the owner has sufficient evidence to assess the outcome. Track release lead time separately when post-release observation takes longer. |
| **Human effort and rework** | Track human time spent on review, intervention, and correction for comparable work. Use it to see whether delegation reduces effort or moves it elsewhere. |
| **Autonomy and control signals** | Track escalations, Agent Scope exceptions, and rollbacks by risk category, with the number of applicable Intents or releases as the denominator. Review useful escalations as evidence that controls are working. |
| **Cost and resource use** | Track agent cost and material infrastructure or operational effort for comparable work. Read them alongside outcome and quality data. |

Code volume, task counts, and agent activity can help diagnose the workflow. Judge success by the observed outcome and the quality, safety, effort, and cost of achieving it. An inconclusive result calls for more evidence, a revised measurement plan or a recorded decision to stop. The Outcome Owner records why the team stopped and whether the outcome remains unverified.
