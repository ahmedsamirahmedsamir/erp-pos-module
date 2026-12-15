# Contributing to ERP Point of Sale

Fork the repository and create a topic branch from `main`. Collaborators can use a branch in this repository. For a substantial change, [open an issue](https://github.com/ahmedsamirahmedsamir/erp-pos-module/issues/new/choose) to agree on the scope and the expected result first.

## Help a reviewer reproduce the change

Which terminal, shift or receipt action is affected? Give the reviewer a concrete example.

- A test basket, discount, simulated payment method and expected total without payment data.
- Explain the result before and after the change. Add a regression test for a bug fix when practical.
- Use fictional records. Remove secrets, private URLs and identifying details from examples and screenshots.

## Local verification

Run `npm ci` to install the locked packages, including the pinned [Shared revision](https://github.com/ahmedsamirahmedsamir/erp-shared-module/tree/98ea78cb3d9cbad74aafc0f977f2ca649107f459). Keep installed packages and generated bundles out of the diff.

Run `npm run type-check` and `npm run build`. With Go 1.24 or later, run `go test ./...` and `bash build.sh` on a platform with Go plugin support. Build the loader and all plugins with the same Go toolchain and matching shared dependency versions. The exported `Handler` factory returns a concrete plugin pointer. Loaders that assert the former SDK factory type must adapt.

Review the [MIT license](LICENSE) and preserve existing attribution.

## Review and merge

Open a focused pull request against `main`. Use a title that will make sense in the commit history. Link the issue, explain the trade-offs and include the checks you ran, their results and any gaps.

- A [code owner](.github/CODEOWNERS) reviews the change. A new change to the diff dismisses stale approvals.
- Resolve review conversations before merging. If an administrator is the only eligible reviewer and wrote the change, they can use the review exception on the pull request and record the reason there.
- Squash the pull request into one commit. GitHub removes the merged branch in this repository. Direct pushes, force pushes and deletion of the default branch are blocked.
- Treat `v*` and `release/*` tags as permanent. Publish a new version to correct a release.

See [Support](SUPPORT.md) for questions, the [code of conduct](CODE_OF_CONDUCT.md) for participation standards and the [security policy](SECURITY.md) for confidential reports.
