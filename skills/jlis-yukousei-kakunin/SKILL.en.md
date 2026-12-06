---
name: jlis-yukousei-kakunin
description: Use when implementing server-side validity verification (revocation check) for My Number Card electronic certificates (signing and user-authentication) via a certified PF operator API after signature-verification passes. Covers CRL vs OCSP selection, branching and user messages per revocation reason (expiration, 4-attribute change, death/moving abroad, suspension/reissuance), timeout/bounded retry/idempotency, audit logs, and prohibiting direct J-LIS queries.
---

# Certificate Validity Verification (via PF Operator API)

A reference procedure for verifying **whether the electronic certificate is currently valid (not revoked)** via the API of a certified platform operator (PF operator), after `signature-verification` confirms that "the signature was correctly created with this certificate's key for the nonce-containing data of this session".

Being "cryptographically correct" and "currently valid" are separate issues. Only when validity verification is also complete is it considered a "valid electronic signature", transitioning the session from `verifying` → `validity_checked` → `completed`.

For role division between PF operators and SP operators, general concepts of CRL vs OCSP methods, and operator selection, refer to `platform-jigyousha`. For the overall picture, refer to `jpki-overview`. The names of identity verification methods under the Act on Prevention of Transfer of Criminal Proceeds and their application dates are in `honnin-kakunin-houhou` / `references/method-map.md`, and the retention period for verification records (7 years) is in the "Creation and Preservation of Verification Records" section of `honnin-kakunin-houhou`; this skill does not assert them.

## When to Use This Skill

- When implementing an endpoint on the server to call the PF operator API to verify the validity of a received electronic certificate.
- When designing whether to use the CRL provision method or the OCSP responder method for verification according to the eKYC use case.
- When branching the continuation/rejection of eKYC based on the validity verification result (Valid / Revoked / Expired / Unverifiable) and preparing wording for the user.
- When designing timeouts, retries, and idempotency for PF operator API calls.
- When deciding what to keep in the audit log as evidence of validity verification for record preservation under the Act on Prevention of Transfer of Criminal Proceeds.

## Immutable Rules (No Direct Queries to J-LIS)

- **Only operators certified by the competent minister can query J-LIS for certificate validity verification** (Public Personal Authentication Act). The apps/servers targeted by this plugin are usually **SP operators**, and they delegate validity verification **via the API of a PF operator**.
- **Neither apps nor uncertified in-house servers may directly download CRLs or query the OCSP responder to J-LIS.** Downloading CRLs, checking against the issuance number, and obtaining OCSP responses are all done on the PF operator side, and the in-house server only receives the results of the PF operator API.
- The fact that cards can be read directly via CoreNFC does not change this boundary. Reading (app) and validity verification (PF operator) are separate layers.
- Whether the PF operator API refers to J-LIS revocation information via CRL or OCSP depends on the operator's implementation. From the in-house server, treat it as an interface that "passes the CA generation (`issuer DER`) and issuance number (certificate serial) pair `(issuer DER, issuance number)` and receives the validity judgment and reference ID" (however, per `platform-jigyousha` [PDF 05 §4(2)ア(ｴ)], an SP operator relying on the Article 29 deeming provision is prohibited from acquiring or retaining the issuance number itself; unless registered as a `signature verifier` in its own name, let the PF operator complete certificate/serial matching and return only an opaque verification result ID / reference ID).

## Choosing Between CRL and OCSP Methods

There are two methods for referring to revocation information: "CRL provision method" and "OCSP responder method" (`jpki-introduction.ja.md` §5.1.2). **Which one can be provided depends on the PF operator** (`platform-jigyousha`).

| Aspect | CRL Provision Method | OCSP Responder Method |
|---|---|---|
| Mechanism | PF operator acquires/holds a list of revocation information (CRL) and checks the user's issuance number against it | PF operator makes an individual query to the OCSP responder for a specific issuance number |
| Update Frequency | Updated daily (**about once a day, exact time unverified**) | Updated every 15 minutes |
| Immediacy | Time lag of up to about 1 day due to periodic updates | Close to real-time |
| Offline | Offline verification possible on PF operator side | Communication to responder required |
| Fees | 20 yen/case for signing, 2 yen/case for user-authentication (Free for the time being from Jan 2023; CRL is permanently free and OCSP is free until 2027-03-31 per Guidelines v1.8 Chapter 4(3)b. Details in `platform-jigyousha` / `jpki-overview`) | Same as left (Difference by method in `platform-jigyousha` / `jpki-overview`) |

- For eKYC (like opening an account), you want to check the **latest status at the time of application**, so the highly real-time **OCSP responder method is often suitable**. If using the CRL method, record the `thisUpdate` / `nextUpdate` of the referenced CRL (or the reference time provided by the PF operator) and the acquisition time in the audit log, to be able to explain the time lag.
- **In the CRL method, treat as fail closed (RFC 5280) if any of the following fail or trigger: CRL digital signature verification against the exact issuing J-LIS CA public key (matching CA type and generation with `cRLSign`, per `references/pdfs/05_private-sector-guidelines-v1.8.pdf` APPENDIX ① (ｱ) c, printed p.56), exact DER match between CRL `issuer` and issuing CA `subject`, monotonic `crlNumber` check (rejecting rollback to an older `crlNumber`), rejection of unrecognized critical CRL extensions or critical CRL entry extensions (RFC 5280 §5.2–5.3), or freshness checks (`thisUpdate` in the future, `nextUpdate` before the current time [expired CRL], or `nextUpdate` omitted [permitted by RFC 5280 syntax; do not cache indefinitely—treat as fail-closed when exceeding a bounded freshness window from `thisUpdate`]).** (Apply these CRL parsing, signature verification, and freshness checks strictly on the PF operator / self-certified signature verifier side—or when the PF API exposes CRL metadata—without directly querying J-LIS in violation of Rule 1). Except for allowable clock skew (around 1–2 minutes, strictly at most 5 minutes), never interpret absence from an unverified, rolled-back, out-of-validity, or stale revocation list as "valid". Keep server time synchronized accurately via NTP. If the PF operator specifies a reference time, evaluate based on that.
- **Fail-Closed criteria for the OCSP Responder Method**: If the responder response (evaluated on the PF operator / self-certified signature verifier side, or when the PF API returns raw OCSP responses/metadata) exhibits: (0) `OCSPResponseStatus` is not `successful (0)` (e.g., `tryLater`, `internalError`), (1) `SingleResponse.certID` (`hashAlgorithm`, `issuerNameHash`, `issuerKeyHash`, `serialNumber`) does not match the target leaf certificate and issuing CA, (2) `thisUpdate` in the future or `nextUpdate` prior to current time (out of validity per RFC 6960; allowable clock skew at most 5 minutes; if `nextUpdate` is omitted, treat as fail-closed when exceeding a bounded freshness window from `thisUpdate` rather than caching indefinitely), (3) certificate status other than `good` (e.g., `unknown` or `certificateHold`), (4) failure in verifying the signature of BasicOCSPResponse or revoked/expired/untrusted responder certificate (per RFC 6960 §4.2.2.2, failure to verify directly under the **exact issuing CA** of the target certificate [matching Signature CA vs. User Auth CA and the same generation] or via an authorized responder certificate issued directly by that exact issuing CA with `id-kp-OCSPSigning`, within validity, and not revoked [or carrying `id-pkix-ocsp-nocheck`]), or (5) network timeout / HTTP 5xx errors, **all must be treated as fail-closed (unverifiable/invalid) and the session must never proceed to completed (never fail open under any failure condition)**.
- **Limits of Negative Proof via CRL/OCSP (Negative Proof Fallacy)**: A revocation query only verifies that an issuance number is "not on the revocation list" (negative proof); it does not prove that the certificate was legitimately issued by J-LIS (positive proof). If a malicious attacker crafts a rogue certificate with an arbitrary serial number, it will pass a revocation query simply because that fabricated serial is absent from J-LIS's revocation list. In addition, **J-LIS does not provide revocation information for certificates past their validity period, so private operators must verify the validity period themselves** (`references/pdfs/05_private-sector-guidelines-v1.8.pdf` APPENDIX ① b / ② b). Therefore, **as a mandatory prerequisite to performing revocation checking under this skill, both Step 3 (cryptographic chain verification to the pinned J-LIS root CA) and Step 4 (validity period `notBefore <= verification time <= notAfter`) of `signature-verification` must succeed first**.
- Regardless of the method, the in-house server implementation aggregates to "receiving the judgment result and reference ID from the PF operator API, and falling into the branching below".

## Branching on Revocation and User-Facing Messages

Normalize the validity verification result into the following 4 categories (broken out into 6 rows below across 3 revocation reasons) before branching. **Distinguish between "Revoked", "Expired", and "Not found / Unverifiable".**

| Result | Handling in eKYC | User-Facing Message (Example) |
|---|---|---|
| Valid | Continue. Move to `validity_checked` | (No display needed) |
| Revoked - Due to change in four basic attributes (moving, name change, gender change) | Reject | "The electronic certificate on your card has been revoked due to a change in address, etc. Please have the certificate reissued at your municipality and try again." |
| Revoked - Card return, reissuance, suspension (loss, theft, My Number change, etc.) | Reject | "Procedures to suspend the use of your card or electronic certificate have been taken. Please try again after your card/certificate is reissued." |
| Revoked - Death of the person, moving abroad, loss of status of residence, etc. | Reject | "The procedure cannot be completed using this method because the electronic certificate has been revoked." (Consideration not to show detailed reasons to the user) |
| Expired | Reject (Separate category from Revoked) | "Your electronic certificate has expired. Please renew it at your municipality and try again." |
| Unverifiable (API error, timeout, unjudgable, outside query scope) | **Do not treat as "Valid" (fail closed)**. Do not set to `completed`. Retry or use alternative route | "We could not verify it at this time. Please try again later." |

Background of revocation reasons (`references/pdfs/06_*`, `jpki-introduction.ja.md` §5.1.1):

- **Signing certificates** are revoked upon `expiration of validity period` / `modification of four basic attributes (name, address, date of birth, gender)` / `death of the person, etc. (elimination of resident record: death, moving abroad, out of scope of Basic Resident Registration Act)` / `request from the person (loss/theft of card, arrival of expiration date, suspension of use due to change in personal number, suspension of use of electronic certificate, leakage of private key, etc.)`. Also revoked by record errors/omissions.
- **User-authentication certificates** are `not revoked by changes in the four basic attributes`. They are revoked by `expiration of validity period` / `death, etc.` / `request from the person`. Therefore, **when `signing = × revoked` and `user-authentication = ○ valid`, the cause is specifically identified as "① Change of name, address, etc."** (when both are `× revoked`, it maps to ② death/moving abroad or ③ user request for suspension/loss, etc.; `references/pdfs/06_certificate-expiry-what-to-do.pdf` p.1).
- The validity period is **in principle 5 years** (or until the card's expiration date if it arrives within 5 years. Matches the user-authentication expiration date). The exact rules are common with the unverified items in `signature-verification`.
- If a signing certificate is revoked due to "change in four basic attributes", the common response by PF operators/operators is "guiding to a procedure to confirm address, name, etc." Specifically, (1) having them resend the updated signing certificate, (2) having them send the recorded information of the `card-face input-assist application` (`references/pdfs/06_*`). How much of a recovery flow this app will have is a design decision.
- The PF operator API may return a revocation reason code. In the table of `references/pdfs/06_certificate-expiry-what-to-do.pdf` p.1, `affiliationChanged` (spelled `affliationChanged` in the PDF) = `"Death" or "Moving abroad" (「死亡」又は「海外転出」)`, `cessationOfOperation` = `"Card loss" or "Moving abroad" (「カード紛失」又は「海外転出」)`, `Superseded` = `"Certificate renewal" (「証明書更新」)`, and `certificateHold` = `"Card loss" (「カード紛失」)`. Save the returned code as-is in the audit log, and output user-facing messages based on the categories in the table above.

## Call Design (timeout / retry / idempotency)

- [ ] **Timeout** — Set separate connection and read timeouts. Keep them within the overall TTL of the eKYC session (`ekyc-session-orchestration`).
- [ ] **Bounded Retry** — The query is a side-effect-free GET equivalent. Retry only on network errors, 5xx, or timeouts, using exponential backoff + a maximum number of times (e.g., 2-3 times). Do not retry on 4xx (bad request, authentication error) or definitive results like "Revoked" or "Expired".
- [ ] **Idempotency Key** — Attach an idempotency key (like Idempotency-Key, if the PF operator API supports it) per eKYC session to prevent double charging/double recording on retries.
- [ ] **Do not mutate results** — Once a definitive result (Revoked, Expired, Valid) is received, hold it as the final value for that session. Do not overwrite "Revoked" to "Valid" upon retry. Do not loosen the judgment via automatic fallback. Even if `certificateHold` (temporary suspension; theoretically can be lifted) is returned, finalize that eKYC session as fail-closed (rejected), and do not hold/re-query it later hoping it "might become valid".
- [ ] **Fail closed** — "Unverifiable" means "Not valid". On network outages, timeouts, HTTP 5xx, or reaching retry limits, never fail open (treat as valid); mark the session as `rejected` (aligned with `ekyc-session-orchestration`), and never advance to `completed` (even if routed to a separate manual-review queue, terminate the active JPKI session as `rejected`).
- [ ] **Receiving Reference ID** — Always receive and save the PF operator's response ID / reference ID / query date and time (see "Audit Log" below). Treat responses where these cannot be received as incomplete.
- [ ] **Replay Protection** — If the OCSP method supports nonces, attach a nonce per session and verify the nonce in the response (check if the PF operator API supports this).
- [ ] **Suppressing Duplicate Queries** — Do not query the same `(issuer DER, issuance number)` pair multiple times within the same session (for billing/rate-limit mitigation). Cache the result in the session.

## Audit Log

As **evidence of validity verification** for record preservation under the Act on Prevention of Transfer of Criminal Proceeds, save at least the following. **The retention period (verification records: 7 years from the contract end date, etc. "Creation and Preservation of Verification Records" in `honnin-kakunin-houhou`) and the method designation (in `honnin-kakunin-houhou` / `references/method-map.md`) are not asserted in this skill.**

**Save:**

- Validity verification result (Valid / Revoked / Expired / Unverifiable)
- Revocation reason/revocation reason code in case of revocation (the value returned by the PF operator as-is)
- Reference ID / Response ID of the PF operator
- Query date and time (with timezone)
- Verification method (CRL provision method / OCSP responder method). If CRL method, the reference time of the consulted CRL (e.g., `thisUpdate` / `nextUpdate`)
- CA generation and serial number pair (**`(issuer DER, issuance number)`** — prohibited for Art. 29 deemed SP operators; see note below) of the target electronic certificate
- eKYC session ID, corresponding result ID of signature verification (`signature-verification`)

**Do Not Save:**

- The electronic certificate itself (DER) / public key. Do not store them in the validity verification log (they are also never retained under the "Latest User Information (4 Attributes) Provision Service" per `doui-jouhou-kanri`), and normally discard them after use. Only when statutory evidence attachment is required (e.g., the separate 7-year confirmation record store for AML Act Method Ka [New Nu from April 2027], or the separate 3-year ledger/record store under Secondhand Articles Dealer Act Enforcement Ordinance Art. 15(3) Item 11 / Act Art. 18(1)) should they be retained in an isolated statute-specific store (`signature-verification` / `doui-jouhou-kanri` / `honnin-kakunin-houhou`).
- Personal number (My Number) (Do not keep without basis in the My Number Act. `kenmen-jikou-kakunin-ap`)
- PIN / private key (Never leaves the device in the first place. `ios-security`)
- Raw values of the four basic attributes (never store in the validity verification log; 4-attribute matching is a separate step)

For a named signature verifier, etc., the CA generation and issuance number (serial) pair `(issuer DER, issuance number)` may be saved to trace "which certificate was verified" later, separately from storing the certificate body (however, per `platform-jigyousha` [PDF 05 §4(2)ア(ｴ)], a deemed SP operator is prohibited from retaining the issuance number itself and should trace via the PF operator's opaque reference ID).

## References

PDFs under `references/pdfs/` are third-party works and are not shipped with the plugin. If a file is missing, run `bash references/refresh.sh` to download it (URLs and SHA256 are in `references/sources.md`).

- `references/jpki-introduction.ja.md` (§5.1 What is the validity of an electronic certificate, §5.1.1 Revocation conditions of electronic certificates [expiration, change of 4 basic attributes, death, etc. Revocation conditions differ between signing and user-authentication], §5.1.2 CRL provision method / OCSP responder method [CRL updated daily, OCSP updated every 15 minutes, matching with issuance number], §5.2 Types of electronic certificates, §8.2 Revocation information provision procedure flow for signature verifiers, etc.)
- `references/pdfs/04_jpki-platform-operator-system.pdf` (Platform operator system. Structure where PF operators maintain "systems for receiving/validity verification of electronic certificates" and private businesses use them, delegation of competent minister certification/notification to the agency, cost-sharing effect)
- `references/pdfs/05_private-sector-guidelines-v1.8.pdf` (Guidelines for Private Businesses Using the Public Personal Authentication Service Version 1.8, APPENDIX ① b / ② b — J-LIS does not provide revocation information for expired certificates, requiring private operators to verify validity periods; APPENDIX ① (ｱ) c [printed p.56] — digital signature verification of the CRL itself is mandatory)
- `references/pdfs/06_certificate-expiry-what-to-do.pdf` (Cases where electronic certificates are revoked and responses. (1) Change of name/address, etc. [only signing is revoked] (2) Death of the person, etc. [elimination of resident record: death, moving abroad, out of scope of Basic Resident Registration Act] (3) Request by the person [loss/theft of card, expiration date arrival, suspension of use due to My Number change, suspension of certificate use, private key leakage] (4) Expiration date arrival [in principle 5 years], Responses upon revocation [guide to procedure to confirm address/name, etc., resend updated signing certificate or recorded info from card-face input-assist AP], listing of revocation reason codes `affiliationChanged` / `cessationOfOperation` / `superseded` / `certificateHold`)
- `references/pdfs/29_guide-trustdock-jpki.pdf` (Configuration diagram from the SP operator's perspective. Your app/server -> PF operator's "service provider function" / "platform function" -> J-LIS server / Basic Resident Register Network System, revocation info check, sending data to be signed, acquisition of 4 basic attributes. Example of SP operator from 2017)
- Live URL: <https://www.digital.go.jp/policies/mynumber/private-business/jpki-introduction> (Digital Agency "Public Personal Authentication Service (JPKI)". §5 Authentication mechanism, validity verification methods. Retrieved 2026-09-08)
- Live URL: <https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/1f2fb150-febe-4bee-b691-f02f68c4e8d4/6e4fa365/20221219_private-businessjpki-introduction_outline_01.pdf> (Primary distributor of the "Cases where electronic certificates are revoked and responses" PDF = source of `references/pdfs/06_*`. Retrieved 2026-09-08)
- Ref URL: <https://www.j-lis.go.jp/jpki/minkan/procedure1_2_2.html> (J-LIS "Procedures when wishing to use certificate validity verification, etc. (private use)". 403 as of 2026-09-08, so referred via Digital Agency page. For procedure flow, see J-LIS document `20221027minkan.pdf` in `jpki-introduction.ja.md` §8.2)

(Note) Revocation reasons and reason codes are consolidated in PDF 06 which summarizes the primary descriptions. See `platform-jigyousha` for operator lists and implementation examples.

## Last Verified: 2026-12-07

## Unverified Items

- **The specific interface of the PF operator API** (endpoints, request/response formats, result code system for validity judgment, presence/absence of revocation reason codes, Idempotency-Key support, OCSP nonce support, response for "issuance number not in revocation info / out of query scope") varies by operator. This skill provides general design principles only. Check the specifications of your contracted PF operator.
- **Detailed profile specification definitions of revocation reason codes**. Visual inspection of `references/pdfs/06_certificate-expiry-what-to-do.pdf` p.1 confirms that `signing = × revoked` and `user-authentication = ○ valid` maps to "① Change of name, address, etc.", while both `× revoked` maps to ② death/moving abroad or ③ user suspension/loss, and the table maps `affiliationChanged` (spelled `affliationChanged` in the PDF) = `"Death" or "Moving abroad"`, `cessationOfOperation` = `"Card loss" or "Moving abroad"`, `Superseded` = `"Certificate renewal"`, and `certificateHold` = `"Card loss"`. However, strict CRL extension assignment rules and PF operator API return specifications should be confirmed in the Public Personal Authentication Service Profile Specifications / Revocation info provision procedure flow for signature verifiers, etc. (J-LIS `20221027minkan.pdf`) and your contracted PF operator's specifications.
- **Specifics of CRL update times** ("about once a day, exact time unverified". Common with unverified items in `platform-jigyousha`).
- **Exact rules for the validity period of signing certificates** (in principle 5 years, until the 5th birthday after issuance, relationship with card expiration date) are common with unverified items in `signature-verification`.
- **Recovery design after "Unverifiable"** (retry limits, possibility of fallback between CRL <-> OCSP, manual-review queue handoff or new-session retry procedures) depends on the PF operator's SLA and specifications.
- **How the validity verification evidence is treated as part of the verification record** (how to integrate it into the record, linking of reference IDs, necessity of attachment) depends on operations and PF operator specifications. The retention period is 7 years ("Creation and Preservation of Verification Records" in `honnin-kakunin-houhou`), and the method designation is in `honnin-kakunin-houhou` / `references/method-map.md`; they are not asserted in this skill.
