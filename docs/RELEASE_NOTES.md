# IPA Decrypt · macOS 1.2.6 / iOS 1.1.5

This release adds optional Store-account redaction for decrypted IPA exports and fixes re-decryption when a previous output already exists.

## macOS 1.2.6 (build 18)

- Show an optional **Remove App Store account metadata** checkbox when exporting a decrypted IPA. It remains off by default.
- Create a separate redacted copy that removes every `SC_Info` directory and clears Apple ID, account-name, purchaser, and downloader fields from `iTunesMetadata.plist`.
- Preserve the original encrypted IPA, the default decrypted package, application/version metadata, and the separate `_MASReceipt` receipt.
- Replace an existing decrypted IPA atomically when re-decrypting a job. A failed attempt leaves the previous successful package intact.
- Expose an existing decrypted package again even if a later re-decrypt attempt failed.

## iOS 1.1.5 (build 15)

- Ask whether to keep or remove account metadata before exporting or sharing a decrypted IPA. Keeping the metadata remains the default path.
- Remove nested `SC_Info` content and account identifiers only in the explicitly requested redacted copy.
- Replace existing decrypted output atomically during re-decryption and preserve the previous package until the new one is complete.

## Why

An IPA downloaded from the App Store normally contains purchaser metadata and FairPlay licenses. Once the tool produces a package intended for sharing or collaboration, users should be able to remove account-identifying data without changing the default behavior.

The separate re-decryption failure came from writing a new package over an existing file with a non-replacing move. The new flow stages and verifies the complete replacement first, then swaps it into place.

## Validation

- Synthetic tests decrypt an ARMv7 + ARM64 universal IPA into an already-occupied destination and verify replacement.
- The same tests verify that the normal decrypted package retains `SC_Info` and account metadata while the optional redacted copy removes them.
- macOS and iOS Release builds, packaged Mac startup/resources, offline Swift tests, Go tests, vet, race tests, dependency locks, and release-input checks pass.
- GitHub Source checks and the macOS 15 release-candidate workflow pass.

## 中文

本版本为解密 IPA 的导出增加可选脱敏：默认仍导出完整解密包，用户主动选择时才生成移除 `SC_Info` 和账户标识的独立副本。原始加密 IPA、默认解密包及 `_MASReceipt` 保持不变。

同时修复已有解密结果时重新解密失败的问题。新包完成前旧包保持可用，生成成功后再原子替换，避免文件已存在错误。

## Downloads / 下载

- `IPA-Decrypt-macOS-1.2.6-arm64.dmg` · Apple Silicon · macOS 15+. Ad-hoc signed and not notarized.
- `IPA-Decrypt-iOS-1.1.5-unsigned.ipa` · iOS 16+. Sign with a method supported by your device before installation.
- `IPA-Decrypt-source.zip` · Source preparation archive. Generated runtime resources must be prepared as described in the build guide.
- `SHA256SUMS` · SHA-256 checksums for all release assets.

The iOS package is unsigned. macOS uses an ad-hoc signature and requires the standard Gatekeeper confirmation documented in the installation guide.
