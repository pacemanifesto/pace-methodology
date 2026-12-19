# PACE Guide v1.0

## Purpose

Use this guide to run a small pilot of **Purposeful Agentic Continuous Engineering** on one real software change. Choose a measurable outcome, give the agent explicit authority, verify the work before release, and review what users experienced afterwards.

[The PACE Manifesto and its twelve principles](https://doi.org/10.5281/zenodo.25413252) set out the foundations. The [methodology guide](METHODOLOGY.md), [lifecycle](LIFECYCLE.md), and [roles guide](ROLES.md) provide the detailed reference.

## Start with one work item

Choose a bounded, reversible change with an observable outcome, an existing delivery path, and a human who can follow it through production. Use the team's issue tracker as the work record and link the change, checks, approvals and observations from there.

1. **Define intent.** Name the Outcome Owner. Record who is affected, the result you want, the baseline, and the acceptance criteria. The Engineering Owner or another authorised human records the [Agent Delegation Plan](../templates/AGENT_DELEGATION_PLAN.md), the human-approved record of what an agent may do independently, what evidence it must produce, and when it needs approval.
2. **Plan and execute.** Give the agent the intent, delegation plan and relevant context. The agent can choose implementation steps inside the delegation plan. Have it record assumptions, material changes, and links to the work. Pause affected work if scope, risk, required evidence, or permissions change.
3. **Verify and release.** Have the designated verifier check evidence for the exact change being released. Record the result and obtain any required human approval before the reserved action. If standing authorisation covers the action, confirm all conditions and required checks before proceeding. Pause when required evidence is missing, stale, or contradictory.
4. **Observe and adapt.** Compare production results with the baseline and guardrails. The Outcome Owner records whether to accept, keep observing, or request corrective work. The operational owner handles containment and recovery within policy. Feed what you learn into the next work item or Agent Delegation Plan.

**Keep two decisions visible.** Release approval determines whether a specific change can go live. Outcome acceptance determines whether that change achieved the result the team intended.

### Delegated authority and collaboration

The **Agent Delegation Plan** is where an authorised human grants the agent permission to act and sets the limits, required evidence, and approval points. A **collaboration contract** records what each participant will deliver, the assumptions they are working from, and how they will hand off work within those limits. Both can live in the same work item.

For example, the delegation plan may permit an agent to edit a workflow and test it in staging. The collaboration contract can specify that the agent hands the reviewer a pull request and test results, with any unresolved assumptions called out.

## Weekly cycles, releases, and ceremonies

Use a weekly coordination cycle as a starting cadence. Review priorities, dependencies, and what is ready to delegate at the start of the week. Let work advance as evidence and approvals allow. Near the production window, review release readiness and any outcomes whose observation window has ended. Carry unfinished work forward with its owner, blocker, and next decision.

### Release steps

![PACE release flow: merge into the default branch, run pipeline checks, deploy passing builds automatically to testing/UAT, verify readiness and approvals, then tag and promote the tested artifact to production.](images/PACE_Release_Steps.png)

1. **Merge ready work.** Use short-lived branches for work items. Merge reviewed pull requests into the default branch when the required checks pass.
2. **Deploy automatically to testing/UAT.** On every merge to the default branch, build and run the required pipeline checks. When they pass, record the commit and artifact and deploy that artifact automatically to testing/UAT. If a check fails, hold deployment and fix the issue on the default branch through the normal review path. Keep UAT results tied to the exact candidate tested, even if a later merge deploys a newer candidate.
3. **Tag and promote to production.** Use a weekly production window as the default opportunity. Once required verification and approvals are recorded, tag the exact tested commit and promote the corresponding UAT artifact. Hold a release when readiness or evidence is insufficient. Use an out-of-cycle window for urgent fixes and schedule breaking releases when the team is ready. Teams define their own tag and versioning conventions.
4. **Manage exposure and recovery.** Use feature flags where appropriate to test or deploy a change before exposing it broadly. Verify the disabled path, name who can change the flag, and apply the Agent Delegation Plan and policy to production enablement. If a rollout harms users, disable the flag or restore a known-good artifact under the recovery plan. Deliver the permanent fix through the default branch and a new release.

### Ceremonies as needed

Use the weekly review as the default coordination point. Keep routine status, evidence, and decisions in the work item, pull request, or release record. Bring people together when they need to resolve an issue in real time. A required review or approval can happen asynchronously when policy permits, with the decision recorded either way.

| When to meet | What to decide |
| --- | --- |
| Intent or acceptance criteria are unclear | Agree on the outcome, evidence, and delegation limits with the owners. |
| A dependency, scope change, or escalation blocks progress | Decide who acts next and whether the plan or permissions need to change. |
| A consequential release needs joint judgement | Resolve open questions about evidence, approval, rollout, and recovery. |
| An outcome, incident, or recurring problem warrants reflection | Decide what to change in the workflow, checks, or delegation plan. |

## Worked example · Reduce duplicate request submissions

This is a hypothetical example. The thresholds, counts, and decisions illustrate how to run the pilot.

### 1. Define intent and approve the Agent Delegation Plan

The product team sees duplicate requests when customers click **Submit** again while the first request is still processing. Show that the request is in progress and suppress repeat clicks while it remains pending. Confirm receipt once submission succeeds.

| Intent record | Decision |
| --- | --- |
| **Scope** | One customer request workflow. Keep the change behind a reversible feature flag. |
| **Outcome Owner** | The product owner owns the target and decides whether the outcome has been achieved. |
| **Baseline and target** | In the previous seven comparable days, 40 of 2,000 eligible request journeys produced a duplicate. Reduce the rate from 20 to at most 10 journeys with a duplicate per 1,000 eligible journeys. Use the same eligibility and duplicate-detection rules in both windows. Count each affected journey once. |
| **Guardrail** | Completion rate must stay at or above 93%. The baseline was 1,880 of 2,000 eligible journeys, or 94%. |
| **Outcome window** | Compare the first seven full days after full rollout with the baseline. Exclude the staged rollout. If fewer than 2,000 eligible journeys are observed, keep the outcome open and have the Outcome Owner agree a revised review date. |

The Engineering Owner authorises the following delegation plan before the agent begins.

| Plan field | Approved boundary |
| --- | --- |
| **Risk and reversibility** | **High for production enablement.** The change affects a customer-facing workflow. The new step could interrupt completion or leave customers unsure whether a request arrived. The operational owner can disable the flag to restore the previous behaviour. Inspect any requests already affected. |
| **Delegated authority** | The agent may inspect the scoped workflow, edit it and its tests on a branch, open a pull request, and run checks in CI and staging. The agent may use synthetic accounts only. Production access, enabling the flag, and changes to the submission API are outside the delegation plan. |
| **Readiness evidence** | An independent CI run checks repeated taps, slow responses, errors and retry behaviour. A human reviewer checks keyboard and screen-reader interaction, confirms the metrics are emitted as expected, and verifies recovery in staging. |
| **Outcome evidence** | The operational owner supplies the production duplicate rate and completion rate for the agreed cohort and window. The product owner assesses them against the target and guardrail. |
| **Approval and escalation** | The named release approver authorises the production change, including flag enablement and any rollout expansion, after the reviewer checks the evidence. A human operator executes the authorised action. The agent pauses if it needs a broader scope or if required checks fail or disagree. |
| **Reassessment** | Revisit the delegation plan if the change affects another workflow, requires production data, alters instrumentation or recovery, or changes the release artifact or risk. Repeat affected checks and renew approval where required. |

### 2. Plan and execute within the delegation plan

The agent proposes the sequence **implement the confirmation and in-flight guard, add tests, then verify in staging**. It opens a pull request, links the intent and delegation plan, and records which workflow and cases it changed. The collaboration contract calls for the candidate commit, test results, and any unresolved assumptions to be handed to the reviewer. The Engineering Owner confirms that the flag, workflow scope, and production permissions match the delegation plan.

For this example, independent CI checks pass. The human reviewer confirms that customers hear the receipt message using a screen reader, that keyboard interaction works, and that staging can return to the previous flow by disabling the flag. The evidence links in the work item identify the exact pull request and candidate commit.

### 3. Verify and release to production

The release approver records the candidate commit, production environment, verification evidence, and authorised action in the work item. The authorisation covers deploying with the flag off, then enabling it for 10% of eligible traffic. The operational owner watches completion, errors, and duplicate requests. Use the first two hours to check monitoring and look for immediate failures. Keep the rollout at 10% until the early safety check is complete and at least 200 eligible journeys exposed to the change have been observed. At the baseline traffic level this may take about a week, so review the rollout at the end of the week if the minimum has not been reached. Suspend rollout and disable the flag if completion among exposed journeys is below 93% after the minimum is reached, or immediately if the normal incident threshold is breached.

In this walkthrough, the first 200 eligible journeys exposed to the change include 188 completions (94%), and no incident threshold is breached. The release approver records approval to expand to 100%, and the operator updates the flag and logs the time. The outcome measurement starts with the next full day.

### 4. Review outcomes and adapt

After a week at full rollout, the operational owner records the following observations.

| Measure | Baseline | After full rollout | Result |
| --- | --- | --- | --- |
| Journeys with a duplicate per 1,000 eligible journeys | 40 of 2,000 · **20** | 16 of 2,000 · **8** | Meets the target of at most 10 |
| Successful completion rate | 1,880 of 2,000 · **94%** | 1,870 of 2,000 · **93.5%** | Meets the 93% guardrail |

The Outcome Owner accepts the pilot outcome for the measured window. The decline in completion is within the guardrail and is recorded for follow-up. The team keeps monitoring and adds slow-response and repeat-submit cases to regression checks. The before/after comparison supports the decision for this pilot. Concurrent changes or shifts in traffic could also have affected the result.

## What to capture from your pilot

Keep one linked record containing the **intent, delegation plan, evidence, release decision, observed outcome, and follow-up**. You can reuse this example and the [three Agent Delegation Plan examples](../templates/AGENT_DELEGATION_PLAN.md#worked-examples) for changes with different risk levels.

At the outcome review, ask the practitioner who ran the work and the human who made the release decision:

- Did the delegation plan make it clear what the agent could do, who could approve an exception, and when to pause?
- Could the verifier and release approver find enough independent evidence for the exact change?
- Did the outcome and guardrails answer whether the change helped? What would you measure differently?
- Which part of the guide helped a real decision, and which part added work or left a gap?

Record feedback with the decision or example it affected. Revise the guide where practitioners repeatedly need to interpret a boundary or invent a missing step.

## Transition from Agile to PACE

Use the following as an illustrative adoption sequence. Advance when the team can demonstrate readiness for the next step.

| Example timing | Focus | Evidence to proceed |
| --- | --- | --- |
| **Days 1–30** | Pilot Intent Contracts and Agent Delegation Plans within one existing team. Keep its useful planning and feedback routines. | Real work items have clear owners, scoped permissions, and evidence-based acceptance. |
| **Days 31–60** | Add bounded orchestration for work with clear dependencies. Set up independent checks and auditable handoffs. | The team can trace assignments, decisions, verification results, and escalations without widening agent authority by default. |
| **Days 61–90** | Let suitable work start when ready and progress through continuous assurance. Keep a deliberate release cadence where appropriate. | Compare outcome and guardrail measures with the pilot baseline and demonstrate that the team can hold or recover a release. |
| **Beyond 90 days** | Expand delegated authority by risk tier and reuse validated context across teams. | Widen scope when outcomes, quality, and human oversight support it. Record gaps and retain or narrow delegation where evidence is insufficient. |

Start with one product engineering team. Treat the pilot as evidence about where PACE helps in that setting and where its design needs refinement.
