# Project Constitution

## Principles
1. **Specification first**: Define behavior and acceptance criteria before implementation.
2. **Small, reviewable increments**: Prefer small slices with clear traceability from spec to tasks.
3. **Minimalism by default**: Keep the repository clean; add only what is required for the current phase.
4. **Security-oriented design**: Authentication decisions must prioritize safety and least privilege.
5. **Testability and verifiability**: Every feature should define validation criteria before coding.

## Delivery Workflow
1. Draft or refine spec in `specs/<id>-<name>/spec.md`.
2. Produce plan in `specs/<id>-<name>/plan.md`.
3. Decompose work in `specs/<id>-<name>/tasks.md`.
4. Implement only after tasks are approved.

## Guardrails (Current Phase)
- No application code yet.
- No Docker, CI, migration, proto, or infrastructure artifacts yet.
- Keep files focused on SDD artifacts and repository hygiene.
