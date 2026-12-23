# Agent Instructions

ValGuide is an open-source, public repository. Treat every committed file,
comment, screenshot, log excerpt, fixture, and generated artifact as visible to
contributors and downstream users.

## Public Boundaries

- Do not commit real secrets, access tokens, passwords, private keys, customer
  data, provider account identifiers, private deployment state, or local
  operator notes.
- Keep private operational material outside this repository. Use committed
  `*.example` files, documented environment variable names, and placeholders
  instead of real values.
- Do not add generated local config such as `wrangler.generated.jsonc`,
  `.env-merged/`, `.wrangler/`, Terraform state, local database dumps, or
  absolute paths from a private machine.
- Scrub screenshots and logs before committing them. Remove tokens, cookies,
  private URLs, personal email addresses, internal IDs, and local file paths.
- Public docs should explain reproducible contributor workflows without
  depending on private operator scripts or private infrastructure access.

## Conduct

Write and review as if speaking to a public contributor. Keep comments,
documentation, examples, and review notes respectful, inclusive, and focused on
the technical work. Do not add discriminatory, harassing, or needlessly personal
content.

## Checks

Run the relevant checks before handing work back:

```bash
pnpm secrets:check
pnpm lint:error
pnpm type-check
pnpm test
```

For narrow changes, use the closest package or target-specific check when the
full suite is not practical. The secret scan is intentionally cheap and should
run before commits and pull requests.

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.
