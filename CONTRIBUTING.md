# Contributing to UZIO

Thanks for your interest in contributing to UZIO repositories.

## Workflow

1. **Open an issue first** for anything beyond a trivial fix — describe the problem, the use case, and the expected outcome.
2. **Fork** the repository and create a branch from `main`:

   ```bash
   git checkout -b fix/short-description
   ```

3. **Make focused changes.** Keep each pull request small, scoped, and easy to review.
4. **Commit** in small, logical units. Use concise, imperative messages, for example:

   ```text
   fix: handle empty response from upstream API
   docs: clarify local setup steps
   ```

5. **Open a pull request** using the repository's pull request template. Link related issues, explain what changed, and describe how you verified it.

## Code review

- Keep discussions technical and respectful — see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Address review comments or explain why an alternative approach is better.
- Rebase on `main` when needed; do not force-push shared branches.

## Secrets

- **Never** commit API keys, access tokens, passwords, private keys, `.env` files, or any other sensitive data — not in code, issues, pull requests, discussions, or screenshots.
- Use environment variables or a local, git-ignored `.env` file for configuration.
- If you accidentally publish a secret, revoke it immediately and notify us at [me@uzio.uz](mailto:me@uzio.uz).

## Licensing

By submitting a contribution, you agree that it will be licensed under the license of the repository you are contributing to.
