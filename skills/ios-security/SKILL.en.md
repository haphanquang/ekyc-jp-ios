---
name: ios-security
description: Use when implementing iOS security controls for My Number Card eKYC. Covers in-memory handling and wiping of card data (Basic 4 Info, face photo, My Number, signatures, PINs), TLS 1.2+ and certificate/public-key pinning, prohibiting sensitive data in logs/analytics/crash reports, Keychain rules, and screen capture protection.
---

# Handling Card Data and Security on iOS Devices

A reference for **device-side security rules to follow** when implementing My Number Card eKYC in an iOS app. For APDU communication, see `ios-corenfc-apdu`; for signature generation procedures, see `jpki-ap-shomei`; for person authentication, see `jpki-ap-riyousha`; for individual number handling under the Number Use Act, see `kenmen-jikou-kakunin-ap`; for PIN lock UX, see `pin-lock-handling`.

The device side does not verify digital signatures or query J-LIS (server / platform operator responsibility). Server-side fraud detection (spoofing, camera injection, replay) is delegated to `ekyc-session-orchestration`. Method names, designations, and enforcement dates under the Act on Prevention of Transfer of Criminal Proceeds are not asserted here (`honnin-kakunin-houhou` / `references/method-map.md`).

## When to Use This Skill

- When deciding how to handle / not handle basic 4 information, face photos, individual numbers, signature values, and PIN inputs read from the card on the device
- When configuring TLS, certificate/public key pinning, and App Transport Security for eKYC server communication
- When separating items that can vs. cannot appear in logs, analytics, and crash reports
- When checking conditions for storing temporary data in Keychain / Secure Enclave, and storage locations that must not be used
- When implementing screenshot/screen recording prevention for PIN entry and card data display screens
- When deciding on jailbreak detection and NFC/camera permission handling

## Principles

### Private Keys Never Leave the IC Chip

- The user authentication and signature private keys of the My Number Card are generated and stored within the IC chip, and no API exists to export them outside the chip. The app only "has the chip compute signatures/authentication" (`jpki-ap-shomei` / `jpki-ap-riyousha`).
- Do not attempt to "extract" or "copy" keys. If such a requirement comes up in design review, correct it as a misunderstanding.

### Card Data is Volatile

- **Pass the PIN only to the VERIFY APDU sent to the card.** Never send it to servers, analytics SDKs, logs, or the pasteboard. Do not save it in Keychain (including a biometrically protected "remember PIN" feature), UserDefaults, or files. Use `isSecureTextEntry` for the input field and discard the PIN as soon as the VERIFY response arrives. If a design sends the PIN to a server or stores it, correct it as an error.
- Basic 4 information, face photo images, individual numbers, challenge/to-be-signed data, and signature values read from the card are **temporary data for sending to the server** (the PIN is not sent, as stated above). Hold as `Data` / `String` (especially for highly sensitive values such as Individual Number, prefer `SecureBytes` where feasible and avoid prolonged retention in immutable `String`) and discard/zero immediately after server transmission (or session termination).
- Limit retention to the scope of one request. On retry, re-read from the card.
- For highly sensitive data such as PINs, the 12-digit Individual Number (My Number), and Inquiry Number A, to eliminate the risk of duplicate memory remaining due to Swift's `String` / `Array` Copy-on-Write (CoW) mechanism or `Data` inline value storage (on 64-bit platforms, `Data` values of 14 bytes or less are stored inline on the stack/registers, so calling `resetBytes(in:)` on a `Data` holding a 4–14 byte PIN or Individual Number cannot erase prior stack/register copies), handle them using an unmanaged native heap buffer (`SecureBytes` managing `UnsafeMutablePointer<UInt8>`), and securely zero-fill and release them immediately after use using `memset_s`. When receiving input from UI components (such as `UITextField`), it is advisable to design the flow to avoid creating intermediate Swift `String` variables, feeding input directly from custom secure keypads into `SecureBytes`. The top priority is "don't store it in the first place / don't log it."

```swift
import Darwin
import Foundation

/// Secure native heap buffer avoiding Swift Array/String Copy-on-Write (CoW)
public final class SecureBytes: @unchecked Sendable {
    private var buffer: UnsafeMutablePointer<UInt8>?
    private var _count: Int
    private let lock = NSLock()

    public var count: Int {
        lock.lock()
        defer { lock.unlock() }
        return _count
    }

    public init(count: Int) {
        let safeCount = max(0, count)
        self._count = safeCount
        if safeCount > 0 {
            self.buffer = UnsafeMutablePointer<UInt8>.allocate(capacity: safeCount)
            self.buffer?.initialize(repeating: 0, count: safeCount)
        } else {
            self.buffer = nil
        }
    }

    /// For high-sensitivity secrets (PINs, My Number, etc.), prefer writing directly via withUnsafeMutableBytes to avoid caller [UInt8] copies
    public convenience init(copying bytes: [UInt8]) {
        self.init(count: bytes.count)
        if let buffer = self.buffer, !bytes.isEmpty {
            bytes.withUnsafeBufferPointer { src in
                guard let base = src.baseAddress else { return }
                buffer.update(from: base, count: bytes.count)
            }
        }
    }

    /// lock is non-reentrant; do not invoke wipe() or other SecureBytes methods inside the closure
    public func withUnsafeBytes<R>(_ body: (UnsafeBufferPointer<UInt8>) throws -> R) rethrows -> R {
        lock.lock()
        defer { lock.unlock() }
        guard let buffer = buffer else {
            return try body(UnsafeBufferPointer(start: nil, count: 0))
        }
        return try body(UnsafeBufferPointer(start: buffer, count: _count))
    }

    /// Mutable access to write directly into buffer from secure keypads, avoiding intermediate copies
    public func withUnsafeMutableBytes<R>(_ body: (UnsafeMutableBufferPointer<UInt8>) throws -> R) rethrows -> R {
        lock.lock()
        defer { lock.unlock() }
        guard let buffer = buffer else {
            return try body(UnsafeMutableBufferPointer(start: nil, count: 0))
        }
        return try body(UnsafeMutableBufferPointer(start: buffer, count: _count))
    }

    /// Must be called after server transmission or when done (C11 memset_s prevents compiler optimization removal)
    public func wipe() {
        lock.lock()
        defer { lock.unlock() }
        if let buffer = buffer, _count > 0 {
            _ = memset_s(buffer, _count, 0, _count)
            buffer.deinitialize(count: _count)
            buffer.deallocate()
            self.buffer = nil
            self._count = 0
        }
    }

    deinit { wipe() }
}
// When bridging to CoreNFC (NFCISO7816APDU), guard `let rawPtr = buf.baseAddress, buf.count > 0` inside withUnsafeMutableBytes
// and use Data(bytesNoCopy:rawPtr, count:buf.count, deallocator:.none) to avoid extra heap copies while constructing the APDU.
// Because the lock is released before async sendCommand awaits, wrap the outer scope in `defer { secureBytes.wipe() }` and bind `apdu` inside an inner `do { ... }` block
// to prevent concurrent wipe() while `rawPtr` is referenced and ensure immediate zeroization once NFCISO7816APDU is released—even if sendCommand throws (noting CoreNFC/XPC still copies internally).
```

## Communication (TLS and Pinning)

- **Do not weaken App Transport Security.** Do not add `NSAllowsArbitraryLoads` / `NSExceptionAllowsInsecureHTTPLoads` / `NSExceptionMinimumTLSVersion` lowering configurations for the eKYC server. ATS requires TLS 1.2+, Perfect Forward Secrecy (ECDHE), SHA-256+, RSA 2048bit / ECC 256bit+ by default.
- Perform **certificate pinning or public key (SPKI) pinning** for the eKYC server. Public key pinning is more resilient to regular certificate renewal. Also pin backup keys for emergency rotation.
- **Declarative pinning (iOS 14+)**: List `SPKI-SHA256-BASE64` in `Info.plist` under `NSAppTransportSecurity > NSPinnedDomains > <domain> > NSPinnedCAIdentities` (or `NSPinnedLeafIdentities`). `NSIncludesSubdomains` can also be specified. Declarative pinning does not replace other ATS requirements.
- **Code-based pinning**: In `URLSessionDelegate`'s `urlSession(_:didReceive:completionHandler:)`, after standard chain validation (`SecTrustEvaluateWithError`), verify that the server certificate/public key matches the pinned value. Reject the connection on mismatch (do not create a lenient fallback).

```swift
import CryptoKit   // SHA256
import Security     // SecTrust*, SecCertificate*

func urlSession(_ session: URLSession,
                didReceive challenge: URLAuthenticationChallenge,
                completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void) {
    guard challenge.protectionSpace.authenticationMethod == NSURLAuthenticationMethodServerTrust else {
        completionHandler(.performDefaultHandling, nil); return
    }
    // Fail closed on unexpected hosts (assumes a dedicated eKYC URLSession)
    guard challenge.protectionSpace.host == Self.expectedAPIHost,
          let trust = challenge.protectionSpace.serverTrust else {
        completionHandler(.cancelAuthenticationChallenge, nil); return
    }
    var error: CFError?
    guard SecTrustEvaluateWithError(trust, &error) else {                 // Standard chain validation
        completionHandler(.cancelAuthenticationChallenge, nil); return
    }
    guard let chain = SecTrustCopyCertificateChain(trust) as? [SecCertificate],  // iOS 15+
          let leaf = chain.first else {
        completionHandler(.cancelAuthenticationChallenge, nil); return
    }
    let der = SecCertificateCopyData(leaf) as Data
    // Always pre-deploy a backup pin in pinnedLeafSHA256 (for short-lived leaf certificates, declarative pinning NSPinnedDomains with SPKI-SHA256-BASE64 is preferred)
    guard Self.pinnedLeafSHA256.contains(Data(SHA256.hash(data: der))) else {
        completionHandler(.cancelAuthenticationChallenge, nil); return       // Pin mismatch = immediate rejection
    }
    completionHandler(.useCredential, URLCredential(trust: trust))
}
```

## Device Integrity and App Attest (DCAppAttestService)

In addition to TLS pinning on communication paths, to prevent unauthorized relay / replay attacks (Session Relay Attacks) and requests from tampered clients, combine with **App Attest (`DCAppAttestService`)** from the DeviceCheck framework (see `ekyc-session-orchestration`).

1. **Key Pair Generation**: Check `DCAppAttestService.shared.isSupported` first (returns `false` on Simulator and unsupported devices; route per the unsupported-device fallback policy in `ekyc-session-orchestration`, such as manual review), create a hardware-protected key inside the Secure Enclave via `DCAppAttestService.shared.generateKey()`, and store the `keyId` in the Data Protection Keychain with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` (or `...AfterFirstUnlockThisDeviceOnly` only if background assertions are required) to exclude it from backups and cross-device sync (matching its hardware binding; note also that Keychain/App Attest keys are scoped separately between an App Clip and the full app).
2. **Obtaining Attestation**: Pass the SHA-256 hash of the initial attestation challenge received from the server (or a separate challenge issued at session initiation before the signing nonce is issued, e.g., in PAD-first flows) as `clientDataHash`, obtain Apple's Attestation object via `attestKey(keyId, clientDataHash:)`, and register it with the server.
3. **Generating Assertion**: When sending a JPKI signature or authentication request, pass the SHA-256 hash of the request payload (e.g., length-prefixed/structured canonical encoding `SHA256(canonical_encode(artifact, nonce, session_id))` per `ekyc-session-orchestration`) as `clientDataHash`, generate an assertion via `generateAssertion(keyId, clientDataHash:)`, and attach it to an HTTP header (such as `X-App-Attest-Assertion`).
4. **Server Verification**: The server verifies the monotonic counter increment and matches the `clientDataHash`, confirming that the request was transmitted directly from a legitimate app instance.

## Items That Must Not Be Logged

In app logs, `os_log` / `Logger`, analytics events, and crash reporter (Crashlytics, etc.) breadcrumbs/custom keys, do **NOT output the following in plaintext**.

- [ ] PINs (user authentication 4-digit, signature 6-16 alphanumeric, card surface inquiry numbers)
- [ ] Challenge / signature target hash received from server
- [ ] Generated digital signature values
- [ ] Individual number (My Number, 12 digits)
- [ ] Face photo images, card surface images, camera-captured facial images
- [ ] Basic 4 information (name, address, date of birth, sex) in plaintext
- [ ] Electronic certificates (DER: signing and user-authentication)
- [ ] Raw APDU byte sequences / HTTP request/response bodies containing the above

Additionally:

- `os_log` / `Logger`: Dynamic strings and objects are redacted as `<private>` by default; integers, floats, and booleans are not redacted. **Never apply `privacy: .public` (legacy API's `%{public}`) to the above values.** When you only need correlation, use `privacy: .private(mask: .hash)`.
- Disable `print` / `NSLog` in release builds. Also turn off network debug proxy output.

```swift
logger.info("Sending JPKI signature: session=\(sessionID, privacy: .private(mask: .hash)) len=\(sig.count, privacy: .public)")
// Do NOT output the signature value itself, PINs, hashes, individual numbers, or face photos
```

## Local Storage

**In principle, do not store on the device** (don't store if immediate transmission is possible). Only when temporary retention is absolutely necessary, follow the table below.

| Storage Location | Allowed | Conditions / Notes |
|---|---|---|
| Keychain (Data Protection Keychain) | Yes (minimal; **never the PIN**) | Do not store the PIN, even with biometric protection. `kSecUseDataProtectionKeychain = true`. `kSecAttrAccessible` should be `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` or stronger (`kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly` is stronger). `...ThisDeviceOnly` excludes from backup and cross-device sync |
| Secure Enclave | Yes (**only for keys generated by the app itself**) | `SecKeyCreateRandomKey` with `kSecAttrTokenID: kSecAttrTokenIDSecureEnclave`, `SecAccessControlCreateWithFlags(_, _, [.privateKeyUsage], _)`. Card's private keys cannot be placed here (cannot be extracted in the first place) |
| Encrypted file (Data Protection enabled) | Limited | If storing individual numbers or face photos, encryption at rest is mandatory. Keys go in Keychain / Secure Enclave. Set `FileProtectionType.completeUnlessOpen`, etc. |
| `UserDefaults` / plist / plaintext file | Not allowed | Do not store PINs, hashes, signature values, individual numbers, face photos, or basic 4 information |
| iCloud or backup-included locations | Not allowed | Do not sync or back up the above data |

- When retaining individual numbers: "encryption at rest + access minimization + prompt deletion by irrecoverable means after purpose fulfilled + explicit retention period." For Number Use Act obligations regarding storage, deletion, and logging prohibition, see `kenmen-jikou-kakunin-ap`.
- "Deletion" does not mean removing the reference. If encrypted, destroy the key; if a file, delete it.

## Screen Protection

- Set PIN input fields to `UITextField.isSecureTextEntry = true` (SwiftUI uses `SecureField`). Do not casually set `textContentType` to avoid autofill and keyboard caching.
- On PIN entry screens and screens displaying card data (individual number, face photo, basic 4 information), hide app-switching snapshots. Apply an overlay on `sceneWillResignActive`, remove on `sceneDidBecomeActive`.
- Screen recording/mirroring detection: Check `UIScreen.isCaptured` and subscribe to `UIScreen.capturedDidChangeNotification`. Blur/hide sensitive content during recording.
- Screenshot detection: `UIApplication.userDidTakeScreenshotNotification` (cannot prevent the screenshot itself, but can log/warn).
- These are **deterrents, not complete prevention** (jailbroken devices, external cameras). Use in conjunction with server-side countermeasures.

```swift
// Check initial state on appearance (e.g. viewDidAppear / didMoveToWindow) and retain the observer token
func updateScreenCaptureState() {
    sensitiveContentHidden = view.window?.screen.isCaptured ?? true
}

captureObserver = NotificationCenter.default.addObserver(
    forName: UIScreen.capturedDidChangeNotification, object: nil, queue: .main
) { [weak self] _ in
    // Under Swift 6 strict concurrency the closure is @Sendable, so hop onto @MainActor explicitly
    Task { @MainActor [weak self] in
        self?.updateScreenCaptureState()
    }
}
// Remove the token on @MainActor (e.g. viewDidDisappear, Swift 6.2 `isolated deinit`, or via a nonisolated wrapper): NotificationCenter.default.removeObserver(captureObserver)
```

## Device Integrity (Optional)

- Jailbreak, tampering, debugger attachment, and emulator detection should be **reported to the server as a risk signal** (e.g., in session start metadata). Do not make it a standalone hard gate on the app side (false positives, locking out legitimate users, ease of circumvention).
- Delegate final approval/rejection to server-side fraud detection (`ekyc-session-orchestration`).
- Detection methods themselves (checking for known files, sandbox write ability, `fork` success, etc.) are a cat-and-mouse game. Don't over-rely on them even if implemented.

## Permissions (NFC, Camera)

- Write `NFCReaderUsageDescription` / `NSCameraUsageDescription` in `Info.plist` honestly and minimally (describe the actual purpose of use in user-understandable language).
- List only AIDs you actually SELECT in `com.apple.developer.nfc.readersession.iso7816.select-identifiers` (`ios-corenfc-apdu`).
- Request camera only in flows that require facial capture. Do not activate in the background or on unnecessary screens.
- Server-side facial presentation attack detection, camera injection countermeasures, replay and spoofing countermeasures are not re-explained here → `ekyc-session-orchestration`.

## Checklist

- [ ] No implementation that extracts the card's private keys (signing/authentication only has the chip compute)
- [ ] Read data is memory-only. Discarded immediately after server transmission / session termination; retries re-read
- [ ] No ATS-weakening settings (`NSAllowsArbitraryLoads`, etc.) for the eKYC server
- [ ] Certificate/public key pinning for eKYC server. Connection rejected on pin mismatch, no fallback, backup key also registered
- [ ] App Attest (`DCAppAttestService`) used for account-opening eKYC, with `keyId` stored as `...ThisDeviceOnly` and `clientDataHash` verified on the server
- [ ] PINs, challenge/hash, signature values, electronic certificates (DER), individual numbers, face photos, card surface images, and basic 4 information plaintext do NOT appear in logs, analytics, crash reports, or APDU dumps
- [ ] `.public` / `%{public}` is NOT used on these values in `os_log` / `Logger`
- [ ] Temporary storage is Keychain (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly` or stronger, Data Protection Keychain) or app-generated keys in Secure Enclave only. No `UserDefaults` / plist / plaintext files
- [ ] When retaining individual numbers: encryption at rest, access minimization, post-purpose deletion, and retention period defined (Number Use Act: `kenmen-jikou-kakunin-ap`)
- [ ] PIN fields use `isSecureTextEntry`. Sensitive screens overlaid on app switch, `UIScreen.isCaptured` monitored
- [ ] Jailbreak/tampering detection serves as risk signal to server, not a hard app-only gate
- [ ] `NFCReaderUsageDescription` / `NSCameraUsageDescription` are honest and minimal. `select-identifiers` AIDs are minimal
- [ ] Device does NOT perform digital signature verification or J-LIS queries

## References

PDFs under `references/pdfs/` are third-party works and are not shipped with the plugin. If a file is missing, run `bash references/refresh.sh` to download it (URLs and SHA256 are in `references/sources.md`).

- <https://developer.apple.com/documentation/security/storing-keys-in-the-keychain> (`SecItemAdd(_:_:)` / `SecItemCopyMatching(_:_:)` / `SecItemDelete(_:)`, `kSecClassKey`, `kSecAttrApplicationTag`, `kSecAttrKeyType`, Data Protection Keychain (`kSecUseDataProtectionKeychain`), Secure Enclave generated keys. Retrieved 2026-09-08)
- <https://developer.apple.com/documentation/security/ksecattraccessible> (`kSecAttrAccessibleWhenUnlocked` / `...WhenUnlockedThisDeviceOnly` / `kSecAttrAccessibleAfterFirstUnlock` / `...AfterFirstUnlockThisDeviceOnly` / `...WhenPasscodeSetThisDeviceOnly`, `ThisDeviceOnly` prevents sync to other devices. Retrieved 2026-09-08)
- <https://developer.apple.com/documentation/security/preventing-insecure-network-connections> (App Transport Security, `NSAppTransportSecurity` / `NSAllowsArbitraryLoads` / `NSExceptionDomains` / `NSExceptionMinimumTLSVersion`, default TLS 1.2+ / PFS / RSA2048/ECC256 / SHA-256+, `URLSession` server trust evaluation can be tightened for pinning. Retrieved 2026-09-08)
- <https://developer.apple.com/news/?id=g9ejcf8y> (Identity Pinning: `NSAppTransportSecurity > NSPinnedDomains > <domain> > NSPinnedCAIdentities` / `NSPinnedLeafIdentities` / `SPKI-SHA256-BASE64` / `NSIncludesSubdomains`, iOS 14+, pinning is not mandatory and should be introduced carefully. Retrieved 2026-09-08)
- <https://developer.apple.com/documentation/devicecheck/dcappattestservice> (Apple "DCAppAttestService" — App Attest `isSupported` / `generateKey()` / `attestKey(_:clientDataHash:)` / `generateAssertion(_:clientDataHash:)`. HTTP 200 verified 2026-12-16)
- <https://developer.apple.com/documentation/os/generating-log-messages-from-your-code> (`Logger` interpolation `privacy:`, dynamic strings/objects are redacted by default while numbers are not, `%{public}` / `%{private}`, `privacy: .private(mask: .hash)`. Retrieved 2026-09-08)
- <https://mas.owasp.org/MASVS/> (OWASP MASVS. MASVS-STORAGE (sensitive data stored in Keychain or envelope encryption, avoid plaintext persistence), MASVS-NETWORK (TLS, server authentication). Retrieved 2026-09-08)
- <https://mas.owasp.org/MASTG/tests/ios/MASVS-STORAGE/MASTG-TEST-0052/> (iOS local data storage test. Don't put sensitive data in `UserDefaults` / plist / Core Data plaintext, Keychain `kSecAttrAccessible` should be least privilege. Retrieved 2026-09-08)
- `references/pdfs/33_guide-liquid-ekyc.pdf` (p.10 "JPKI+ (facial) overview," p.19 "Advanced fraud detection functions," p.20 "Liquid PAD / ISO/IEC 30107" — facial presentation attack detection (PAD for display/photo attacks), camera injection attack detection (hijacking camera control to inject virtual video), and face/identity reuse & warning-list checks; all server-side functions, not device app responsibilities)

## Last Verified: 2026-12-20

## Unverified Items

- How to construct the hash for public key (SPKI) pinning comparison. `SecKeyCopyExternalRepresentation` returns raw key bits, so obtaining SHA-256 of SPKI (DER SubjectPublicKeyInfo) requires prepending the algorithm identifier header. Recommend declarative pinning (`SPKI-SHA256-BASE64`) or verified libraries. Certificate DER pinning (SHA-256 of `SecCertificateCopyData`, code above) has less ambiguity but more operational burden for updates.
- `SecTrustCopyCertificateChain` is iOS 15+. Alternative for targeting older OS versions.
- Whether the need actually arises to temporarily store face photos or individual numbers read from the card on the device (most flows can do immediate transmission without storage). Data Protection class and encryption method for when storage is needed.
- Signal items and scoring for reporting jailbreak/tampering detection to the server depend on `ekyc-session-orchestration` side design (undefined).
- How effective zeroing of sensitive data in memory is against Swift `String` / `Data` copies (especially `InlineData` value copies of 14 bytes or less). Even with `memset_s`, intermediate copies may remain.
- Specific security requirements for eKYC apps under the Act on Prevention of Transfer of Criminal Proceeds (applicable methods and articles are not asserted here. `honnin-kakunin-houhou` / `references/method-map.md`).
