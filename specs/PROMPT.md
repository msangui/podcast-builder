ralph "You are setting up a greenfield repo.

Input: @PROMPT.md contains the full product prompt.

Task:
1) Produce the following markdown files in the repo root:
- SPEC.md
- ACCEPTANCE_CRITERIA.md
- ARCHITECTURE.md
- TASKS.md
- DEV_GUIDE.md
- AGENTS.md
- DECISIONS.md
- RISKS.md

2) The files must be consistent with each other and with PROMPT.md.
3) TASKS.md must be an ordered checklist of small, verifiable tasks. Each task must include the exact command(s) to run to validate it (tests/build/lint/etc), even if placeholders at first.
4) DEV_GUIDE.md must include a complete “from zero to running” path.
5) Add a short README.md that links to the docs above.

Rules:
- If something is missing from PROMPT.md, write it as an explicit assumption in SPEC.md and add it to an 'Open Questions' section.
- Do not implement any application code yet. Only documentation files.
- Make at least one meaningful file change per iteration.

Completion promise:
<promise>DOCS_READY</promise>" \
  --tasks \
  --completion-promise "DOCS_READY" \
  --max-iterations 20
