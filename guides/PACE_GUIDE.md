# PACE Guide · Draft for review

## Purpose

Use this guide to run a small pilot of **Purposeful Agentic Continuous Engineering** on one real software change. Choose a measurable outcome, give the agent explicit authority, verify the work before release, and review what users experienced afterwards.

[The PACE Manifesto and its twelve principles](https://doi.org/10.5281/zenodo.25413252) set out the foundations. The [methodology guide](METHODOLOGY.md), [lifecycle](LIFECYCLE.md), and [roles guide](ROLES.md) provide the detailed reference.

## Start with one Intent

Use **Purpose → Goal → Intent**. Link the project's Purpose to a measurable Goal and choose one [Intent Type](METHODOLOGY.md#intent-types). Use the team’s tracker as the Intent Registry. Keep implementation steps in a checklist and create separate Intents for independently verifiable results.

Choose a bounded, reversible change with an observable outcome, an existing delivery path, and a human who can follow it through production. Link the change, checks, approvals and observations from the Intent.

1. **Define intent.** Name the Outcome Owner. Record who is affected, the result you want, the baseline and the acceptance criteria. The Outcome Owner approves the Intent before execution. The Engineering Owner or another authorised human uses the [Intent template](../templates/INTENT.md) to define Agent Scope for agent-led work. Record what the agent may do independently, what evidence it must produce and when it needs approval.
2. **Plan and execute.** Give the agent the Intent, Agent Scope and relevant context. The agent can choose implementation steps inside Agent Scope. Have it record assumptions, material changes, and links to the work. Pause affected work if scope, risk, required evidence, or permissions change.
3. **Verify and release.** Have the designated verifier check evidence for the exact change being released. Record the result and obtain any required human approval before the reserved action. If standing authorisation covers the action, confirm all conditions and required checks before proceeding. Pause when required evidence is missing, stale, or contradictory.
4. **Observe and adapt.** Compare production results with the baseline and guardrails. The Outcome Owner records whether to accept, keep observing, or request corrective work. The operational owner handles containment and recovery within policy. Feed what you learn into the next Intent or Agent Scope.

**Keep two decisions visible.** Release readiness determines whether a specific change can go live. It includes any required approvals. Outcome acceptance determines whether that change achieved the result the team intended.

### Delegated authority and collaboration

An authorised human uses the Intent to define **Agent Scope**, including what the agent may do, the evidence it must produce and when it must ask for approval. A **collaboration contract** records what each participant will deliver, the assumptions they are working from, and how they will hand off work within those limits. Both can live in the same Intent.

For example, Agent Scope may permit an agent to edit a workflow and test it in staging. The collaboration contract can specify that the agent hands the reviewer a pull request and test results, with any unresolved assumptions called out.

<a id="weekly-cycles-releases-and-ceremonies"></a>

## Weekly team review and continuous deployment

Review Goals, priorities, dependencies, blockers and evidence weekly by default. Start ready Intents as soon as authority and dependencies allow. Record the next decision and owner for open work. Intents can span reviews.

### Release steps

![Passing merges deploy automatically to testing/UAT. After verification, readiness and approvals, the pipeline deploys the same artifact to production. Hold on missing evidence and review outcomes after release.](images/PACE_Release_Steps.png)

1. **Merge ready work.** Use short-lived branches for Intents. Merge reviewed pull requests into the default branch when the required checks pass.
2. **Deploy automatically to testing/UAT.** On every merge to the default branch, build and run the required pipeline checks. When they pass, record the commit and artifact and deploy that artifact automatically to testing/UAT. If a check fails, hold deployment. Return a faulty candidate to Build and submit the correction through the normal review path. Keep UAT results tied to the exact candidate tested. If a later release supersedes a candidate, block its promotion and reassess against the current production state.
3. **Deploy automatically to production.** Promote the exact tested artifact when all required checks pass, operational readiness and recovery arrangements are confirmed, and applicable approvals are recorded. Hold deployment if checks fail, evidence is missing, conflicting or stale, or required approvals are missing or expired. Recheck affected conditions after changes. Keep critical actions under direct human control.
4. **Manage exposure and recovery.** Use feature flags where appropriate to test or deploy a change before exposing it broadly. Verify the disabled path, name who can change the flag, and apply Agent Scope and policy to production enablement. If a rollout harms users, disable the flag or restore a known-good artifact under the recovery plan. Deliver the permanent fix through the default branch and a new release.

### When to meet

Use the weekly review as the default coordination point. Keep routine status, evidence, and decisions in the Intent, pull request, or release record. Bring people together when they need to resolve an issue in real time. A required review or approval can happen asynchronously when policy permits, with the decision recorded either way.

| When to meet | What to decide |
| --- | --- |
| Intent or acceptance criteria are unclear | Agree on the outcome, evidence, and delegation limits with the owners. |
| A dependency, scope change, or escalation blocks progress | Decide who acts next and whether the Intent or Agent Scope needs to change. |
| A consequential release needs joint judgement | Resolve open questions about evidence, approval, rollout, and recovery. |
| An outcome, incident, or recurring problem warrants reflection | Decide what to change in the workflow, checks, or Agent Scope. |

## Worked example · Reduce duplicate request submissions

This is a hypothetical example. The thresholds, counts, and decisions illustrate how to run the pilot.

### 1. Define intent and approve Agent Scope

The existing workflow allows repeat submissions. The product team sees duplicate requests when customers click **Submit** again while the first request is still processing. The team introduces progress feedback and receipt confirmation as a new capability.

| Intent record | Decision |
| --- | --- |
| **Intent** | Show progress, prevent repeat submissions while a request is pending and confirm receipt. |
| **Purpose** | Help customers submit requests reliably. |
| **Goal** | Halve the rate of journeys with duplicates while keeping completion at or above 93%. |
| **Intent Type** | Feature. Introduce progress feedback and receipt confirmation. |
| **Acceptance checks** | Show progress while a request is pending. Repeated clicks create one request. Success produces an accessible receipt. A failed request allows a retry. |
| **Constraints and dependencies** | One customer request workflow. Keep the change behind a reversible feature flag. |
| **Outcome Owner** | The product owner owns the target and decides whether the outcome has been achieved. |
| **Baseline and target** | In the previous seven comparable days, 40 of 2,000 eligible request journeys produced a duplicate. Reduce the rate from 20 to at most 10 journeys with a duplicate per 1,000 eligible journeys. Use the same eligibility and duplicate-detection rules in both windows. Count each affected journey once. |
| **Guardrail** | Completion rate must stay at or above 93%. The baseline was 1,880 of 2,000 eligible journeys, or 94%. |
| **Outcome window** | Compare the first seven full days after full rollout with the baseline. Exclude the staged rollout. If fewer than 2,000 eligible journeys are observed, keep the Intent open. Agree a longer observation window and a comparable baseline with the Outcome Owner before reassessing. |

The Outcome Owner approves the Intent and acceptance checks. The Engineering Owner approves Agent Scope before work begins. The same Intent records the release and outcome decisions below.

| Agent Scope field | Approved boundary |
| --- | --- |
| **Risk and reversibility** | **High for production enablement.** The change affects a customer-facing workflow. The new step could interrupt completion or leave customers unsure whether a request arrived. The operational owner can disable the flag to restore the previous behaviour. Inspect any requests already affected. |
| **Agent Scope** | The agent may inspect the scoped workflow, edit it and its tests on a branch, open a pull request, and run checks in CI and staging. The agent may use synthetic accounts only. Production access, enabling the flag, and changes to the submission API are outside Agent Scope. |
| **Readiness evidence** | An independent CI run checks repeated taps, slow responses, errors and retry behaviour. A human reviewer checks keyboard and screen-reader interaction, confirms the metrics are emitted as expected, and verifies recovery in staging. |
| **Outcome evidence** | The operational owner supplies the production duplicate rate and completion rate for the agreed cohort and window. The product owner assesses them against the target and guardrail. |
| **Approval and escalation** | The named release approver authorises deployment and initial flag enablement after reviewing the evidence. Each expansion requires a separate decision. The pipeline deploys with the flag off. A human operator controls exposure. The agent pauses if it needs a broader scope or if required checks fail or disagree. |
| **Reassessment** | Revisit Agent Scope if the change affects another workflow, requires production data, alters instrumentation or recovery, or changes the release artifact or risk. Repeat affected checks and renew approval where required. |

### 2. Plan and execute within Agent Scope

The agent adds a progress indicator and receipt confirmation, blocks repeat clicks while the request is pending and adds tests. It opens a pull request, links the Intent and its Agent Scope, and records which workflow and cases it changed. The collaboration contract calls for the candidate commit, test results, and any unresolved assumptions to be handed to the reviewer. The Engineering Owner confirms that the flag, workflow scope, and production permissions match Agent Scope.

The reviewed pull request merges into the default branch. The pipeline builds the merged commit, runs independent checks and automatically deploys the passing artifact to testing/UAT. In testing/UAT, the human reviewer confirms that customers hear the receipt message using a screen reader, that keyboard interaction works, and that the tested workflow can return to the previous flow by disabling the flag. The evidence links in the Intent identify the pull request, merged commit, tested artifact and environment.

### 3. Verify and release to production

The team agrees on incident thresholds and names the operator who can disable the flag. The release approver confirms monitoring, recovery arrangements and operational readiness. The approver records the candidate commit, artifact, production environment, verification evidence and authorised actions in the Intent. The authorisation covers deploying with the flag off, then enabling it for 10% of eligible traffic. Once all gates pass, the pipeline deploys the tested artifact automatically with the flag off.

The operator enables the approved 10% rollout. The operational owner watches completion, errors, and duplicate requests. During the first two hours, the operational owner checks monitoring and looks for immediate failures. Keep the rollout at 10% until the early safety check is complete and at least 200 eligible journeys exposed to the change have been observed. At the baseline traffic level of 2,000 journeys per week, a 10% rollout reaches about 200 journeys in a week. Review the rollout at that point if the minimum has not been reached. Suspend rollout and disable the flag if completion among exposed journeys is below 93% after the minimum is reached, or immediately if the normal incident threshold is breached.

In this walkthrough, the first 200 eligible journeys exposed to the change include 188 completions (94%), and no incident threshold is breached. The release approver records approval to expand to 100%, and the operator updates the flag and logs the time. The outcome measurement starts with the next full day.

### 4. Review outcomes and adapt

After a week at full rollout, the operational owner records the following observations.

| Measure | Baseline | After full rollout | Result |
| --- | --- | --- | --- |
| Journeys with a duplicate per 1,000 eligible journeys | 40 of 2,000 · **20** | 16 of 2,000 · **8** | Meets the target of at most 10 |
| Successful completion rate | 1,880 of 2,000 · **94%** | 1,870 of 2,000 · **93.5%** | Meets the 93% guardrail |

The Outcome Owner accepts the pilot outcome for the measured window. The decline in completion is within the guardrail and is recorded for follow-up. The team keeps monitoring and retains the slow-response and repeat-submit checks in its regression suite. The before/after comparison supports the decision for this pilot. Concurrent changes or shifts in traffic could also have affected the result.

## What to capture from your pilot

If a check fails before acceptance, keep this Intent open, correct the issue and retest. Record a defect attributable to the release as an escaped defect if the team finds it after production exposure, even while the Intent is open. If repeat clicks violate the accepted behaviour after acceptance, link a Defect Intent with the affected release and evidence. Investigate other causes of duplicates separately. If the team revises the agreed behaviour, link a Change Intent and reassess permissions and checks.

Keep one linked record containing the **Intent, Agent Scope, evidence, release decision, observed outcome, and follow-up**. You can reuse this example and the [three worked Intent examples](../templates/INTENT.md#worked-examples) for changes with different risk levels.

At the outcome review, ask the practitioner who ran the work and the human who made the release decision:

- Did Agent Scope make it clear what the agent could do, who could approve an exception, and when to pause?
- Could the verifier and release approver find enough independent evidence for the exact change?
- Did the outcome and guardrails answer whether the change helped? What would you measure differently?
- Which part of the guide helped a real decision, and which part added work or left a gap?

Record feedback with the decision or example it affected. Revise the guide where practitioners repeatedly need to interpret a boundary or invent a missing step.

## Transition from Agile to PACE

Use the following as an illustrative adoption sequence. Advance when the team can demonstrate readiness for the next step.

| Example timing | Focus | Evidence to proceed |
| --- | --- | --- |
| **Days 1–30** | Pilot typed Intents with Agent Scope within one existing team. Start ready work as dependencies allow. | Real Intents have clear owners, scoped permissions, and evidence-based acceptance. |
| **Days 31–60** | Add bounded orchestration for work with clear dependencies. Set up independent checks and auditable handoffs. | The team can trace assignments, decisions, verification results, and escalations without widening agent authority by default. |
| **Days 61–90** | Extend continuous deployment to more eligible changes once the team can verify the required controls. | Compare outcome and guardrail measures with the pilot baseline and demonstrate that the team can hold or recover a release. |
| **Beyond 90 days** | Expand delegated authority by risk tier and reuse validated context across teams. | Widen scope when outcomes, quality, and human oversight support it. Record gaps and retain or narrow delegation where evidence is insufficient. |

Start with one product engineering team. Treat the pilot as evidence about where PACE helps in that setting and where its design needs refinement.
