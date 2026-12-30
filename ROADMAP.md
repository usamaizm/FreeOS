# FreeOS Roadmap

FreeOS aims to be a no-cost-to-obtain, commercially practical operating-system project. Its MIT license applies to this repository's original project code, not automatically to third-party components.

**Current stage:** Stage 0. No stage below is complete, and no bootable image exists yet.

## Stage 0 — Define the product
- [ ] Choose the initial product model: distribution based on an upstream kernel or independent OS.
- [ ] Select the first reference target and installation environment.
- [ ] Define what “free” means for users: download price, redistribution, support, and optional paid services.
- [ ] Establish a third-party component and proprietary-driver policy.

## Stage 1 — Bootable prototype
- [ ] Build a minimal image for one reference architecture.
- [ ] Boot it in an emulator and document the exact procedure.
- [ ] Establish package, update, and recovery strategy.
- [ ] Publish component inventory and license notices.

## Stage 2 — Practical base system
- [ ] Implement installer, user accounts, networking, storage, and service management.
- [ ] Add reproducible build and automated smoke tests.
- [ ] Define supported hardware based on actual tests.
- [ ] Make optional proprietary components clearly separated and installable only under valid redistribution terms.

## Stage 3 — Hardware and user experience
- [ ] Expand support on the initial reference architecture (chosen in Stage 0) before adding further architectures.
- [ ] Evaluate the remaining candidate architectures (x86-64, ARM/AArch64, RISC-V) using explicit hardware targets.
- [ ] Integrate graphics, audio, wireless, and peripheral drivers.
- [ ] Add accessibility, localization, and desktop experience.

## Stage 4 — Release readiness
- [ ] Signed images and reproducible build records.
- [ ] Security update process and vulnerability disclosure policy.
- [ ] Upgrade, rollback, backup, and recovery tests.
- [ ] Publish support lifecycle and release criteria.

## Picking up work

Stage 0 items are founding decisions for the project owner; they are not claimable, and no contribution should presuppose their outcome (for example, by assuming a particular first architecture or kernel). Work that is claimable now, without prejudging those decisions:

- Evidence briefs that inform a Stage 0 decision without making it: candidate reference targets/emulators, upstream-kernel options, and their licensing and maintenance implications, with sources.
- A third-party license-inventory template (component, license, redistribution terms, notices) ready for the first image's bill of materials.
- Documentation consistency, link checks, and status-honesty fixes across README, ARCHITECTURE, and this roadmap.
- Research notes on reproducible builds, image signing, and smoke-test approaches, labeled as proposals until adopted.

Claim a task by opening an issue or pull request describing the slice; keep proposals clearly distinguished from decided direction.

## Release rule

No bootability, compatibility, security, or performance claim is complete without reproducible evidence. Proprietary components must never be redistributed unless their terms expressly permit it.
