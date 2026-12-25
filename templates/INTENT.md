# PACE Intent template

## What is an Intent?

An **Intent** is the unit of work a PACE team prioritises, assigns and verifies. It describes the result the team wants, who owns it, what constraints apply and how the team will recognise success. Each Intent contributes to a Goal that serves the project's Purpose.

Keep one record per Intent in the Intent Registry. The Outcome Owner agrees the acceptance checks with the Engineering Owner and approves the Intent before execution. After verification, the Outcome Owner compares the observed outcome with the Intent before accepting the work.

## How an Intent defines Agent Scope

For agent-led work, the Engineering Owner or another authorised human uses the Intent to define **Agent Scope** within that record. Specify what the agent may do independently, what evidence it must produce and when it must ask for approval.

For example, an Intent might require customers to receive only one confirmation when they retry a submission. Agent Scope can allow the agent to edit the workflow and run staging tests while reserving production enablement for a human.

Record the authoriser and any standing policy before execution. Use the [risk tiers](../guides/METHODOLOGY.md#risk-based-autonomy-instead-of-blanket-approvals) to set limits based on impact, reversibility and demonstrated capability. Pause when the work exceeds those limits, risk changes or evidence is missing or contradictory. Repeat affected checks and renew approval where required.

## Copyable template

| Field | Fill in for this Intent |
| --- | --- |
| **Intent** | State the expected result in one sentence. |
| **Purpose and Goal** | Link the project Purpose and measurable Goal. |
| **Tracking** | Record priority, status, assignee and next decision. Link related Intents and any incident or affected release. |
| **Intent Type** | Select one [type](../guides/METHODOLOGY.md#intent-types) based on the result. |
| **Constraints and dependencies** | Record limits, prerequisites and related Intents. Add checklist steps if helpful. |
| **Acceptance checks** | Define expected behaviour, failure cases and shared completion standards. |
| **Outcome and owner** | Name the Outcome Owner. Record the baseline, target and guardrails where applicable. |
| **Risk and reversibility** | Which tier applies and why? Who or what could be affected? How would we undo or contain an unwanted effect? |
| **Agent Scope** | For agent-led work, name the authoriser and any standing policy. What may the agent decide or do independently? Specify the scope, environments, resources and limits. |
| **Readiness evidence** | Identify the independent checks and verifier. For deployment, confirm monitoring, operational readiness and recovery arrangements. |
| **Outcome evidence** | What will the Outcome Owner observe after release or completion, and over what window, before accepting the outcome? |
| **Approval and escalation** | Which actions require human approval, who gives it, and when must the agent stop and escalate? Record approvals against the action, version and environment covered. |
| **Reassessment** | What changes or signals trigger reassessment? Who may revise and re-authorise Agent Scope before work continues? |
| **Decision record** | Record initial approval of the Intent. Link the exact candidate, checks, approvals, deployment and observations where applicable. Record acceptance, continued observation or follow-up with the owner and date. |

For deployable changes, the pipeline automatically deploys passing builds from default-branch merges to testing/UAT. The pipeline promotes the same tested artifact automatically to production once all checks pass, operational readiness is confirmed and required approvals are recorded. A human performs critical actions. Return a faulty candidate to Build within the approved scope. Pause on conflicting evidence or changed risk. Keep the Intent open while evidence is pending. If work stops without acceptance, record the reason and unverified outcome.

## Worked examples

| Field | Public documentation edit | Customer-facing workflow change | Irreversible billing-rule change |
| --- | --- | --- | --- |
| **Intent** | Correct the two broken setup links. | Show progress, prevent repeat submissions while a request is pending and confirm receipt. | Apply the approved rule to future invoices. |
| **Purpose and Goal** | Help developers get started. Eliminate broken links on the setup page. | Help customers submit requests reliably. Halve the rate of journeys with duplicates from 20 to at most 10 per 1,000 journeys while keeping completion at or above 93%. | Bill customers accurately. Match all affected invoices to the approved rule. |
| **Tracking** | Link the original documentation Intent and affected version. | Link the rollout and monitoring records. | Link the approved policy and effective date. |
| **Intent Type** | Defect | Feature | Change |
| **Constraints and dependencies** | One page and approved destinations. | One workflow, synthetic test accounts and a reversible flag. | Approved rule, effective date and affected accounts. |
| **Acceptance checks** | Every corrected link reaches the expected page. | Show progress and create one request for repeat clicks while pending. Confirm receipt accessibly and allow retries after failure. | All affected invoices match expected values and earlier invoices remain intact. |
| **Outcome and owner** | Docs owner. Reduce broken links on this page from two to zero. | Product owner. Halve the duplicate rate while protecting completion. | Billing owner. All affected invoices must match the approved rule. |
| **Risk and reversibility** | **Low.** Limited to one page. Revert the commit. | **High for production enablement.** Users may abandon or repeat submissions. Disable the feature flag. | **Critical.** Incorrect invoices affect customers. Issued invoices may require credits and reconciliation. |
| **Agent Scope** | The Engineering Owner’s standing docs policy allows edits to this page and link checks. | The Engineering Owner authorises implementation behind a flag and staging tests with synthetic accounts. The agent has no production access. | Prepare a plan and simulate with synthetic data in staging. After the Billing Owner approves the implementation plan, the Engineering Owner authorises implementation and staging verification. The agent has no production permissions. |
| **Readiness evidence** | Independent link and site build checks pass. Confirm the previous page can be restored. | Independent end-to-end and accessibility checks pass. Staging shows one submission per user action. Verify monitoring and flag rollback. | Independent checks compare staging calculations with expected invoices. The billing owner reviews the results, affected accounts, and correction plan. |
| **Outcome evidence** | The docs owner verifies the published links reach the intended setup pages. | After seven full days at full rollout, the product owner compares the rate of journeys with a duplicate per 1,000 eligible journeys and the completion rate with their baselines. | The billing owner reviews the first affected billing cycle against approved charges and records discrepancies and corrections. |
| **Approval and escalation** | The pipeline publishes automatically when checks pass and standing conditions hold. Escalate if setup instructions need changing. | A qualified human reviews the evidence before automatic deployment with the flag off. The named release approver authorises deployment and flag enablement for the initial cohort. Any expansion requires separate approval. Escalate failed or ambiguous results. | The Billing Owner approves the implementation plan before implementation. After evidence review and approval, the pipeline deploys the inactive rule. A named human operator activates it after separate approval. Escalate any discrepancy. |
| **Reassessment** | Revisit if more pages or product behaviour are affected. | Revisit if downstream systems or additional user groups are affected. | Revisit if affected accounts, effective dates, expected charges, or correction options change. |
| **Decision record** | Link the published version and link checks. Accept when the owner verifies the destinations. | Link the tested artifact, approvals and rollout observations. Keep open pending evidence. If the target or guardrail is missed, record the decision and follow-up. | Link the rule version, approvals and activation log. Keep open until the owner reconciles the affected invoices and records the outcome decision. |
