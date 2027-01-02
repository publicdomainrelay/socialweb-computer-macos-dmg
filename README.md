# socialweb-computer-macos-dmg

Builds the `.dmg` of the [socialweb.computer](https://socialweb.computer/) Provider app for macOS 15 or later on Apple Silicon.

```sh
gh workflow run dmg.yml -R publicdomainrelay/socialweb-computer-macos-dmg -f version=v0.0.16
```

`version` is the release that channel `stable` points to.

Red after 15 min with "The job was not acquired by Runner": GitHub had no Mac free. Ask again:

```sh
gh run rerun <run id> -R publicdomainrelay/socialweb-computer-macos-dmg --failed
```

| Job | What | Secrets |
|---|---|---|
| `build` | fetches the published binary, builds QEMU and the app, hands over one tar and its sha256 | none |
| `pack` | on a fresh VM, `main` only: compares the sha256, signs, makes the `.dmg`, notarizes, staples | environment `apple` |

`start-test.yml`, started by our CI for every release: the published Mac and Windows binaries start, twice, and stop. No secret. The script is `scripts/start-test.py`
of the commit it tries.

| Apple values in `apple` | Result |
|---|---|
| none | `socialweb-computer-provider-<version>-adhoc-test.tar`: a test file, not for users |
| all five | `socialweb-computer-provider-<version>.tar`: signed, notarized, stapled |
| one to four | `pack` stops |

Make the environment `apple`, with `main` as its only branch, before the first run: GitHub makes a missing one with no rule.

```sh
R=publicdomainrelay/socialweb-computer-macos-dmg
echo '{"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}' |
  gh api -X PUT repos/$R/environments/apple --input -
gh api -X POST repos/$R/environments/apple/deployment-branch-policies -f name=main
```

The five: `APPLE_CERT_P12_BASE64`, `APPLE_CERT_PASSWORD`, `APPLE_API_KEY_P8`, `APPLE_API_KEY_ID`, `APPLE_API_ISSUER_ID`. How they are made: [SIGNING.md](SIGNING.md). The notary's log is
the artifact `notary.json`, also when Apple refuses.

The sixth, `SPARKLE_ED_PRIVATE_KEY`, signs the app's updates: with `updates.publicKey` in `app.json` the app has an updater and the
tar holds `appcast.xml`; `pack` then stops if the five are there and the sixth is not. An empty `publicKey`: no updater, no feed.

`app.json` names the update feed and pins the app's commit, whose `scripts/release-mac.sh` does the work and pins all it fetches, and Go. The actions are
`checkout` v7.0.1, `upload-artifact` v7.0.2 and `download-artifact` v8.0.2, by commit.

These files are copied from `deploy/macos-dmg/` of the socialweb-computer-kcp repository: do not edit them here.
