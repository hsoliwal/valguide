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

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->
