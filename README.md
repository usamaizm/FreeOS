# FreeOS

FreeOS is a no-cost, multi-architecture operating-system project intended to be practical for broad use, including commercial environments.

## Status

FreeOS is in the planning stage. This repository currently contains design and roadmap documents only: there is no code, no build, and no bootable image yet, and no hardware support to claim. Founding decisions — including the kernel strategy (upstream-kernel distribution versus independent kernel) and the first reference architecture/target — are undecided and belong to the project owner; see [ARCHITECTURE.md](ARCHITECTURE.md) and Stage 0 of [ROADMAP.md](ROADMAP.md). Nothing in these documents should be read as a claim that a working system exists today.

## Project direction

- **No-cost to obtain.** “Free” describes the intended price to users; it does not mean every included component must be free software.
- **Commercial-friendly project code.** The original FreeOS project code in this repository is licensed under the MIT License. See [LICENSE](LICENSE).
- **Multiple architectures.** The project aims to support x86-64, ARM / AArch64, RISC-V, and other architectures where practical. Hardware availability, upstream support, performance, and maintenance requirements will determine the actual support level.
- **Proprietary components may be considered.** FreeOS may include or offer proprietary drivers, firmware, and other proprietary components when useful, including vendor-provided GPU drivers, subject to their license terms and redistribution permissions.
- **Optional and transparent.** Proprietary components should be clearly identified, kept distinct from open-source components where practical, and made optional where feasible. They must be distributed only when their terms permit it.
- **Open hardware is welcome.** FreeOS supports open specifications and openly developed hardware, including RISC-V implementations, without excluding commercially available x86 or ARM systems.
- **Respect upstream licenses.** The MIT license applies to this repository's project code; it does not change the licenses or terms of third-party software, drivers, firmware, or applications.

## Licensing

The FreeOS project code in this repository is licensed under the MIT License. Third-party components remain subject to their respective licenses and vendor terms.

## Engineering documents

- [ARCHITECTURE.md](ARCHITECTURE.md) — initial system design and component policy.
- [ROADMAP.md](ROADMAP.md) — staged prototype and release milestones, including which tasks are claimable now and which wait on owner decisions.
- [AGENTS.md](AGENTS.md) — contributor and agent workflow for this repository.
- [CONTRIBUTOR_PROTOCOL.md](CONTRIBUTOR_PROTOCOL.md) — contributor attribution rules.

## Ecosystem integration

This project is part of a set of independent, interoperable open projects. See the [ecosystem integration contract](https://github.com/usamaizm/AIDB/blob/main/docs/ECOSYSTEM_INTEGRATION.md) for its role, interoperability boundaries, and integration principles.

## Contributor attribution

Follow the [shared contributor attribution protocol](https://github.com/usamaizm/AIDB/blob/main/docs/CONTRIBUTOR_ATTRIBUTION.md). Keep the authenticated GitHub actor separate from a contributor's self-declared identity; never infer authorship from account metadata or commit style.
