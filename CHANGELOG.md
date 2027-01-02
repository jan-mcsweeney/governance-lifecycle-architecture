# Changelog

All notable changes to this project are recorded here.
Format follows Keep a Changelog; versioning follows Semantic Versioning.

## [0.2.1] — 2027-01-02

### Added
- `register/fr-cpc-1480-1.json`: Article 1480-1 of the Code de procédure civile as amended by décret n° 2026-741 du 6 août 2026, the form of the arbitral award and the safeguards attaching to digital form. Four gate criteria, three carrying NO-GO. A standing duty: integrity must be demonstrable for as long as the award may be relied on, which is the outer reach of enforcement rather than a retention period.
- `docs/france-arbitrage.md`: French-language presentation of the entry and of the reform of Book IV, recording that article 22 of the decree gives one instrument three commencements — keyed to the conclusion of the arbitration agreement, the constitution of the tribunal, and the rendering of the award — so that one proceeding may be governed by the old text for some provisions and the new text for others.

### Fixed
- `coe-ai-convention-16.json` was committed to the repository root rather than to `register/`, where 0.2.0 records it. The link from `docs/turquie.md` therefore did not resolve, and the entry sat outside the directory `scripts/check_register.py` reads, so it was neither reachable from the page nor validated. Moved into `register/`.

## [0.2.0] — 2026-12-31

### Added
- `register/coe-ai-convention-16.json`: Article 16 of the Council of Europe Framework Convention on Artificial Intelligence (CETS 225), the risk and impact  management framework. Five gate criteria, four carrying NO-GO. The entry records an obligation that binds nobody yet: the Convention is adopted and not in force, and the State assessed against it has not signed.
- `adopted, not in force` added to the `status` enumeration in `schema/obligation-entry.schema.json`. The enum was derived from EU regulations, where adoption and entry into force are days apart and automatic; under a multilateral treaty they are separate events and the gap can be permanent.
- `docs/turquie.md`: French-language presentation of the Convention entry and of Türkiye assessed against it, with a closing note on retention demonstrated past any schedule.
- A paragraph in both README editions naming the two jurisdiction pages, and a line naming the separate execution-layer repository.

### Changed
- The project is named: Cadre des obligations vérifiables / Verifiable Obligations Framework. Both README editions carry the name as their title, with the previous heading retained beneath it as the descriptor.
- `scripts/check_register.py`: the review-date requirement extended to entries carrying the new status value, which would otherwise have returned no finding.
- A register file without a `.json` extension renamed, so every entry in the directory is reached by the checker.

## [0.1.0] — 2026-12-29

### Added
- `docs/lifecycle.md`: the lifecycle architecture, standards mapping and an
  account of how the three layers meet.
- Governance lifecycle with the admissibility gate sited between decision
  support and execution, and feedback paths from assurance and audit to
  governance, controls and risk management.
- Framework-of-frameworks mapping: each lifecycle stage anchored to the
  external standards it draws on.
- Issue-scoring engine: five scored dimensions, derived priority tier,
  next action.
- JSON Schema for the input and output contracts.
- Worked example suite: five fictional scenarios spanning five failure modes
  and four outcome tiers, including an authorised-absence control case.
- Dependency-free conformance checker that re-derives every tier from the
  published rules.
- Obligation register: a jurisdiction-specific layer decomposing each obligation into gate criteria, controls, evidence       types and assurance activities, with its own schema and coverage checker.
- Register support for standing, conditional and anticipatory obligations, including dependencies and coverage findings.
- One illustrative worked register entry for post-quantum cryptographic migration, demonstrating how the architecture         represents an emerging         obligation whose governance consequences arise before the obligation fully crystallises.
- Added Preface: French-language context on the repository’s international scope and evaluation criteria.
- Refined and repositioned Preface.
- Political agreements and enacted regulations are separate - added FR lang. section
- `register/eu-ai-act-50-2.json`: EU AI Act Article 50(2), the marking obligation on providers of systems generating          synthetic content, carrying its own correction history and a contingent condition resolved on publication of the amending   regulation.
- `register/eu-ai-act-70-1-3.json`: EU AI Act Article 70(1) to (3), the duty on Member States to designate notifying and      market surveillance authorities, nominate a single point of contact, publish contact routes and resource those              authorities adequately. Four gate criteria carry NO-GO; the resourcing criterion is conditional because adequacy is a       fact about the bearer that the register cannot hold.
- `related_to`: a symmetric relation field recorded on both AI Act entries, linking provisions amended by the same            instrument. Distinguished from `depends_on`, which is directional. 
- `README.en.md`: English edition of the documentation.
- `docs/italia.md`: Italian-language presentation of the Italian jurisdiction layer — Law 132/2025, its implementing          decrees, the Article 70 register entry, and two worked assessments of one obligation with opposite outcomes. Published      illustrations rather than conformance examples, which remain fictional.
- `related_to` in `schema/obligation-entry.schema.json`, with the requirement that a symmetric relation be mirrored on the    entry it names.
- Windows guidance in Running the checks: `py` in place of `python3`, in both README editions. The published commands were    Unix-only and failed on the platform most readers use.

### Changed
- Register support extended to distinguish enacted, transitional and contingent obligations.
- Standards mapping refined to record legal status and distinguish voluntary from legally recognised standards.
- `README.md` is now the French edition; the English documentation moved to `README.en.md`, each linked from the first line   of the other.
- Worked example E rescored: governance relevance from Moderate to High, priority tier from 3 to 1. Fatigue-management        training is a safety-critical control under a primary duty, so the evidentiary floor does not apply and thin evidence is    recorded against the finding rather than suppressing it. Next action and rationale rewritten accordingly.
- Entry counts removed from the directory listing, and the reported findings figure removed from Running the checks, so       neither restates a number that changes when the register does.

### Fixed
- Start here linked to `register/eu-ai-act-50-2.json`, which was not in the public register.
- A coverage paragraph appeared twice, in The design choice that matters and in The obligation register; the first was        removed.
- The Preface stated that the repository was published principally in French while the documentation was in English.
- The Article 50(2) summary stated three of the four requirements the provision imposes: reliability was omitted, as were     the qualifying considerations for content type, cost of implementation and state of the art.

### Notes
- The rubric anchors are published as provisional and may change before v1.0.
  The tier rules and schema contracts are stable.
