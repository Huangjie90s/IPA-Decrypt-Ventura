# IPA Decrypt · macOS 1.2.5 / iOS 1.1.4

This release adds FairPlay decryption for historical apps that contain both 32-bit and 64-bit ARM code. It also completes the download progress, cancellation, and inactivity-timeout improvements prepared after `v1.2.5`.

## macOS 1.2.5 (build 17)

- Decrypt ARMv7, ARM64, and ARM64_32 images in historical universal apps.
- Recognize both `LC_ENCRYPTION_INFO` and `LC_ENCRYPTION_INFO_64`.
- Match each encrypted slice to its SUPF page-key record by CPU type and subtype.
- Stabilize download progress when parallel transfer falls back to one connection.
- Add explicit App Store download cancellation and stop after five minutes without byte progress.

## iOS 1.1.4 (build 14)

- Apply the same FairPlay ARMv7 and nested-image support.
- Correctly process a universal main executable and nested components that contain only ARMv7 slices.
- Remove progress backtracking at transfer-stage transitions.
- Add explicit cancellation for App Store downloads while preserving the original failure record.

## Why

The previous Swift parser selected only ARM64 Mach-O slices and only recognized the 64-bit encryption command. Historical apps can contain ARMv7, ARM64_32, or ARMv7-only nested extensions. Those valid images could therefore stop the whole operation with the misleading message “The IPA contains no arm64 slice.”

## Validation

- Synthetic regression decrypts an ARMv7 + ARM64 universal executable and an independent ARMv7-only nested component, checking plaintext and cryptid removal.
- Go FairPlay tests, offline Swift tests, dependency locks, and release-input checks pass.
- macOS Release and packaged-app checks pass.
- iOS unsigned device Release and installation-bundle checks pass.
- GitHub Source checks and the macOS 15 release-candidate workflow pass.

## 中文

本版本新增历史通用应用的 FairPlay 解密支持。程序现在会识别 ARMv7、ARM64 与 ARM64_32 切片，支持 32 位与 64 位加密指令，并按 CPU 类型及子类型选择 SUPF 页密钥。通用主程序和仅含 ARMv7 的嵌套扩展均可处理。

同时完善 App Store 下载进度、显式取消和五分钟无字节进展自动停止，避免进度倒退或传输结束后的阶段闪回。

## Downloads / 下载

- `IPA-Decrypt-macOS-1.2.5-arm64.dmg` · Apple Silicon · macOS 15+. Ad-hoc signed and not notarized.
- `IPA-Decrypt-iOS-1.1.4-unsigned.ipa` · iOS 16+. Sign with a method supported by your device before installation.
- `IPA-Decrypt-source.zip` · Source preparation archive. Generated runtime resources must be prepared as described in the build guide.
- `SHA256SUMS` · SHA-256 checksums for all release assets.

The iOS package is unsigned. macOS uses an ad-hoc signature and requires the standard Gatekeeper confirmation documented in the installation guide.
