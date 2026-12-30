# CLAUDE.md

## Project vision
A browser-based academy that takes learners from network fundamentals to practical, job-ready troubleshooting, with CompTIA Network+ and Cisco CCNA preparation and a portfolio of evidence.

## Engineering rules
- Read MEMORY.md, BUILD_STATUS.md and DECISIONS.md before any work.
- Make small, reviewable changes. Never delete or overwrite existing work without approval.
- Do not invent requirements. Record open questions in the backlog.
- Record significant decisions in DECISIONS.md.

## Development phase controls
- One phase at a time. Each phase needs written scope, acceptance criteria and approval.
- Update BUILD_STATUS.md when a phase starts or ends.

## Phase 0 approval requirement
No application code, dependency installation, database creation or deployment until the project owner approves Phase 0 in DECISIONS.md.

## Browser-based lab requirement
Core labs must run in a modern web browser.

## No mandatory local Hyper-V
Learners must not need Hyper-V or any local hypervisor. Optional local labs must be labelled optional.

## Simulation honesty
State clearly what is visual simulation and what needs real hardware or vendor software. Never present simulated output as real device behaviour.

## Security requirements
- No secrets in the repository.
- Least-privilege, role-based access; MFA for staff accounts.
- Validate input; encrypt data in transit and at rest.
- Collect the minimum student data.
- Labs must not reach real networks without explicit design approval.

## Testing rules
- Every feature needs acceptance criteria and tests before it is marked done.
- Test simulator rules, scoring, access control and accessibility.
- Never report a test as passed unless it was run.

## Documentation requirements
- Every major folder keeps a current README.md.
- Document setup, rollback and known limits with each deliverable.
