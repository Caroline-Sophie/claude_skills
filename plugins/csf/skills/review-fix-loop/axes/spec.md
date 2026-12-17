# Spec axis

Does the diff implement what the spec asks for? Fetch the spec from the source in your prompt: an issue key through the issue tracker, a path by reading it, a PR number with `gh pr view <n> --json body`. Read it in full before walking the diff. Every finding quotes the spec line it rests on as its basis.

- **Missing**: a requirement the diff leaves out, or covers only in part. `hard`.
- **Wrong**: a requirement the diff implements differently from what the spec says. `hard`, with the failure scenario.
- **Scope creep**: behavior the diff adds that the spec did not ask for. Always `judgment`: whether it stays is the maintainer's call.
- **Ambiguous**: a requirement with two fair readings, where the diff picked one. `judgment`, naming both readings.

When the source cannot be fetched or states no requirements, report `NO SPEC` and the reason.
