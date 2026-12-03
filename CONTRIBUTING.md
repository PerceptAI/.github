# Contributing

Rules for every contributor, human or agent.

## Must

1. **One feature per pull request (PR).** A PR does one thing and is squash-merged into one commit on `main`.
   Docs changes go in their own PR.
2. **Naming.**
   - Branch: `<type>/<short-kebab-desc>`, e.g. `fix/null-token-crash`. Types: feat, fix, docs, refactor, test, chore.
   - PR title (= the squash commit): `<type>(<scope>): <imperative summary>`, max 72 characters, no period,
     e.g. `fix(auth): reject expired tokens`.
   - Feature taken from a paper or another project: scope = `<object>-<source>` (what we add, then where it
     comes from). Put the reference (arXiv id or URL) in the PR body. No parentheses in branch names.
3. **Use the PR template:** Why / What / Test / Risk, max 25 lines, no recap of the diff.
4. **CI passes before merge.** Run locally what the workflows in `.github/workflows/` run before you push.
   `main` is protected: no direct push, merge only through a PR with green CI.
5. **Live test before merge.** The **Test:** line names a real run of the product path, not only fakes or mocks.

## Should

1. **Keep a PR under ~400 changed lines.** Bigger work = stacked PRs (each branch based on the one below).
   Before deleting a lower branch, retarget the PR above it to `main`.
2. **Respect repo roles.** Each repo's README says what it owns. Never import another service's code: use only
   its published outputs or its API.
3. **New behavior comes with a test.** Tests use real inputs, never inputs planted to pass.
4. **Rebase on `main` before merge; delete the branch after.**
5. **No secrets in git.** Keys and tokens go in the secret store, never in code, config files or logs.
6. **No unexplained numbers.** A threshold or size is derived from data, or is a named config value with a
   comment saying where it comes from.
