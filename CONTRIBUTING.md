# Contributing

Thank you for contributing to our DFIR, telecom forensics, and security automation projects!

## Guidelines
1. **Keep changes focused:** One logical fix or feature per pull request.
2. **Evidence & tests:** Include unit tests and sanitized sample fixtures whenever changing parsers, detection rules, or forensic logic. Never commit real CDR/IPDR data, personal information, credentials, or case evidence.
3. **Preserve integrity:** Follow chain-of-custody and deterministic hashing practices where artifacts or reports are handled.
4. **Branch & commit style:** Create a descriptive branch (`fix/...`, `feat/...`, `docs/...`) and write concise commit messages explaining *why* the change matters.

## Before Opening a PR
- Verify all relevant tests and linters pass locally.
- Update documentation if CLI flags, config keys, or output schemas change.
- Link the related issue number in the PR description.
