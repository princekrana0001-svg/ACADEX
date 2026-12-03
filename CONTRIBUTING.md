# Contributing to ACADEX

Thank you for your interest in ACADEX.

ACADEX is an early-stage academic analytics and student performance intelligence project. Contributions should prioritize correctness, clarity, privacy, accessibility, and maintainability.

## Before making changes

1. Check the README and relevant documents in docs/ and design/.
2. Search existing issues before opening a duplicate.
3. For substantial changes, open an issue to discuss the approach first.
4. Keep proposed changes focused and explain the problem they solve.

## Development principles

- Keep the interface consistent with the ACADEX design system.
- Use clear names and small, maintainable modules.
- Validate inputs at system boundaries.
- Do not commit secrets, private student data, or licensed datasets.
- Label synthetic/demo data clearly.
- Avoid presenting unvalidated model output as an established fact.
- Add tests for new behavior when implementation begins.
- Document changes to APIs, data schemas, and model assumptions.

## Suggested commit messages

Use short, descriptive messages, for example:

- docs: clarify dataset selection criteria
- feat: add student directory filters
- fix: handle invalid attendance values
- test: add prediction schema tests
- refactor: separate preprocessing pipeline

## Pull requests

A pull request should include:

- A concise summary of the change.
- The reason for the change.
- Screenshots for user-interface changes.
- Tests or validation performed.
- Any relevant limitations or follow-up work.

Do not include real student records or personal information in screenshots.

## Reporting security concerns

Do not publish credentials, private records, or exploitable vulnerabilities in public issues. Share sensitive security concerns privately with the repository owner.