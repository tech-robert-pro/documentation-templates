# Documentation Templates

> Fill-in skeletons for hardware user manuals, plus the SOPs that
> governed their adoption and enforcement in production — the system
> behind 900+ manuals and a ~40% measured reduction in hands-on
> production time.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Format](https://img.shields.io/badge/format-markdown%20templates-blue)

---

## Overview

This is the artifact layer of a three-part system: the
[conventions](https://github.com/tech-robert-pro/hardware-manual-samples)
(the rules and their reasoning), the templates in this repository (the
fill-in skeletons that mechanically apply those rules), and the SOPs
(the adoption, review, and release processes that kept the system
enforced across 100+ deliverables a year, solo-authored and
team-adopted).

The production templates these derive from were Adobe InDesign files
built against the employer's house design — commissioned work not
published here. These markdown skeletons are the clean-room analogue:
same structural decisions, original expression, usable by any team.
(See [notes/production-context.md](notes/production-context.md).)

**At a glance:**

| Attribute | Detail |
| :--- | :--- |
| **Role** | Sole author, adopter trainer, and enforcement reviewer |
| **Duration** | 9 years of continuous production use |
| **Scope** | 5 template families + 3 SOPs + production context |
| **Claim it backs** | ~40% hands-on production time reduction, avg. across 4 measured lines |
| **Status** | Complete — clean-room codification of a production system |

---

## What's Inside

```
/
├── README.md
├── markdown-templates/
│   ├── quick-start.md             # Identification → assembly → connection → first power-on
│   ├── safety-section.md          # Tier classification, quantified threshold rules
│   ├── specifications-table.md   # Fixed grouping order, cell rules
│   ├── troubleshooting.md         # Symptom-first branching, keyed-behavior unlocks
│   └── figure-standards.md        # Style matrix, callout system, earn-your-space check
├── sops/
│   ├── template-adoption-guide.md  # How writers adopt the system — reasoning before rules
│   ├── style-consistency-checklist.md  # The pre-release review gate
│   └── release-workflow.md        # Draft → published, retirement, failure modes as steps
└── notes/
    └── production-context.md      # Why the InDesign originals aren't published here
```

---

## The five template families

| Template | Applies conventions from |
|---|---|
| [quick-start.md](markdown-templates/quick-start.md) | identification-before-assembly; one action per step; inline cautions |
| [safety-section.md](markdown-templates/safety-section.md) | quantified thresholds; stop-use triggers |
| [specifications-table.md](markdown-templates/specifications-table.md) | units with values; footnotes over parentheses |
| [troubleshooting.md](markdown-templates/troubleshooting.md) | symptom-first branching; cheapest intervention first |
| [figure-standards.md](markdown-templates/figure-standards.md) | one reserved accent; earn-your-space |

Conventions and rationale live in
[hardware-manual-samples](https://github.com/tech-robert-pro/hardware-manual-samples),
not duplicated here — each skeleton cites its source convention so a
writer can go from rule to reasoning.

---

## Usage

Instantiate a template by copying the skeleton, filling the bracketed
fields, and deleting the instructional comment blocks. The templates
assume the conventions have been read first — the adoption guide
(`sops/template-adoption-guide.md`) describes the on-ramp in the order
a new writer actually hits it.

Team adoption: the SOPs were written for exactly that case —
[template-adoption-guide.md](sops/template-adoption-guide.md) first,
then the [style-consistency-checklist.md](sops/style-consistency-checklist.md)
as the review gate, with [release-workflow.md](sops/release-workflow.md)
closing the loop from final draft to live.

---

## Background

Before this system existed, documentation was produced ad hoc: every
manual a fresh start, layouts drifting, terminology inconsistent,
warning formatting varying by author and year. The constraint was one
writer, 100+ deliverables a year, no design or engineering support —
whatever was built had to be maintainable by one person and adoptable
by others without hand-holding.

Templates solved the consistency half; the
[terminology glossaries](https://github.com/tech-robert-pro/terminology-management)
solved the vocabulary half; together, measured as production time, the
combination cut hands-on effort ~40% on average across four measured
product lines.

---

## Notes & Limitations

**Clean-room, not reproduction.** The production InDesign templates
aren't published (see [notes/production-context.md](notes/production-context.md)).
What's here expresses the same structural decisions in original form.

**Markdown, not InDesign.** Print production had affordances (master
pages, paragraph styles) that markdown skeletons approximate with
comment blocks and fixed ordering. For teams needing print-grade
output, the conventions files suffice to rebuild InDesign equivalents.

**Single-domain calibration.** Safety thresholds and table groupings
reflect display-type hardware; other domains need their own
calibration pass.

---

## Related Projects

- [Portfolio and case study](https://tech-robert-pro.github.io)
- [Hardware manual conventions](https://github.com/tech-robert-pro/hardware-manual-samples)
- [Terminology management](https://github.com/tech-robert-pro/terminology-management)
- [Documentation wiki](https://github.com/tech-robert-pro/wiki-project)
- [LLM automation tools](https://github.com/tech-robert-pro/llm-tool-examples)

---

## License

© 2026 Robert. All rights reserved.

Shared for portfolio and reference purposes. Template structure and SOP
documentation are my original work. Not licensed for redistribution or
commercial use.

---

<!--
MAINTENANCE
Last reviewed: December 2026
Review cadence: When production conventions change
Contact: tech.robert@protonmail.com
-->
