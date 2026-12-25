# PACE Methodology

PACE stands for **Purposeful Agentic Continuous Engineering**. Aniruddh Bhilvare is the founding author of the PACE Methodology.

## Founding publication · Version 1.0

- [The PACE Manifesto and six core values](MANIFESTO.md)
- [The Twelve Foundational Principles](PRINCIPLES.md)
- [Official PACE website](https://pacemanifesto.org)

## Methodology draft for review

Connect the project **Purpose** to measurable **Goals** and typed **Intents**. Use the [Intent Registry and types](guides/METHODOLOGY.md#intent-types) to organise work. Review progress weekly by default. The pipeline deploys passing builds from default-branch merges automatically to testing/UAT. The pipeline promotes the tested artifact automatically to production once all checks, readiness and approvals are confirmed. Humans perform critical actions.

## PACE lifecycle

![PACE lifecycle: Define, Execute, Verify, and Adapt, with human accountability at the centre](guides/images/PACE_Lifecycle_Simple.png)

- **Define intent.** Set the outcome, constraints, and agent permissions.
- **Plan and execute.** Coordinate ready work and act within delegated authority.
- **Verify and release.** Check the evidence, readiness and approvals. Return faulty candidates to Build and pause on conflicting evidence or changed risk.
- **Observe and adapt.** The Outcome Owner compares results with the Intent and decides whether to accept, keep observing or request follow-up.

[Read the full lifecycle in the methodology guide](guides/METHODOLOGY.md#the-pace-development-lifecycle).

## Risk-based autonomy

PACE uses readiness, dependencies, and priority to decide what starts next. Story points can estimate relative effort when a team uses them. They do not determine how much authority an agent receives. For agent-led work, use the Intent to define **Agent Scope**, the human-approved record of what an agent may do independently, what evidence it must produce, and when it needs approval. Grant autonomy based on demonstrated capability, risk and reversibility, then reassess it if the scope or risk changes. Use observed cycle time and throughput when a delivery forecast is needed.

[Use the Intent template and three worked examples](templates/INTENT.md).

## Methodology guides

- [PACE Guide](guides/PACE_GUIDE.md) gives practitioners a pilot workflow and a complete worked example, from intent and Agent Scope to release and outcome review.
- [Methodology scope and operating practices](guides/METHODOLOGY.md) covers Intent Types, team structure, Agile artifact mapping, four delegation risk tiers, and engineering metrics.
- [PACE lifecycle](guides/LIFECYCLE.md) covers the four activities, human review and approval points, and how PACE relates to Agile, DevOps, and AI-DLC.
- [PACE roles and decision rights](guides/ROLES.md) covers human and agent responsibilities, delegated authority, and accountability.

## Recommended citation for the founding publication

Aniruddh Bhilvare (2026). *The PACE Manifesto and Its Twelve Foundational Principles* (Version 1.0). Zenodo. [https://doi.org/10.5281/zenodo.25413252](https://doi.org/10.5281/zenodo.25413252)

## Contributing

See the [contribution guidelines](CONTRIBUTING.md), [authors and contributors](AUTHORS.md), and [changelog](CHANGELOG.md).

## Licence and attribution

The manifesto, principles and methodology documentation are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). When sharing or adapting these materials, credit Aniruddh Bhilvare and the PACE Methodology, link to the original work and licence, and indicate any changes.
