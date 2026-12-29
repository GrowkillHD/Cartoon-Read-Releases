# Publishing a public APK release

The app source and signing material stay in the private `GrowkillHD/Cartoon-Read` repository. This repository receives only release APKs and public release notes.

## One-time setup

1. Create a GitHub fine-grained personal access token.
2. Give it access to **only** `GrowkillHD/Cartoon-Read`.
3. Grant **Contents: Read-only** permission.
4. In this public repository, open **Settings → Secrets and variables → Actions → New repository secret**.
5. Name the secret `SOURCE_REPO_TOKEN` and paste the token as its value.

Do not put the token in a file, workflow input, commit, or public issue.

## Publish a version

1. Confirm that the matching tag has a published release in the private source repository and that its APK assets are attached.
2. In this public repository, open **Actions → Publish Cartoon Read APKs → Run workflow**.
3. Enter the exact source release tag, such as `v1.1.0`.
4. Run the workflow and wait for it to finish.
5. Confirm that the public repository's **Releases** page contains the APK files and release notes.

The workflow downloads only `*.apk` assets from the selected private release. It does not copy source code, signing keys, or other private repository files.

## Notes

- The workflow creates a new public release with the same tag. Do not run it again for a tag that already exists in the public repository.
- The public repository's Actions settings must allow the workflow's `GITHUB_TOKEN` to create releases (repository Actions permissions / workflow permissions: read and write).
- Keep the source repository private. Never upload keystores, `keystore.properties`, passwords, or signing credentials here.
