# Contributing to ERP Point of Sale

Fork the repository and create a topic branch from `main`. Collaborators can use a branch in this repository. For a substantial change, [open an issue](https://github.com/ahmedsamirahmedsamir/erp-pos-module/issues/new/choose) to agree on the scope and the expected result first.

## Help a reviewer reproduce the change

Which terminal, shift or receipt action is affected? Give the reviewer a concrete example.

- A test basket, discount, simulated payment method and expected total without payment data.
- Explain the result before and after the change. Add a regression test for a bug fix when practical.
- Use fictional records. Remove secrets, private URLs and identifying details from examples and screenshots.

## Local verification

The UI depends on `@erp-modules/shared` at `../shared`. Check out [erp-shared-module](https://github.com/ahmedsamirahmedsamir/erp-shared-module) under that sibling name and build it before installing the UI dependencies. Keep installed packages and generated bundles out of the diff.

For the UI, run `npm run type-check` and `npm run build`. For Go changes, run `go test ./...` from the module root with the required ERP dependencies available.

Review the [MIT license](LICENSE) and preserve existing attribution.

## Review and merge

Open a focused pull request against `main`. Use a title that will make sense in the commit history. Link the issue, explain the trade-offs and include the checks you ran, their results and any gaps.

- A [code owner](.github/CODEOWNERS) reviews the change. A new change to the diff dismisses stale approvals.
- Resolve review conversations before merging. If an administrator is the only eligible reviewer and wrote the change, they can use the review exception on the pull request and record the reason there.
- Squash the pull request into one commit. GitHub removes the merged branch in this repository. Direct pushes, force pushes and deletion of the default branch are blocked.
- Treat `v*` and `release/*` tags as permanent. Publish a new version to correct a release.

See [Support](SUPPORT.md) for questions, the [code of conduct](CODE_OF_CONDUCT.md) for participation standards and the [security policy](SECURITY.md) for confidential reports.
