# PACE Agent Delegation Plan

## Purpose

An **Agent Delegation Plan** is the human-approved record of what an agent may do independently on a work item, what evidence it must produce, and when it needs approval. The Engineering Owner or another authorised human sets those boundaries based on risk, reversibility, and what the agent has demonstrated it can handle. The Outcome Owner defines success and accepts the observed outcome.

Story points estimate relative effort. An Agent Delegation Plan defines delegated authority and review requirements. Even a quick change can require explicit approval when the consequences are significant.

Use one delegation plan per work item. Before execution, record the authoriser and, where standing authorisation applies, its policy reference. Pause the affected action when it exceeds the delegation plan, its risk changes, or required evidence is missing or contradictory. Recheck affected evidence and renew approval where required.

Use the [risk tiers](../guides/METHODOLOGY.md#risk-based-autonomy-instead-of-blanket-approvals) to select a default delegation profile and record why it fits the action.

## Copyable template

| Field | Fill in for this work item |
| --- | --- |
| **Outcome and owner** | What should change, how will we recognise success, and who is accountable for accepting it? |
| **Risk and reversibility** | Which tier applies and why? Who or what could be affected? How would we undo or contain an unwanted effect? |
| **Delegated authority** | Who authorises the delegation plan, and which standing policy applies, if any? What may the agent decide or do independently? Specify the scope, environments, resources and limits. |
| **Readiness evidence** | What independent checks and records are needed before proceeding, and who or what verifies them? |
| **Outcome evidence** | What will the Outcome Owner observe after release or completion, and over what window, before accepting the outcome? |
| **Approval and escalation** | Which actions require human approval, who gives it, and when must the agent stop and escalate? Record approvals against the action, version and environment covered. |
| **Reassessment** | What changes or signals trigger reassessment? Who may revise and re-authorise the delegation plan before work continues? |

## Worked examples

| Field | Public documentation edit | Customer-facing workflow change | Irreversible billing-rule change |
| --- | --- | --- | --- |
| **Outcome and owner** | Fix broken setup links. Docs owner. | Reduce duplicate submissions with a confirmation step. Product owner. | Apply an approved billing rule to future invoices. Billing owner. |
| **Risk and reversibility** | **Low.** Limited to one page. Revert the commit. | **High.** Users may abandon or repeat submissions. Disable the feature flag. | **Critical.** Incorrect invoices affect customers. Issued invoices may require credits and reconciliation. |
| **Delegated authority** | Edit and publish the specified page under the Engineering Owner’s standing docs policy. | The Engineering Owner authorises implementation behind a flag and staging tests. Keep the production flag off. | Prepare a plan and simulate with synthetic data in staging. After the Billing Owner approves the implementation plan, the Engineering Owner authorises implementation and staging verification. A named human operator executes the production rollout after approval. |
| **Readiness evidence** | Independent automated link and site build checks pass. | Independent end-to-end and accessibility checks pass. Staging shows one submission per user action. | Independent checks compare staging calculations with expected invoices. The billing owner reviews the results, affected accounts, and correction plan. |
| **Outcome evidence** | The docs owner verifies the published links reach the intended setup pages. | After the agreed observation window, the product owner compares the rate of journeys with a duplicate per 1,000 eligible journeys and the completion rate with their baselines. | The billing owner reviews the first affected billing cycle against approved charges and records discrepancies and corrections. |
| **Approval and escalation** | Publish independently if checks pass and changes stay in scope. Escalate if setup instructions need changing. | A qualified human reviews the evidence. The named release approver authorises enabling the production flag. Escalate failed or ambiguous results. | The Billing Owner approves the implementation plan before work proceeds and separately approves the production action after reviewing evidence. Escalate any discrepancy. |
| **Reassessment** | Revisit if more pages or product behaviour are affected. | Revisit if downstream systems or additional user groups are affected. | Revisit if affected accounts, effective dates, expected charges, or correction options change. |
