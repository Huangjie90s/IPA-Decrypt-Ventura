# Data and privacy

[English](PRIVACY.md) · [简体中文](../PRIVACY.md)

## Local storage

| Platform | Default location |
| --- | --- |
| iOS | Application sandbox |
| macOS | `~/Library/Application Support/IPADecryptMac` |

Local data can include account sessions, passwords the user chooses to save, FairPlay credentials, processing records, downloaded files, and extraction material. Exports are written to the location the user selects.

Saving passwords is optional. Session recovery uses the corresponding account's saved password. SSH passwords are used for the current operation and are not written to disk. Viewing or copying credentials is initiated by the user.

Private files use atomic writes and platform file-protection options. Mac private directories use `0700` and private files use `0600`. Saved passwords use local JSON storage **without application-level encryption**; other programs running as the same user may be able to access those files.

Account labels organize records. License verification determines whether credentials match.

## Decrypted IPA redaction

An IPA downloaded from the App Store can contain purchaser metadata. When exporting a decrypted IPA, you can create a redacted copy that removes `SC_Info` from the app and every nested extension or framework, and clears Apple ID, account-name, purchaser, and downloader fields from `iTunesMetadata.plist`. The default export and original IPA remain unchanged.

`iTunesMetadata.plist` is package-level metadata and is not required at runtime. After FairPlay decryption, `SC_Info` is not used by a re-signed app. The separate `_MASReceipt` receipt is retained. Output IPAs still require signing for the target device.

## Local-network sharing

When web sharing is enabled, anyone who has the URL and can reach the service over the network can download the selected IPA. Stop the service when finished. Access controls and link expiration need further work.

## Reports

Provide app and OS versions, diagnostic stage codes, and redacted reproduction steps. Do not publish passwords, verification codes, cookies, session tokens, real credentials, signing material, or device dumps.
