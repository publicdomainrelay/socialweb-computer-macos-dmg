# Signing keys

How the six secrets of the environment `apple` are made: once, on a Mac. Done this way on 2026-12-26.

This repository, its workflow logs and its artifacts are public. No secret, key ID, issuer ID, account, local path or screenshot goes
into a file, an issue or a log here. A signed app does show its signer's name and team ID to everyone: that is what a Developer ID is.

```mermaid
flowchart LR
  M[your Mac:<br/>private folder]:::entry -- gh secret set,<br/>by stdin --> G[GitHub environment apple,<br/>branch main only]:::store
  G --> P[job pack: sign, notarize]:::success
  M -- public key --> A[app.json]:::store
  classDef entry fill:#1f6feb,color:#fff,stroke:#1f6feb
  classDef store fill:#8250df,color:#fff,stroke:#8250df
  classDef success fill:#1a7f37,color:#fff,stroke:#1a7f37
```

| Secret | File | From |
|---|---|---|
| `APPLE_CERT_P12_BASE64` | `p12-base64` | the Developer ID Application certificate and its key, step 2 |
| `APPLE_CERT_PASSWORD` | `p12-password` | random, step 1 |
| `APPLE_API_KEY_P8` | `notary.p8` | App Store Connect, step 3 |
| `APPLE_API_KEY_ID` | `key-id` | the same page |
| `APPLE_API_ISSUER_ID` | `issuer-id` | the same page |
| `SPARKLE_ED_PRIVATE_KEY` | `update-key` | Sparkle's `generate_keys`, step 4 |

Needed: the Account Holder of a paid Apple developer team; Xcode; `gh`, signed in as an admin of this repository. One Terminal (zsh) for
all steps, one block at a time; go on only when it did what the text says.

## 1. A private folder

```sh
umask 077
D=$(mktemp -d "$HOME/apple-values.XXXXXX") &&
  openssl rand -hex 24 | tr -d '\n' > "$D/p12-password" &&
  /usr/bin/openssl req -new -newkey rsa:2048 -nodes -keyout "$D/dev-id.key" -out "$D/dev-id.csr" -subj "/CN=socialweb.computer/C=US" &&
  open -R "$D/dev-id.csr"
```

Finder shows `dev-id.csr` for the upload in step 2. Only this file leaves the folder; it is not secret.

## 2. The certificate

[developer.apple.com > Certificates](https://developer.apple.com/account/resources/certificates/list) > **+** > **Developer ID Application** >
G2 Sub-CA > upload `dev-id.csr` > Download. Then:

```sh
[ -d "$D" ] && cd "$D" &&
  /usr/bin/openssl x509 -inform der -in ~/Downloads/developerID_application.cer -out dev-id.pem &&
  curl -fsS -o g2.cer https://www.apple.com/certificateauthority/DeveloperIDG2CA.cer &&
  /usr/bin/openssl x509 -inform der -in g2.cer -out g2.pem &&
  [ "$(/usr/bin/openssl x509 -in dev-id.pem -noout -pubkey)" = "$(/usr/bin/openssl pkey -in dev-id.key -pubout)" ] &&
  /usr/bin/openssl pkcs12 -export -inkey dev-id.key -in dev-id.pem -certfile g2.pem -passout file:p12-password -out DeveloperID.p12 &&
  base64 -i DeveloperID.p12 -o p12-base64 && echo "certificate ok"
```

Right: `certificate ok`. Without it the block stopped: most likely the certificate is not of this key.

Apple limits how many a team can have. To use one that exists: on the Mac with its key, export it from Keychain Access as
`DeveloperID.p12` into the folder, with the password in `p12-password`, then only:

```sh
base64 -i "$D/DeveloperID.p12" -o "$D/p12-base64"
```

## 3. The notary key

[App Store Connect > Integrations](https://appstoreconnect.apple.com/access/integrations/api) > **Team Keys** > **+**, access **Developer**.
The first time, the page asks you to request access and to accept Apple's terms. Apple gives the file once: keep the original.
Two blocks ask for an ID and do not show it: paste it from the page, then Return.

```sh
read -rs "V?Key ID: " && print -rn -- "${V//[[:space:]]/}" > "$D/key-id"; unset V
```

```sh
read -rs "V?Issuer ID: " && print -rn -- "${V//[[:space:]]/}" > "$D/issuer-id"; unset V
```

```sh
cp ~/Downloads/"AuthKey_$(cat "$D/key-id").p8" "$D/notary.p8" &&
  xcrun notarytool history --key "$D/notary.p8" --key-id "$(cat "$D/key-id")" --issuer "$(cat "$D/issuer-id")"
```

Right: `No submission history`, or a list.

## 4. The update key

It signs the app's updates. The login keychain keeps it.

```sh
[ -d "$D" ] && cd "$D" && Z=Sparkle-for-Swift-Package-Manager.zip &&
  curl -fsSLO https://github.com/sparkle-project/Sparkle/releases/download/2.10.1/$Z &&
  echo "4c2e48a3e50ebcc2c88a58a4c7264a1a99c3c31857ce754357afb9cdb323022a  $Z" | shasum -a 256 -c - &&
  unzip -q -o -j $Z bin/generate_keys &&
  ./generate_keys --account socialweb.computer > /dev/null &&
  ./generate_keys --account socialweb.computer -x update-key &&
  ./generate_keys --account socialweb.computer -p
```

The last line is the public key: it goes into `updates.publicKey` of `app.json`. A second time in the same folder the block stops
before it, because `update-key` exists: run only that last command.

## 5. Into GitHub

```sh
R=publicdomainrelay/socialweb-computer-macos-dmg
put() { [ -s "$D/$2" ] && gh secret set "$1" --env apple -R $R < "$D/$2" || echo "NOT SET: $1"; }
put APPLE_CERT_P12_BASE64 p12-base64
put APPLE_CERT_PASSWORD p12-password
put APPLE_API_KEY_P8 notary.p8
put APPLE_API_KEY_ID key-id
put APPLE_API_ISSUER_ID issuer-id
put SPARKLE_ED_PRIVATE_KEY update-key
gh secret list --env apple -R $R
```

Right: six names, no `NOT SET`. Then run the workflow as in the [README](README.md).

## 6. After the first green signed run

Put `DeveloperID.p12` with its password and the original `AuthKey_*.p8` into a password manager: GitHub never gives a secret back. Then
delete the folder and the `.p8` in Downloads, and empty the clipboard: `pbcopy < /dev/null`.

A key that leaked: revoke the certificate or the notary key on the page that made it; plan 0115 of
socialweb-computer-kcp, "The way back", says what follows.
