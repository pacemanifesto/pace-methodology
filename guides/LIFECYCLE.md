# PACE lifecycle

## Purpose

The PACE lifecycle shows how a team defines an outcome, delegates work to agents, verifies the result, and adapts after release. Use it to decide when work can advance under an [Agent Delegation Plan](../templates/AGENT_DELEGATION_PLAN.md), the human-approved record of what an agent may do independently, what evidence it must produce, and when it needs approval. See [PACE roles and decision rights](ROLES.md) to assign responsibility at each decision point and [methodology scope and operating practices](METHODOLOGY.md) for the records and metrics used in this lifecycle.

![PACE multi-agent workflow: Define intent, Plan and execute through build, test and review branches, Verify and release, then Observe and adapt with feedback to Define intent](images/PACE_Multi_Agent_Workflow.png)

The branches show different responsibilities. Test and review agents can prepare in parallel, then verify the exact candidate produced by the build agent. Their evidence informs release, and a named human approves any reserved action.

## How PACE relates to Agile, DevOps and AI-DLC

| Practice | What it addresses | How it works with PACE |
| --- | --- | --- |
| **Agile** | Customer collaboration, frequent delivery of working software, and adaptation as teams learn. | Use Agile practices for discovery, prioritisation, and feedback where they serve the team. PACE adds explicit decisions about agent authority, verification, and outcome ownership. Readiness, dependencies, and risk govern when agents advance work. A team can keep its planning cadence and use an Agent Delegation Plan for each agent-led item. Story points, where used, estimate effort. The delegation plan governs delegated authority. [Agile Manifesto principles](https://agilemanifesto.org/principles.html) |
| **DevOps** | The practices and delivery capabilities that let teams change and operate systems safely, including automated testing, deployment, and feedback. | Use pipelines, access controls, and monitoring to enforce the Agent Delegation Plan and collect verification evidence. PACE defines who may initiate an action, the evidence required to proceed, and who accepts its consequences. Existing release and operational controls still apply. [DORA continuous delivery capability](https://dora.dev/capabilities/continuous-delivery/) |
| **AWS AI-DLC** | An AI-driven development workflow organised around Inception, Construction, and Operations, with stages tailored to the work and human approvals at decision gates. | Both approaches use AI to plan and execute work with human oversight. PACE makes standing, risk-based delegation explicit through the Agent Delegation Plan. A low-risk action can proceed when the required independent checks pass and it satisfies the conditions of existing human authorisation. AI-DLC can supply a workflow inside those boundaries, with its required gates respected. [AWS AI-DLC adaptive workflows](https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/) |

## The PACE development lifecycle

PACE stands for **Purposeful Agentic Continuous Engineering**. These four pillars guide decisions throughout the lifecycle. The lifecycle uses four recurring activities to describe what teams do. For example, purposeful engineering guides both setting the outcome and checking whether it was achieved.

Assurance starts when acceptance criteria are set and continues after release. Evidence can return work to an earlier activity at any point. Apply the activities at the scale of the outcome, from a single documentation change to an initiative with several work items and owners. Ready activities can proceed asynchronously when dependencies and authority permit. Verification findings can return work to execution or intent, and outcome evidence can inform a new cycle.

| Activity | Work and exit evidence | Human decision |
| --- | --- | --- |
| **Define intent** | Record the intended outcome, who it serves, constraints, evidence required for release, and how and when the outcome will be assessed. Name the Outcome Owner. Capture architectural, security, and compliance constraints in the Intent Contract and assess impact and reversibility. Record the Agent Delegation Plan, including environments, permissions, verification and escalation triggers. | The Outcome Owner accepts the intent and criteria. The Engineering Owner or another authorised human sets or confirms the delegation plan. For routine work that meets a standing policy, record the policy reference and its authoriser. |
| **Plan and execute** | Plan work against dependencies, assign tasks, and implement within explicit limits. Use a [collaboration contract](METHODOLOGY.md#concepts-and-artifacts) to record deliverables, assumptions, and handoffs where work crosses participants. Record changes and verification evidence. When several agents are involved, use the [orchestration roles and handoffs](ROLES.md#the-new-team-structure) to coordinate their work. Keep each change small enough to inspect and contain where practical. | The Outcome Owner approves changes to intent or acceptance criteria. The Engineering Owner or another authorised human approves changes to delegated authority. Route consequential changes to the relevant owner or approver before the agent acts. Agents can choose implementation steps within their delegation plan. |
| **Verify and release** | Check the change against the agreed criteria using independent evidence. Confirm readiness, applicable approvals, observability and recovery or correction options. Preserve the decision and evidence for the exact version or action. | A qualified human reviews the evidence when the impact requires it. Obtain explicit approval from the named approver when the delegation plan or policy requires it. A pre-authorised release can proceed when all required checks pass and all standing conditions hold. Release timing can follow a deliberate production cadence. |
| **Observe and adapt** | Observe the outcome and side effects, compare results with intent, and capture validated findings in shared specifications, architecture decisions, evaluation suites, or playbooks. Contain failures under the agreed procedure and return to Define intent for new work. | The Outcome Owner records whether the outcome was achieved and decides whether to continue observing, close, or request corrective work. The operational owner directs any recovery beyond standing authority and can suspend delegation immediately. An authorised human approves changes to future authority or shared policy. |

For a recommended weekly coordination rhythm, automatic deployment to testing/UAT on passing merges to the default branch, and tagged production releases, see [Weekly cycles, releases, and ceremonies](PACE_GUIDE.md#weekly-cycles-releases-and-ceremonies).

### When human review and approval are required

Use the [four risk tiers](METHODOLOGY.md#risk-based-autonomy-instead-of-blanket-approvals) to select a default delegation profile, then apply the controls in the work item and applicable policy.

**Review** examines the evidence and records a finding. **Approval** authorises a specific action or accepts a decision. A reviewer may recommend proceeding, while the named approver remains responsible for the decision.

| Situation | Required decision |
| --- | --- |
| Routine, reversible work within a standing delegation plan | Proceed when the independent checks named in the delegation plan pass and the standing policy conditions hold. Examples include a scoped documentation fix and its link or build checks. |
| Significant user impact or a consequential technical trade-off | Treat the consequential action as High risk by default. Have a qualified human review the impact, evidence and recovery plan. Obtain explicit approval from the named human before the consequential action, such as enabling a customer-facing feature in production. |
| Irreversible or high-impact action, or a mandatory control | Obtain explicit human approval at the points defined by the delegation plan and applicable policy. For an irreversible billing change, the Billing Owner approves the implementation plan before implementation and separately approves the production action after reviewing the evidence. A human leads and performs critical actions. Use a human operator for other actions where the delegation plan or policy reserves execution. |
| Out-of-scope request, increased risk, or missing or conflicting evidence | Pause the affected action and escalate. The named human resolves the issue, revises the delegation plan, or rejects the action. Re-run the affected checks after substantive changes. |

Approval applies to the artifact, environment and action reviewed. When those details or the risk change, pause the affected action, repeat affected checks and obtain renewed approval if required. For an approval, record the decision, approver, evidence, version or action, and any conditions. If a required approver is unavailable, hold the action and use the existing escalation path.

## Example · Releasing a customer-facing confirmation step

The product owner acts as Outcome Owner and sets a target to reduce the rate of journeys with a duplicate per 1,000 eligible journeys, with successful completion rate as a guardrail. The Engineering Owner delegates implementation and staging tests while reserving production enablement. Independent end-to-end and accessibility checks establish readiness, including a test that one user action produces one submission. The named release approver reviews the evidence and authorises enabling the flag. The operational owner monitors failures and can disable the flag under the recovery plan. After the observation window, the Outcome Owner compares results with the baseline and decides whether to accept, continue observing, or request corrective work. See the [end-to-end pilot example](PACE_GUIDE.md#worked-example--reduce-duplicate-request-submissions) for the full decision and evidence trail.
