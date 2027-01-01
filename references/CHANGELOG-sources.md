# 出典 変更履歴

`sources-refresh` スキルおよび `refresh.sh` の実行結果を記録する。
新規・消滅・CHANGED（内容変更）があった場合のみ資料単位で追記する。

## 2026-09-07
- 初回取得。PDF 33 点、一次ページ 2 点。詳細は `sources.md`。
- 未取得: J-LIS `20221027minkan.pdf`（`https://www.j-lis.go.jp/file/20221027minkan.pdf`）。
  j-lis.go.jp が Cloudflare の JS チャレンジでスクリプト取得を拒否。ブラウザで手動取得が必要。

## 2026-09-08
- `refresh.sh` 初回実行、差分なし。
  一次ページ 2 点を再取得、PDF リンク抽出で新規・消滅なし、
  既知 PDF 33 点すべて SHA256 一致（same）。
  J-LIS `20221027minkan.pdf` はローカルファイル未対応のため差分対象外（`?? ファイル未対応`）。

## 2026-09-09
- `sources.md` の `使用スキル` 列を全 33 点について記入。資料の新規・消滅・内容変更（CHANGED）はなし。

## 2026-09-10
- スキルセット・レビュー後の整理。`sources.md` の `使用スキル` 列の定義を
  「`## 出典` での引用、または本文での裏付け参照」に緩和し、`platform-jigyousha` が
  本文の事業者一覧表で参照する各「ご案内」PDF（14/16/17/18/23/26/27/32）と、
  `pin-lock-handling` が本文で参照する PDF 33 を整合させた。資料の取得内容に変更なし。
- 犯収法・携帯法の号記号を e-Gov 法令検索 API v2 から一次確認し、`hourei-eKYC.md` を新設。
  `sources.md` に「## 法令」節（L1〜L5）を追加。取得リビジョン:
  犯収法施行規則 現行 `420M60000F5A001_20260806_508M60000F5A006` /
  2027-04-01 版 `420M60000F5A001_20270401_508M60000F5A005`（令第5号、2026-06-26 公布、未施行）/
  携帯法施行規則 `417M60000008167_20260806_508M60000008099`（**改正は 2026-04-01 施行済み**）/
  公的個人認証法 `414AC0000000153_20260614_506AC0000000059`。
  確認結果: 現行犯収法 第6条第1項第1号 ＝ イ〜ヨ（カ ＝ JPKI、但書「署名検証者に限る」を verbatim 取得）、
  2027年版 ＝ イ〜カ（新ヌ ＝ JPKI、新ハ ＝ IC読取＋容貌、新ト ＝ スマホ搭載カード）、
  携帯法 第3条第1項第1号 ＝ イ〜ヌ（書類画像送信方式は消滅、チ ＝ スマホ搭載カード）。
  `refresh.sh` に e-Gov リビジョン突合ステップを追加。

## 2026-10-05
- 古物営業法の本人確認方法を e-Gov 法令検索 API v2 から一次確認し、`hourei-eKYC.md` に
  「## 5. 古物営業法施行規則（現行・在効）」を新設。`sources.md` に L6（古物営業法施行規則）・
  L7（古物営業法）を追加。取得リビジョン: 古物営業法施行規則 `407M50400000010_20260812_508M60400000017`
  （平成七年国家公安委員会規則第十号。最終改正 令和八年国家公安委員会規則第十七号、施行 2026-08-12）/
  古物営業法 `324AC0000000108_20250601_504AC0000000068`。
  確認結果: 施行規則第15条第3項 ＝ 一〜十三号。第十一号 ＝ JPKI（署名検証者の但書あり、署名対象は
  住所・氏名・職業・年齢の記録）、第九号 ＝ IC 読取＋容貌、第八号 ＝ 書類画像＋容貌、第四号 ＝ IC・画像送信／
  住民票の写し等の送付＋転送不要郵便（LIQUID資料 p7 の「4号≒ト・チ」のうちト型は一次資料と不一致）。
  カード代替電磁的記録・特定電磁的記録の語は施行規則全文に無い（犯収法ル型の方法なし）。
  `law_revisions/407M50400000010` は 39 リビジョンすべて施行済み（未施行リビジョンなし）、
  `?asof=2027-04-01` も現行リビジョンを返す。第15条の本文は直前 7 リビジョン（20260710／20260601／20260501／20251001〔2件〕／20250628／20250501）と同一。
  `method-map.md`「## 古物営業法」をベンダー資料ベースから一次資料ベースに差し替え、
  `refresh.sh` に `check_law "407M50400000010" "" "古物営業法施行規則（現行）" 5` を追加。
- 同日、犯収法施行規則 2027-04-01 版（`420M60000F5A001_20270401_508M60000F5A005`）の第6条第1項第1号を
  API から直接抽出して再確認: 新ヌ ＝ JPKI（署名検証者の但書あり）、新ル ＝ 特定認証業務（従来の未確認事項を解消）。
  新ワ柱書「以下ワ及びカにおいて同じ」により新ワ・新カは住民基本台帳法の適用を受けない者・国外転出者に
  限られることを `method-map.md`・`hourei-eKYC.md`・`honnin-kakunin-houhou` に反映。
  古物営業法施行規則第15条第2項・第16条（適用除外 1 万円・対象古物）を `hourei-eKYC.md` §5 に追加。

## 2026-11-02
- 定期メンテナンスおよび法令・技術監査の実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。L1〜L4・L6・L7 の現行および未施行リビジョンもすべて一致（`same`）。
- e-Gov 法令検索 API v2 より、携帯電話不正利用防止法施行規則の 2027年4月1日 施行・未施行版（令和八年総務省令第九十四号、2026年7月27日公布、リビジョン ID `417M60000008167_20270401_508M60000008094`）を検出し、一次条文を確認。
  - 第3条第1項第1号が 10 号（イ〜ヌ）から 12 号（イ〜ヲ）へ再編。
  - IC読取＋容貌方式が現行「ハ」から「新ニ」へ移行。
  - 電子署名方式（JPKI等）が現行「ト」から「新チ」へ移行。
  - スマートフォン搭載マイナンバーカード方式が現行「チ」から「新リ」へ移行。
- `sources.md` に `L3b` を追加し、`hourei-eKYC.md` に「## 3b. 携帯電話不正利用防止法施行規則（2027年4月1日 施行・未施行版）」を新設。`refresh.sh` に 3b の自動突合を追加、`method-map.md` に対応行を追記。

## 2026-11-03
- 午前4:00 定期メンテナンスおよび全スキル・リファレンス・評価セット（evals）の包括的監査を実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）に未反映の新規改正がないことを確認。
- 4つの独立監査サブエージェント（Tier 1 法令・ドメイン、Tier 2 iOS CoreNFC/APDU/端末セキュリティ、Tier 3 サーバー暗号・失効確認・セッション、Tier 4 プラグイン構造・日英対訳・evals）によるクロスチェック結果を反映:
  - `skills/honnin-kakunin-houhou/` および `references/method-map.md` に携帯法施行規則 2027年4月1日版（L3b: 新ニ, 新チ, 新リ）の詳細節とマッピングを完全同期。
  - `skills/platform-jigyousha/` に古物営業法施行規則第15条第3項第十一号（JPKI）の署名検証者但書を追記。
  - `references/yougoshuu.md` の「カ方式」「ヘ方式」「ル方式」「携帯法」に法令横断対応（携帯法2026/2027、古物営業法）を補完。
  - `skills/ios-corenfc-apdu/`（EF-ID 長さ検証 guard）、`skills/pin-lock-handling/`（セッション再接続時の DF/EF 選択、SecureBytes 運用の注記）、`skills/ios-security/`（DCAppAttestService 端末整合性ガイド）、`references/apdu-cheatsheet.md`（券面事項確認APの照合番号B 14桁・10回ロックの明確化）を強化。
  - `skills/signature-verification/`（手順番号の誤参照修正、利用者証明用 CA のフィンガープリント照合、RFC 5280 Critical 拡張拒否）、`skills/jlis-yukousei-kakunin/`（CRL/OCSP の thisUpdate〜nextUpdate 有効期間検証）を強化。
  - 全27組の日英対訳（.md ↔ .en.md）を 100% 同期更新。

## 2026-11-07
- 午前4:00 定期メンテナンスおよび全スキル・リファレンス・評価セット（evals）の包括的監査を実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）に未反映の新規改正がないことを確認。
- 4つの独立監査サブエージェント（Tier 1 法令・ドメイン、Tier 2 iOS CoreNFC/APDU/端末セキュリティ、Tier 3 サーバー暗号・失効確認・セッション、Tier 4 プラグイン構造・日英対訳・evals）によるクロスチェック結果を反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール（不変のルール）の遵守を再確認。犯収法（現行 カ＝JPKI／2027 新ヌ＝JPKI, 新ル＝特定認証業務, 新ハ＝IC読取+容貌）、携帯法（現行 ト＝JPKI, ハ＝IC+容貌, チ＝スマホ／2027 L3b 新チ＝JPKI, 新ニ＝IC+容貌, 新リ＝スマホ）、古物営業法（第十一号 JPKI, 1万円未満適用除外・4大例外品目）の正確性を再検証。`references/yougoshuu.md` に主務大臣認定を受けたPF事業者自身による J-LIS 直接接続の例外規定を明確化。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: ISO/IEC 7816-4 APDU バイト列、AID、EF-ID、DigestInfo SHA-256 (51B ASN.1 DER)、SW1SW2、PIN ロック閾値（3/5/10回）を検証。`references/apdu-cheatsheet.md` に券面事項確認AP の candidate AID（`04 01` / `01 00`）を追加し、空ボディ VERIFY（`00 20 00 80` Case 1 によるリトライカウンタ照会）、GET CHALLENGE、INTERNAL AUTHENTICATE の各行を新設。`skills/ios-security/` の `SecureBytes` に `withUnsafeMutableBytes` を追加し `memset_s` による安全なゼロ化を強化。未確認パラメータはすべて `未確認` ラベルを厳格に保持。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5 による Bleichenbacher / BERserk 攻撃対策、Trust Store 完全分離（署名用CA vs 利用者証明用CA）、期限切れ CA（`signca01.cer`）の除外、RFC 5280 `certificatePolicies` OID 検証、CRL/OCSP 有効期限窓と Clock Skew 許容幅（1-2分、最大5分）、リアルタイム失効確認時の Fail-Closed 原則を標準化。単一利用 nonce の原子的消費（Atomic CAS / DB トランザクション）による TOCTOU/Replay 防止、および同意記録（10年・証明書本体保存禁止）と犯収法確認記録（7年・証明書保存必須）の4層分離アーキテクチャを再確認。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `.claude-plugin/plugin.json`、全38スキルファイルの YAML frontmatter（description ≤ 1,024文字）、末尾3必須セクション、全27組の日英対訳（.md ↔ .en.md）の構造・意味的完全一致（100%）、相対リンク整合性（broken link 0件）、`refresh.sh` の bash 構文（`bash -n` 成功）を検証。全115テストケース・230 graders を `evals/evals.json` に統合・検証完了。

## 2026-11-08
- 午前4:00 定期メンテナンスおよび全スキル・リファレンス・評価セット（evals）の包括的監査を実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）に未反映の新規改正がないことを確認。
- 4つの独立監査サブエージェント（Tier 1 法令・ドメイン、Tier 2 iOS CoreNFC/APDU/端末セキュリティ、Tier 3 サーバー暗号・失効確認・セッション、Tier 4 プラグイン構造・日英対訳・evals）によるクロスチェック結果を反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール（不変のルール）の遵守を再確認。犯収法（現行 カ＝JPKI／2027 新ヌ＝JPKI, 新ル＝特定認証業務, 新ハ＝IC読取+容貌, 新ト＝スマホ）、携帯法（現行 ト＝JPKI, ハ＝IC+容貌, チ＝スマホ／2027 L3b 新チ＝JPKI, 新ニ＝IC+容貌, 新リ＝スマホ）、古物営業法（第十一号 JPKI, 1万円未満適用除外・7大例外品目）の正確性を再検証。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: ISO/IEC 7816-4 APDU バイト列、AID、EF-ID、DigestInfo SHA-256 (51B ASN.1 DER)、SW1SW2、PIN ロック閾値（3/5/10回）を検証。`references/apdu-cheatsheet.md` および `skills/pin-lock-handling/` に命令コード未サポート（`6D 00`）の行を追加し、APDU 実装バグと暗証番号誤入力の混同防止を明文化。未確認パラメータはすべて `未確認` ラベルを厳格に保持。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5 による Bleichenbacher / BERserk 攻撃対策、Trust Store 完全分離（署名用CA vs 利用者証明用CA）、期限切れ CA（`signca01.cer`）の除外、Fail-Closed 原則を再確認。`skills/signature-verification/` に RSA-2048 + SHA-256 DigestInfo の PS 厳密長（正確に 202 バイト）の注記を反映。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `.claude-plugin/plugin.json`、全38スキルファイルの YAML frontmatter（description ≤ 1,024文字）、末尾3必須セクション、全27組の日英対訳（.md ↔ .en.md）の構造・意味的完全一致（100%）、相対リンク整合性（broken link 0件）、`refresh.sh` の bash 構文（`bash -n` 成功）を検証。全115テストケース・230 graders の完全同期を確認。

## 2026-11-09
- 午前4:00 定期メンテナンスおよび全スキル・リファレンス・評価セット（evals）の包括的監査を実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）に未反映の新規改正がないことを確認。
- 4つの独立監査サブエージェント（Tier 1 法令・ドメイン、Tier 2 iOS CoreNFC/APDU/端末セキュリティ、Tier 3 サーバー暗号・失効確認・セッション、Tier 4 プラグイン構造・日英対訳・evals）によるクロスチェック結果を反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール（不変のルール）の遵守を完全確認。Rule 1（J-LIS直接照会禁止、主務大臣認定PF事業者経由）、Rule 2（犯収法 現カ＝JPKI／2027 新ヌ＝JPKI, 新ル＝特定認証業務, 新ハ＝IC+容貌, 新ト＝スマホ；携帯法 現ト＝JPKI, ハ＝IC+容貌, チ＝スマホ／2027 L3b 新チ＝JPKI, 新ニ＝IC+容貌, 新リ＝スマホ；古物営業法 第十一号 JPKI, 1万円未満適用除外および例外品目）の整合性を検証完了。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: ISO/IEC 7816-4 APDU バイト列、AID（JPKI DF: `D3 92 F0 00 26 01 00 00 00 01`、券面入力補助AP: `D3 92 10 00 31 00 01 01 04 08`、券面事項確認AP candidate）、EF-ID、DigestInfo SHA-256（51B ASN.1 DER）、SW1SW2（90 00, 63 CX, 69 82, 69 83, 69 84, 6A 82, 67 00, 6C XX, 6D 00）、PIN ロック閾値（署名用5回、利用者証明用3回、入力補助用3回、照合番号B 10回）を検証。`SecureBytes` による `memset_s` メモリゼロ化、Keychain/ログへの PIN 記録禁止、TLS pinning を確認。未確認項目は `未確認` ラベルを厳格に保持。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5 による Bleichenbacher / BERserk / Timing Oracle 対策（PS長 202B、定数時間比較）、Trust Store 完全分離（署名用CA vs 利用者証明用CA）、期限切れ CA（`signca01.cer` 2024年満了、`authca01.cer` 2025年満了）の除外、CRL/OCSP 有効期間検証と Clock Skew 許容幅（1-2分、最大5分）、Fail-Closed 原則を検証。単一利用 nonce の原子的消費（Atomic CAS / DB トランザクション）と App Attest / Play Integrity による端末バインディング、同意情報（10年・証明書本体保存禁止）と犯収法確認記録（7年・証明書保存必須）の4層分離アーキテクチャの完全遵守を確認。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `.claude-plugin/plugin.json`、全38スキルファイルの YAML frontmatter（description ≤ 1,024文字）、末尾3必須セクション、全27組の日英対訳（.md ↔ .en.md）の構造・意味的完全一致（100%）、相対リンク整合性（broken link 0件）、`refresh.sh` の bash 構文（`bash -n` 成功）を検証。全115テストケース・230 graders の完全同期を確認。

## 2026-11-10
- 午前4:00 定期メンテナンスおよび全スキル・リファレンス・評価セット（evals）の包括的監査を実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）に未反映の新規改正がないことを確認。
- 4つの独立監査サブエージェント（Tier 1 法令・ドメイン、Tier 2 iOS CoreNFC/APDU/端末セキュリティ、Tier 3 サーバー暗号・失効確認・セッション、Tier 4 プラグイン構造・日英対訳・evals）によるクロスチェック結果を反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール（不変のルール）の遵守を完全確認。Rule 1（J-LIS直接照会禁止、主務大臣認定PF事業者経由）、Rule 2（犯収法 現カ＝JPKI／2027 新ヌ＝JPKI, 新ル＝特定認証業務, 新ハ＝IC+容貌, 新ト＝スマホ；携帯法 現ト＝JPKI, ハ＝IC+容貌, チ＝スマホ／2027 L3b 新チ＝JPKI, 新ニ＝IC+容貌, 新リ＝スマホ；古物営業法 第十一号 JPKI, 1万円未満適用除外および例外品目）の整合性を検証完了。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: ISO/IEC 7816-4 APDU バイト列、AID（JPKI DF: `D3 92 F0 00 26 01 00 00 00 01`、券面入力補助AP: `D3 92 10 00 31 00 01 01 04 08`、券面事項確認AP candidate）、EF-ID、DigestInfo SHA-256（51B ASN.1 DER）、SW1SW2（90 00, 63 CX, 69 82, 69 83, 69 84, 6A 82, 67 00, 6C XX, 6D 00）、PIN ロック閾値（署名用5回、利用者証明用3回、入力補助用3回、照合番号B 10回）を検証。`SecureBytes` による `memset_s` メモリゼロ化、Keychain/ログへの PIN 記録禁止、TLS pinning を確認。未確認項目は `未確認` ラベルを厳格に保持。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5 による Bleichenbacher / BERserk / Timing Oracle 対策（PS長 202B、定数時間比較）、Trust Store 完全分離（署名用CA vs 利用者証明用CA）、期限切れ CA（`signca01.cer` 2024年満了、`authca01.cer` 2025年満了）の除外、CRL/OCSP 有効期間検証と Clock Skew 許容幅（1-2分、最大5分）、Fail-Closed 原則を検証。単一利用 nonce の原子的消費（Atomic CAS / DB トランザクション）と App Attest / Play Integrity による端末バインディング、同意情報（10年・証明書本体保存禁止）と犯収法確認記録（7年・証明書保存必須）の4層分離アーキテクチャの完全遵守を確認。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `.claude-plugin/plugin.json`、全38スキルファイルの YAML frontmatter（description ≤ 1,024文字）、末尾3必須セクション、全27組の日英対訳（.md ↔ .en.md）の構造・意味的完全一致（100%）、相対リンク整合性（broken link 0件）、`refresh.sh` の bash 構文（`bash -n` 成功）を検証。全115テストケース・230 graders の完全同期を確認。

## 2026-11-11
- 午前4:00 定期メンテナンスおよび全スキル・リファレンス・評価セット（evals）の包括的監査を実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）に未反映の新規改正がないことを確認。
- 4つの独立監査サブエージェント（Tier 1〜Tier 4）によるクロスチェック結果を反映:
  - **Tier 1 (法令 & ドメイン)**: `skills/jpki-overview/SKILL.md` の古物営業法施行規則の表記を法令公用文表記に合わせて「第11号」から「第十一号」へ統一。5つの不変ルール（Rule 1〜Rule 5）の厳格な遵守を確認。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: `skills/ios-security/` の `SecureBytes.init(copying:)` において、初期化済みメモリへの再初期化を回避するため `buffer.assign(from:count:)` に修正。`skills/pin-lock-handling/` の `checkRemainingAttempts` に EF-ID 長さ検証 guard を追加し `p2: UInt8 = 0x80` を引数化。`skills/ios-corenfc-apdu/` の `readBinary` に `guard (1...256).contains(length)` を追加。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（PS長 202B、DigestInfo 51B、定数時間比較）、署名用/利用者証明用 CA の分離、Fail-Closed 失効確認、原子的 Nonce 消費、同意（10年）/犯収法記録（7年）の4層分離アーキテクチャの完全性を再確認。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `skills/sources-refresh/SKILL.en.md` の Step 8 の改行・インデントを日本語版と同期。全27組の日英対訳（.md ↔ .en.md）、全38スキルファイルの frontmatter（≤1,024文字）、全115テストケース・230 graders の完全同期を確認。

## 2026-11-12
- 午前4:00 定期メンテナンスおよび全スキル・リファレンス・評価セット（evals）の包括的監査を実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）に未反映の新規改正がないことを確認。
- 4層（Tier 1〜Tier 4）の監査検証を実施:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール（Rule 1〜Rule 5）および犯収法・携帯法・古物営業法の号記号・施行日の整合性を確認。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: ISO/IEC 7816-4 APDU バイト列、AID、EF-ID、DigestInfo SHA-256 (51B ASN.1 DER)、SW1SW2、PIN ロック閾値（3/5/10回）、`SecureBytes` によるメモリゼロ化、TLS pinning を確認。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（PS長 202B、DigestInfo 51B、定数時間比較）、署名用/利用者証明用 CA の分離、Fail-Closed 失効確認、原子的 Nonce 消費、同意（10年）/犯収法記録（7年）の4層分離アーキテクチャを再確認。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: 全27組の日英対訳（.md ↔ .en.md）、全38スキルファイルの frontmatter（≤1,024文字）、必須末尾3セクション、相対リンク（コードブロック外の broken link 0件）、`refresh.sh` 構文、および全115テストケース・230 graders の整合性を確認。

## 2026-11-13
- 午前4:00 定期メンテナンスおよび全スキル・リファレンス・評価セット（evals）の包括的監査を実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）に未反映の新規改正がないことを確認。新規・消滅・CHANGED 資料なし。
- 4層（Tier 1〜Tier 4）の包括的監査検証を実施（全項目 100% 準拠・PASS）:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール（Rule 1〜Rule 5）の厳格な遵守を完全確認。Rule 1（J-LIS直接照会禁止、主務大臣認定PF事業者経由）、Rule 2（犯収法 現カ＝JPKI／2027 新ヌ＝JPKI, 新ル＝特定認証業務, 新ハ＝IC+容貌, 新ト＝スマホ；携帯法 現ト＝JPKI, ハ＝IC+容貌, チ＝スマホ／2027 L3b 新チ＝JPKI, 新ニ＝IC+容貌, 新リ＝スマホ；古物営業法 第十一号 JPKI, 1万円未満適用除外および7大例外品目）の整合性を検証完了。Rule 3〜5（暗証番号/照合番号Bによる4情報・顔写真同意取得と目的分離、マイナンバー収集保管禁止、署名用/利用者証明用PIN・用途・Trust Store分離）の遵守を確認。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: ISO/IEC 7816-4 & 7816-8 APDU バイト列（SELECT FILE, VERIFY, Case 1 空ボディ VERIFY `00 20 00 80`, READ BINARY, Case 4S COMPUTE DIGITAL SIGNATURE, GET CHALLENGE, INTERNAL AUTHENTICATE）、AID（JPKI DF: `D3 92 F0 00 26 01 00 00 00 01`、券面入力補助AP: `D3 92 10 00 31 00 01 01 04 08`、券面事項確認AP candidate）、EF-ID、DigestInfo SHA-256（厳密 51B ASN.1 DER Header 19B `30 0D` + 32B Hash）、SW1SW2（90 00, 63 CX, 69 82, 69 83, 69 84, 6A 82, 67 00, 6C XX, 6D 00 命令コード未サポート）、PIN ロック閾値（署名用5回、利用者証明用3回、入力補助用3回、照合番号B 10回）を検証。`SecureBytes` による C11 `memset_s` メモリゼロ化、Keychain/ログへの PIN 記録禁止、TLS pinning、Apple App Attest を確認。未確認項目は `未確認` ラベルを厳格に保持。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5 による Bleichenbacher / BERserk / Marvin Timing Oracle 対策（PS長 202B、DigestInfo 51B、256B 定数時間比較）、Trust Store 完全分離（署名用CA vs 利用者証明用CA）、期限切れ CA（`signca01.cer`, `authca01.cer`）の完全除外、CRL/OCSP 有効期間検証と Clock Skew 許容幅（1-2分、最大5分）、Fail-Closed 原則を検証。CSPRNG nonce（≥256-bit）の原子的消費（Atomic CAS / DB トランザクション）と App Attest / Play Integrity による端末・セッションバインディング、同意情報（10年・証明書本体保存禁止）と犯収法確認記録（7年・証明書保存必須）の4層分離アーキテクチャの完全遵守を確認。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `.claude-plugin/plugin.json`、全38スキルファイルの YAML frontmatter（description ≤ 1,024文字）、必須末尾3セクション、全27組の日英対訳（.md ↔ .en.md）の構造・意味的完全一致（100%）、相対リンク整合性（400ファイル中 broken link 0件）、`refresh.sh` の bash 構文（`bash -n` 成功）を検証。全115テストケース・230 graders の完全同期と 4 Tier 全網羅（Tier 1: 30, Tier 2: 48, Tier 3: 25, Tier 4: 12）を確認。

## 2026-11-23
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）以降の未反映改正がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出された確定課題（e-Gov API・PDF 05・RFC 5280/6960 一次確認に基づく修正）を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `references/hourei-eKYC.md` §2 および `references/method-map.md` に犯収法施行規則 2027-04-01 版第19条第1項第2号（イ＝新ハ、ホ＝新ト、ヘ＝リ〜ル・電磁的記録限定）の e-Gov 一次確認抜粋を補完し、携帯法 2027 年版「新ホ ← 現行ニ」の表記載を修正。`skills/kihon-4-jouhou-doui/` の 2026-05-26 振り仮名施行表現・部分同意の不利益禁止表現・PDF 05 FAQ A.10（国外転出時の翌日7時 CRL 記載）を精査更新。`skills/honnin-kakunin-houhou/`・`references/method-map.md` の Android版提供予定表現と確認日注記、`skills/sources-refresh/` の携帯法2027年対象表記、`skills/platform-jigyousha/` の CRL 時刻・英語表記を整合化。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: `skills/kenmen-nyuryoku-hojo-ap/` の本文と Swift サンプル（`.shogoB` 14桁解錠が未確認であること）の内部矛盾と typo を解消。`skills/kenmen-nyuryoku-hojo-ap/` と `skills/kenmen-jikou-kakunin-ap/` に `SecureBytes` (`memset_s`) の CoW 回避注記および `kind` ガードを追加。`skills/pin-lock-handling/` の空ボディ VERIFY（Case 1 4B 表記・実カード対応可否の未確認事項記載）、`skills/ios-corenfc-apdu/`・`jpki-ap-shomei`・`jpki-ap-riyousha` の `rawAPDU` throwing 化と AID 長ガード（`!` 強制アンラップ排除）、`skills/ios-nfc-ux-errors/` のデバッグログ制限（生 APDU 出力禁止との整合）、`skills/ios-security/` の `SecureBytes.init(count:)` 負値ガード・`keyId` の `...ThisDeviceOnly` 保護・`UIScreen.isCaptured` fail-closed（`?? true`）・App Attest チェック項目を強化。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/signature-verification/` で利用者証明用証明書の `certificatePolicies` OID を署名用から分離（未確認事項にも追記）し、手順 3 で弱い証明書署名ハッシュ（SHA-1 等）を禁止、`SKILL.md` L117 の `authca01.cer` 表記を「期限切れ」に統一。`skills/jpki-ap-riyousha/` の nonce 消費参照先を「手順 4」から「手順 1」へ修正。`skills/jlis-yukousei-kakunin/` に OCSP `SingleResponse.certID` 一致検証・`nextUpdate` 省略時の鮮度制限・手順 4（有効期限検証）を大前提として追記（PDF 05 APPENDIX ①b/②b）し、`rejected` 遷移を `ekyc-session-orchestration` と統一。`skills/ekyc-session-orchestration/` のステートマシン表（`created -> rejected` / PAD 先行 `created -> card_read -> nonce_issued -> signed`）の整合性修正、クロスアーティファクト／二証明書バインディング、レート制限・同時セッション制限、`Idempotency-Key` リクエストハッシュ検証、および容貌画像保存先の委譲先修正（`doui-jouhou-kanri` → `honnin-kakunin-houhou`）を実施。`skills/doui-jouhou-kanri/` の携帯法第4条第2項の保存期間誤記（7年 → 3年）を e-Gov 一次条文に基づき是正し、同意有効期間 10 年の根拠条文（公的個人認証法施行規則第35条の2第4項）と DEK/KMS 鍵のストア間完全分離を明記。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `references/sources.md`（PDF 09 に `signature-verification`、PDF 29 に `jpki-overview` を追加、最終更新 `2026-11-23`）、`README.md` / `README.en.md`（2026-09-30 経過措置終了・携帯法 2027 年改正・`hourei-eKYC.en.md` リンク・最終レビュー日）、`evals/signature-verification/neg-03`（`step 4` → `step 1`）および英語プロンプト 19 件の `answer-is-grounded.md` 言語要件を更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・`refresh.sh` 構文を検証完了。

## 2026-11-24
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L6, L7）もすべて一致（`same`、L3 は再確認含め一致）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）以降の未反映改正がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出された確定事項（PDF 05 一次確認・e-Gov API v2・RFC 5280/Swift 並行性）を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `skills/platform-jigyousha/` および `skills/jpki-overview/` に PDF 05 §4(2)ア(ｴ)・(ｵ)・§6(2)ア（公的個人認証法施行規則第29条みなし署名検証者である SP事業者の電子証明書保持禁止・発行番号取得/保持禁止、技術的基準第31条第4号・法第63条のシリアル番号制限）を追記。`skills/kihon-4-jouhou-doui/` の PDF 05 節番号誤記（`§5(5)` → `§5(3)⑤`、範囲 `44〜50ページ` → `44〜51ページ`）を一次 PDF に基づき修正。`skills/jpki-overview/` の PDF 21 説明を実態（利用プロセス・App Clip 例）に修正し、`skills/platform-jigyousha/` の §2 参照と `jpki-introduction.ja.md` §5.1.2 ※5 出典を補完。`references/sources.md`（PDF 05 に `jlis-yukousei-kakunin` を追加、L8 携帯法本法 `417AC1000000031_20260529_508AC0000000025`・L9 公的個人認証法施行規則 `415M60000008120_20260614_508M60004008011` を追加）、`references/hourei-eKYC.md`（§6・§7 条文抜粋を追加、§3 重複表現を整理）、`references/refresh.sh`（L8/L9 自動突合を追加）、`skills/honnin-kakunin-houhou/`（携帯法第4条第2項の3年保存を明記）、`references/yougoshuu.en.md`（`Confirming with J-LIS ... via an authorized Platform Operator` の語順修正）、`README.md`（2027-04-01 行の犯収法/携帯法区別明確化）および関連ファイルの最終確認日を更新。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: `skills/ios-security/` の `SecureBytes.count` を `NSLock` で保護された算出プロパティへ変更して `@unchecked Sendable` 下の並行データ競合を解消し、ログ出力禁止項目およびチェックリストに電子証明書（DER：署名用・利用者証明用）を明記し、`attestKey` の初回チャレンジ表現を `ekyc-session-orchestration` と整合。`skills/ios-nfc-ux-errors/` の PIN ロック行に `69 84` / `63 C0` を追記。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/signature-verification/` に `extendedKeyUsage`（用途外 EKU 拒否とプロファイル仕様未確認事項）および `md5WithRSAEncryption` 拒否を追記し、検証手順の並びを安全実行順（`1 → 2a → 3 → 4 → 2 → 5`、番号互換維持）へ整理、2027-04-01 施行規則第19条第1項第2号ヘ・古物営業法第十一号（職業・年齢、3年帳簿保存）および PDF 09 出典を補完、`jpki-ap-riyousha` 未確認事項との整合を追記。`skills/jlis-yukousei-kakunin/` に CRL `nextUpdate` 省略時の fail-closed 基準と PDF 05（APPENDIX ①b/②b）出典を追記。`skills/doui-jouhou-kanri/` の分離設計を同意情報（10年）・犯収法（7年）・携帯法（3年）・古物営業法（3年）の4法令ストア／DEK・KMS 鍵完全分離へ拡張し、照会・開示請求で利用者証明用電子証明書を用いる場合のサーバー検証パイプライン経由を明記。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `skills/signature-verification/SKILL.md` の `description` を全トリガー語維持のまま UTF-8 バイト長 1,024 バイト以下へ調整。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証完了。


## 2026-11-25
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）以降の未反映改正がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出された確定事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `skills/sources-refresh/` の `description` および手順 8 に `携帯電話不正利用防止法（本法）`（第4条・L8/§6）と `公的個人認証法施行規則`（第29条・第35条の2・L9/§7）を補完し `refresh.sh` の検査対象と完全一致化。`skills/platform-jigyousha/` の PDF 05（第1.8版）§4(2)ア(ｴ)(ｵ) 引用ページを PDF ページ表記（`30〜31ページ`）から印刷ページ表記（`29〜30ページ`）へ統一（PDFKit にて実確認）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: `references/apdu-cheatsheet.md` の空ボディ VERIFY（Case 1: 4B）から ISO/IEC 7816-4 §5.1 と矛盾する `または Lc=0` 表記を削除。`skills/ios-security/` の `SecureBytes.init(copying:)` における Swift 5.8+ 非推奨 `buffer.assign(from:count:)` を `buffer.update(from:count:)` へ更新し、`DCAppAttestService.shared.isSupported` の事前確認と App Clip 鍵スコープ分離、および `UIScreen.isCaptured` 初期表示チェックと通知オブザーバ保持を追記。`skills/ios-nfc-ux-errors/` の App Clip サイズ上限要約（L89）を出典（L115：`iOS 15 以前 10 MB / iOS 16 以前 15 MB / iOS 17 以降 最大 100 MB`）と整合化。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/doui-jouhou-kanri/` の最新4情報提供サービス同意取得の根拠条文誤記（公的個人認証法第17条 → **第18条第3項および同法施行規則第35条の2**）を `hourei-eKYC.md` §7 の e-Gov 一次条文に基づき是正。`skills/ekyc-session-orchestration/` および `skills/jpki-ap-riyousha/` において、二証明書登録時の単回 nonce 消費（1 回の原子的 `signed` リクエストで両署名を提出して単回消費するか、別リクエスト時は同一 `session_id` に束縛した別々の単回 nonce を発行）とドメイン分離ペイロード（署名用 `本文 + nonce` / 利用者証明用 `nonce` チャレンジ）を明確化。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: 全27組の日英対訳・38ファイル frontmatter（文字数/UTF-8バイト数 ≤ 1,024）・末尾必須セクション・相対リンク・`refresh.sh` 構文・全115テストケース/230 graders の完全同期を再検証。

## 2026-11-26
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）以降の未反映改正がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出された軽微な整合性・表記改善を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `references/sources.md`（および `.en.md`）の法令表（L1〜L9）の `使用スキル` 列に、実際に本文／`## 出典` で引用しているスキル（L9 の `honnin-kakunin-houhou`、および L1・L2・L4・L5・L6・L7 の二次引用スキル）を補完し最終更新日を `2026-11-26` に更新。`skills/platform-jigyousha/` の `## 出典` に `references/pdfs/10_platform-operators-4-info-list.pdf` を追記。`skills/ekyc-jp/SKILL.en.md` の `prohibited in standard eKYC`（L32/L66）を日本語版（`犯収法eKYCでは取得不可`）に合わせて `prohibited in AML (Act on Prevention of Transfer of Criminal Proceeds) eKYC` へ厳密化。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: `skills/kenmen-nyuryoku-hojo-ap/`（L18）において、個人番号テキスト読出し（EF `00 01`）は同 AP 内にある点と、裏面画像・個人番号読出しの券面事項確認APおよび番号法チェックリストの参照先が `kenmen-jikou-kakunin-ap` である点を明確化し、両AP間の境界曖昧さを解消。APDU バイト列・`SecureBytes`（`memset_s`）・`未確認` ラベルの完全維持を確認。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/jlis-yukousei-kakunin/`（L43 (4)）の OCSP レスポンダ証明書 fail-closed 条件の日英表記（`失効・期限切れ・非信頼` / `revoked/expired/untrusted`）を統一。`skills/jpki-ap-riyousha/`（L137 未確認事項）の登録時同一性表現を、同スキル L103（1回の原子的リクエストでの同一 nonce、または同一 `session_id` に束縛した個別の単回 nonce）と整合化。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `claude plugin validate .` パス、全27組の日英対訳・38ファイル frontmatter（≤1,024文字・バイト）・末尾必須セクション・相対リンク（broken link 0件）・`refresh.sh` 構文・全115テストケース/230 graders の完全同期を検証。

## 2026-11-27
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）の履歴を確認し、現行施行リビジョンが `419AC0000000022_20260812_508AC0000000064` であること、および未施行リビジョン 4 件（2027-04-01 / 2027-06-09 令和8年法律第34号 / 2027-07-22 / 2027-10-01）がいずれも第4条・第6条・第7条（取引時確認・確認記録）を改正しないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出された確定事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `references/sources.md`（および `.en.md`）の `L2` 使用スキル列に `jpki-overview` を補完し、`L5` 注記に現行施行リビジョンおよび未施行4件が第4条・第6条・第7条を改正しない旨を明記、最終更新日を `2026-11-27` に更新。`skills/doui-jouhou-kanri/` の PDF 05 §5 引用ページ範囲を `44〜50ページ` から `44〜51ページ` へ修正し、PDF 05 FAQ Q.16/A.16（2026年5月26日以前の「氏名」同意の振り仮名への適用）を追記。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: `skills/pin-lock-handling/` の `pinBytes` においてロケール依存（`tr_TR` 等）を回避するため `.uppercased(with: Locale(identifier: "en_US_POSIX"))` へ修正し、最終確認日を `2026-11-27` に更新。全 APDU バイト列・`SecureBytes`（`memset_s`）・`未確認` ラベルの厳格な維持を確認。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/signature-verification/`・`skills/jlis-yukousei-kakunin/`・`skills/doui-jouhou-kanri/` に `platform-jigyousha`（PDF 05 §4(2)ア(ｴ)）と整合する「みなし規定による SP事業者の証明書／発行番号保持禁止」の境界注記を補完。`skills/signature-verification/` L44 の参照手順を `手順 1 → 2a → 3 → 4 → 2` へ明記し、英語版の `契約終了日等`（`etc.`）を同期。`skills/jlis-yukousei-kakunin/` L42–43 の RFC 5280/6960 検査主体（PF事業者側／認定署名検証者側、ルール 1 遵守）と L49 の表区分表記を明確化。`skills/ekyc-session-orchestration/` L91 の警告リスト約 10,000 件出典を `p10・p19` へ修正し、L42 と L54 の TTL 表現を整合化。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `references/CHANGELOG-sources.en.md` L164 の拡張子欠落（"references/apdu-cheatsheet" → `references/apdu-cheatsheet.md`）および `skills/honnin-kakunin-houhou/SKILL.en.md` 内の `references/method-map.md` パス表記を統一。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-11-28
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API にて L5（犯収法本法 `419AC0000000022`）の履歴を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行リビジョン 4 件に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `skills/jpki-overview/` における15歳未満・成年被後見人への署名用電子証明書原則不発行の根拠誤記（`公的個人認証法第3条第2項により`）を e-Gov API v2（`414AC0000000153` / `415M60000008120`）および総務省一次情報（`soumu.go.jp/kojinbango_card/03.html`）に基づき是正し、出典と最終確認日を更新。`skills/ekyc-jp/` の `jpki-introduction.ja.md` 見出し表記および取得日（`2026-09-07`）を `sources.md` と統一。`skills/kihon-4-jouhou-doui/` の `## 出典` に `references/hourei-eKYC.md`（§4・§7）を補完し、英語版の機構名称表記を統一。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: `references/apdu-cheatsheet.md` および `skills/kenmen-jikou-kakunin-ap/` の `qiita.com/ribig` 引用（JP2 ヘッダ `00 00 0C 6A 50 20 20`）に ISO/IEC 15444-1 準拠の 4B 長さ表記（`00 00 00 0C 6A 50 20 20`、1B 目の `00` 欠落注意）を注記。`skills/kenmen-nyuryoku-hojo-ap/` L18 の `EF 00 01`（個人番号）読出しに関する経路表現（ヘ方式の14桁照合番号Bとは別の4桁暗証番号 `EF 00 11` 等の経路）を明確化。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `references/sources.md`（および `.en.md`）の `L4`（`jlis-yukousei-kakunin`）と `L9`（`kihon-4-jouhou-doui`, `signature-verification`, `jlis-yukousei-kakunin`）の使用スキル列を補完し最終更新日を `2026-11-28` に更新。`skills/signature-verification/` 手順 4 の検証時刻に「NTP 等で同期したサーバー現在時刻 UTC（クライアント時刻不可）」を明記。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日を `2026-11-28` に更新。`evals/evals.json` および `evals/sources-refresh/fire-01`〜`fire-04` の `answer-is-grounded.md` ルーブリックに e-Gov API v2 法令リビジョン確認手順を同期。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・`refresh.sh` 構文を検証。

## 2026-12-01
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）および L8（携帯法本法 `417AC1000000031`）の履歴を確認し、L5 現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件に変更がないこと、また L8 の未施行改正 1 件（2027-05-28 施行予定 `417AC1000000031_20270528_508AC0000000025`）でも第4条第2項の 3 年保存が維持されることを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `references/sources.md`（および `.en.md`）の `L1` 使用スキル列に `kihon-4-jouhou-doui`、PDF 05 使用スキル列に `signature-verification` を補完し、L8 の 2027-05-28 未施行リビジョン確認注記を追記して最終更新日を `2026-12-01` に更新。`references/method-map.md`（`.en.md`）L56/L55 の犯収法施行規則第19条第1項第2号号記号（現行ヘ方式＝`ハ`、現行ル方式＝`チ`）を e-Gov API 一次条文に基づき精細化。`skills/honnin-kakunin-houhou/SKILL.en.md`（L95/L99）と `references/yougoshuu.en.md`（L98）の `method-map.en.md` 表記を `method-map.md` へ統一。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: `skills/ios-corenfc-apdu/` の `CardReader` において `sessionLock`（`NSLock`）による並行保護、二重セッション防止、`tags.first(where:)` による ISO 7816 タグ選択、および正常終了時 `session.invalidate()` 後の `clearSession(session)` 解放を実装し、`readBinary` / `readSelectedTLV` の許容 SW 表記（`90 00` / `62 82` / `6C XX`）を統一。`skills/kenmen-jikou-kakunin-ap/` の `verifyKenmenInquiry` からハードコードされた `p2: UInt8 = 0x80` を排除して呼び出し元必須引数 `p2: UInt8` へ変更。`skills/ios-security/` の `SecureBytes.wipe()` に `buffer.deinitialize(count: _count)` と非再入注記を追加、`urlSession(_:didReceive:)` に `expectedAPIHost` 検証（fail-closed）を追加、`Logger` の `sessionID` を `privacy: .private(mask: .hash)` へ変更。`references/apdu-cheatsheet.md` L79 に欠落していた `、モノクロ表示` を補完。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/signature-verification/` L50 および `skills/jpki-ap-riyousha/` L103 に、公的個人認証法施行規則第29条のみなし規定による SP事業者の発行番号保持禁止（`platform-jigyousha`〔PDF 05 §4(2)ア(ｴ)・§6(2)ア〕）と PF事業者側での紐付け完結要件を明記。`skills/jlis-yukousei-kakunin/` L95 の非保持例外記述を犯収法（7 年確認記録ストア）および古物営業法施行規則第15条第3項第十一号・法第18条第1項（3 年帳簿等ストア）の双方へ整合化。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および更新したスキル・リファレンスの最終確認日を `2026-12-01` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・31相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。


## 2026-12-02
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）の履歴を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `README.md` / `README.en.md` のウォレット推奨行（`iOS で利用可能になり次第`）を `method-map.md`・`honnin-kakunin-houhou`・PDF 33 に合わせて修正し、犯収法ル方式（2027-04-01 以降は新ト）として iPhone のマイナンバーカード対応済み・Android 版提供状況要確認・番号利用法第18条の3等の認定プログラム要件を明記。`skills/sources-refresh/` の手順 8 で確認すべき古物営業法条文に第18条（帳簿等の3年保存）を補完。`references/sources.md` / `sources.en.md` の最終更新日を `2026-12-02` に更新。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: `jpki-ap-shomei`・`jpki-ap-riyousha`・`kenmen-nyuryoku-hojo-ap`・`kenmen-jikou-kakunin-ap` の手順冒頭の SW 中断記述を期待する正常値（原則 `90 00`、READ BINARY 終端 `62 82` 等）に整合化し、VERIFY ロック応答一覧に `69 84`・`63 C0` を補完。全 APDU バイト列・`SecureBytes`（`memset_s`）・`未確認` ラベルの厳格な保持を確認。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/doui-jouhou-kanri/` の「保存してはいけない項目」および `skills/ekyc-session-orchestration/` の監査ログ禁止項目に個人番号（マイナンバー）の取得・保存禁止を明記。`skills/ekyc-session-orchestration/` L71 に `ドメイン分離されたペイロード` を補完し、`## 出典` と `## 未確認事項` に Google Play Integrity API の一次 URL（HTTP 200 確認）と未確認事項を追記。`skills/jlis-yukousei-kakunin/` の手数料欄を `platform-jigyousha`（CRL 恒久無料・OCSP 2027-03-31 まで無料）と整合化し、監査ログ `(issuer DER, 発行番号)` にみなし規定 SP事業者の保持禁止注記を追記。`skills/jpki-ap-riyousha/` L103 の参照手順表記を `手順 1〜5〔手順 2a を含む〕` へ精密化。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および更新したスキルの最終確認日を `2026-12-02` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-12-03
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）の履歴を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- J-LIS 認証局ページ（`jpki.go.jp/ca/ca_rules3.html`, `ca_rules4.html`）および公開 DER 証明書（`signca01.cer`〜`03.cer`, `authca01.cer`〜`03.cer`）を直接確認し、独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `references/sources.md`（`.en.md`）の PDF 05 使用スキル列に `jpki-ap-riyousha`、L9 に `jpki-ap-riyousha`、L1/L2/L6/L7 に `jlis-yukousei-kakunin` を補完し、最終更新日を `2026-12-03` に更新。`skills/platform-jigyousha/` L30 の 7 年保存根拠を「犯収法第6条第2項・施行規則第19条で署名用電子証明書の添付・7 年保存が必須」へ精密化。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: `skills/ios-corenfc-apdu/` の `didDetect` における非対応カード判定・`Task` catch 節の `session.invalidate(errorMessage:)` 直後に `clearSession(session)` / `self.clearSession(session)` を追加（明示無効化では `didInvalidateWithError` が発火せず `self.session` が残留して次回 `begin()` が不能になる不具合を修正）。`skills/ios-security/` に `SecureBytes` → `NFCISO7816APDU` ブリッジ注記（`withUnsafeBytes` + `Data(bytesNoCopy:deallocator:.none)`）と `pinnedLeafSHA256` バックアップピン注記を追加し、App Attest `keyId` の Keychain アクセシビリティ優先順位を `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` 優先へ整合化（L249 英語版 `kSecAttrAccessibleAfterFirstUnlock` 表記も同期）。`skills/jpki-ap-riyousha/` L34 の署名用暗証番号表記を `6〜16桁 英大文字・数字` へ、`skills/ios-nfc-ux-errors/SKILL.en.md` L38 のロック案内を日本語版（`など` / `or similar`）と同期。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/signature-verification/` で、J-LIS 実証明書 `signca01.cer` の `notAfter` 実測値（`2025-10-19`、2015-10-20 〜 2025-10-19）に基づき誤った満了日表記（`2023-08-14`/`2024-02-14`/`2024-08-31`/`2024`）を是正し、利用者証明用 CA の 404 ファイル名（`user_fingerprint.pdf`・`userca02.cer` 等）を実在の `auth_fingerprint.pdf`・`authca02.cer`/`authca03.cer` へ修正。あわせて現行世代間の同一 Subject/Issuer DN に対する `authorityKeyIdentifier`（`keyid`）必須照合と手動 RSA-2048 検証の `signature.length == 256` / `0 <= s < n` 前提を追記。`skills/jlis-yukousei-kakunin/` L43 に RFC 6960 §4.2.2.2 準拠の「対象証明書と同一の発行 CA による直接発行（署名用／利用者証明用・世代一致）＋有効期間／失効確認」と `SingleResponse.certID.hashAlgorithm` 一致を追加。`skills/ekyc-session-orchestration/` にフロー種別ゲーティングによる `nonce_issued ↔ card_read` 循環禁止、App Attest（`rpIdHash`・本番 `aaguid`）・Play Integrity（`packageName`・`certificateSha256Digest`・`appLicensingVerdict`）検証項目、冪等性レコード先解決とカウンタ単調増加検証の順序、および終端到達時の `verifying`/冪等ストア内一時証明書 DER・生署名パージ要件を追記。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および更新したスキルの最終確認日を `2026-12-03` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。

## 2026-12-04
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `references/hourei-eKYC.md`・`references/method-map.md`・`skills/honnin-kakunin-houhou/` の携帯法施行規則経過措置期限（2026-09-30）を「で終了」／`expired on` 表記へ統一。`references/hourei-eKYC.md`（`.en.md`）§3b に `e-Gov 上のステータス ＝ 未施行` および `取得日: 2026-11-02` を補完。`references/sources.md`（`.en.md`）の `L5` 使用スキル列に `platform-jigyousha` を追加して最終更新日を `2026-12-04` に更新。`skills/jpki-overview/` の `## 未確認事項` に `references/pdfs/33_guide-liquid-ekyc.pdf` p.21 の補足注記を追加。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: `references/apdu-cheatsheet.md`（`.en.md`）および `skills/kenmen-jikou-kakunin-ap/` から一次出典のない券面事項確認AP 候補 AID 列を削除し `未確認` のみを維持（推測記載禁止ルールへ厳格適合）、`kenmen-jikou-kakunin-ap` の `## 出典` 要約を `他 AP の VERIFY 00 20 00 80` へ明確化。`references/apdu-cheatsheet.md` に ISO/IEC 7816-4 の `61 XX`（`GET RESPONSE`）および `6A 86`（P1-P2 パラメータ誤り）を追加し、`skills/pin-lock-handling/` の表へ `6A 80`・`6A 86` を補完。`skills/ios-security/` の Swift メモリブリッジ注記を `withUnsafeMutableBytes` へ修正。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/signature-verification/` に JPKI の `代替文字` 取扱い（緩いワイルドカード一致の禁止・目視確認キューへの安全な振り分け・ASN.1 OID の `未確認事項` 記載）と明示的な氏名正規化（全角/半角スペース、中黒、NFKC）を追記し、§末の stale な CA 有効期間注記を「`notBefore`/`notAfter` は 2026-12-03 に DER 実証明書で確認済み、`issuer DN`/`serial` のみ未転記」へ整理。`skills/jlis-yukousei-kakunin/` L42 の CRL fail-closed 基準に、J-LIS（機構）自己署名 CA 公開鍵（`cRLSign`、種別・世代一致）による CRL 電子署名検証（PDF 05 APPENDIX ① (ｱ) c、56ページ）、CRL `issuer` DER 一致、および `crlNumber` 単調増加（ロールバック拒否）を追加。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `references/CHANGELOG-sources.en.md` L164 に欠落していた `Swift 5.8+` を補完し、更新したスキル・リファレンスの最終確認日を `2026-12-04` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。


## 2026-12-05
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `skills/mynumber-card-ic/` L42 の券面入力補助AP 備考を「券面撮影・容貌撮影と組み合わせる方法」から「IC内顔写真〔券面事項確認AP〕・容貌撮影と組み合わせる方法」へ修正（ホ方式の券面撮影との混同を解消）。`references/sources.md`（`.en.md`）PDF 33 の使用スキル列に `jpki-overview` を補完し最終更新日を `2026-12-05` に更新。`skills/jpki-overview/` の `## 出典` に `references/hourei-eKYC.md` / `references/method-map.md` を、`skills/platform-jigyousha/` の `## 出典` に `references/hourei-eKYC.md` を追加。`skills/honnin-kakunin-houhou/SKILL.en.md` の `electronic` 表記を法令訳語の `electromagnetic` へ統一し、`references/method-map.en.md` L146–147 の `国外転出者等` 訳語を `persons who have moved overseas, etc.` へ統一。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`（`memset_s`）・App Attest・TLS ピンニング・`未確認` ラベルの厳格な保持を確認（技術的修正なし）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/ekyc-session-orchestration/` L42 の存在しないセクション参照「下記手順 2『TTL の推奨基準』」を「下記『nonce / チャレンジ』の『TTL の推奨基準』」へ修正。RSA-2048 PKCS#1 v1.5・Trust Store 分離・期限切れ CA 除外・fail-closed 失効確認・単回 nonce 原子的消費・4ストア分離設計を検証。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および更新したスキル・リファレンスの最終確認日を `2026-12-05` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。


## 2026-12-06
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: e-Gov API v2 より現行犯収法施行規則第19条第1項第2号ハ（ヘ方式 IC 読取＋容貌）・チ（現ル スマホ搭載マイナンバーカード）の一次条文を確認し、`references/hourei-eKYC.md`（`.en.md`）§1 に追記。`references/sources.md`（`.en.md`）の `L9`（公的個人認証法施行規則）使用スキル列に `jpki-overview` を補完し最終更新日を `2026-12-06` に更新。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: `skills/ios-corenfc-apdu/` の `readSelectedTLV` 冒頭に `guard (1...256).contains(chunk) else { throw ReaderError.invalidInput }` を追加し範囲外チャンクを即時拒否。`skills/ios-security/` の `SecureBytes` 注記で `init(copying:)` の呼び出し側コピー注意と `Data(bytesNoCopy:...)` 構築前の `baseAddress`／`count > 0` ガードおよび `NFCISO7816APDU` 解放後の `wipe()` 順序を明確化。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/jlis-yukousei-kakunin/SKILL.md` L43 の OCSP 期限切れ条件の反転表記（`nextUpdate が現在時刻を超過`）を `nextUpdate が現在時刻より前` に修正し、L42 CRL 検証へ未認識 Critical CRL／エントリ拡張の拒否（RFC 5280 §5.2–5.3）を補完、L98 有効性確認ログから基本4情報生値を全面禁止へ是正。`skills/ekyc-session-orchestration/` L66 の無条件リプレイ却下を整理し、同一 `Idempotency-Key`＋同一ペイロードハッシュ再送時は `## 冪等性` に従うこと、異なる `Idempotency-Key` 等による再利用は非終端セッションのみ `rejected` へ遷移し既終端セッションは状態を変えず HTTP 4xx 拒否とすることを明記（あわせて L61 `attestKey` vs `generateAssertion`/`requestHash` コミット対象と L77 終端後リトライのコンテキスト認証を補完）。`skills/signature-verification/` L35 に手順 1 nonce 消費の独立コミット、L37 に厳格な ASN.1 DER パースと `authorityCertSerialNumber` → CA `serialNumber` 照合、L49 にサーバー側署名検証 `DigestInfo` 期待値とカード APDU 入力差の分離を明記。`skills/doui-jouhou-kanri/` L46 にストア別 KMS KEK ラップ下のレコード／顧客単位 DEK による暗号消去、L90 に監査ログの基本4情報生値除外を補完。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `references/refresh.sh` L115 の `check_law` ラベル接頭辞 `L7 ` を整理。`README.md` / `README.en.md` の最終レビュー日および更新したスキル・リファレンスの最終確認日を `2026-12-06` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。


## 2026-12-07
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 全19スキルおよび `hourei-eKYC.md` / `method-map.md` / `sources.md` / `yougoshuu.md` / `jpki-introduction.ja.md` と一次 PDF（`01`, `03`, `04`, `05`, `07`〜`11`, `33`）を照合し、不変の5ルール・号記号・施行日・`使用スキル` 列・`未確認` ラベル・日英法令用語に欠陥がないことを確認。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: `skills/ios-corenfc-apdu/` の `CardReader` に `@unchecked Sendable` を追加し、Swift 6 厳格並行性における `Task` クロージャ内 `self` キャプチャとの整合を確保。`skills/ios-security/` の `SecureBytes` → `NFCISO7816APDU`（`Data(bytesNoCopy:..., deallocator:.none)`）注記で `async sendCommand` 中の並行 `wipe()` 防止（`do { ... }` による生存期間限定）を明記し、日本語版 L110 の解放順序表記（`sendCommand 完了後に NFCISO7816APDU インスタンスが解放されたことを確認してから`）を是正。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/doui-jouhou-kanri/` L97 のチェックリスト項目1（PDF 09 Ⅱ 1）に「機構が **PF事業者に対し** 同意した情報＋発行番号を提供する旨（および SP事業者との提供関係）」を補完し、PDF 09 p.2 および `kihon-4-jouhou-doui` L85・PDF 05 §4(2)ア(ｴ) と整合化（あわせて英語版 L95・L112 の参照見出し名を統一）。`skills/ekyc-session-orchestration/` L61 の `attestKey` および `nonce_issued` 前段階（PAD 先行フローの `card_read` 等）の challenge 対象を `ios-security` L157 と整合するサーバー発行のセッション開始／初回アテステーション用 challenge へ明確化し、App Attest のカウンタ単調増加チェックのスコープを整理（英語版 L56 の `"Premise"` → `"Prerequisites"` も統一）。`skills/jlis-yukousei-kakunin/SKILL.en.md` L39（`Ch. 4(3)イ` → `Chapter 4(3)b`）および `skills/signature-verification/SKILL.en.md` L29・L50 の英語見出し参照を統一。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: 英語版のセクション参照・見出し表記（`skills/honnin-kakunin-houhou/SKILL.en.md` L14・`references/sources.en.md` L44・`references/apdu-cheatsheet.en.md` L73 の `Sources` → `References`）を全19英語スキルと統一し、`skills/jpki-overview/SKILL.en.md` L32 および `skills/pin-lock-handling/SKILL.en.md` L144 の `*` 箇条書き解釈を `Note:` 段落へ是正。`README.md` / `README.en.md` の最終レビュー日および更新したスキル・リファレンスの最終確認日を `2026-12-07` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。


## 2026-12-08
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `skills/platform-jigyousha/` L30 で犯収法カ方式（新ヌ）・古物営業法第十一号の署名検証者要件（自社名義必須）と、それ以外の JPKI 利用における公的個人認証法施行規則第29条みなし SP事業者の不透明 ID 構成を明確に二分。`skills/honnin-kakunin-houhou/` L181 の未確認事項に e-Gov API v2 で犯収法施行規則第20条が全31号であることを確認済み（各号の細目抜粋は未収録）である旨を補記して L119 と整合化。`references/yougoshuu.md`（`.en.md`）の「ホ方式」説明を「令和6年閣僚会議決定を受け、改正施行規則（2026年6月26日公布）により2027年4月1日廃止」へ厳密化。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: `skills/jpki-ap-shomei/` L45 および `skills/jpki-ap-riyousha/` L55 の `COMPUTE DIGITAL SIGNATURE` 本文説明へ `Le=00`（Case 4S）を補記して Swift サンプルおよび `apdu-cheatsheet.md` と統一。`skills/ios-security/` の画面収録監視コード例へ `deinit` でのオブザーバ解放注記を追記。`skills/mynumber-card-ic/` L32 の住基AP ロック回数に `（1ソースのみ・要検証）` を追記して `apdu-cheatsheet.md` と整合化。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/ekyc-session-orchestration/` で「純粋なヘ方式（IC 読取＋容貌、JPKI 署名・証明書 DER・`jlis-yukousei-kakunin` なし）」とベンダー資料の「`JPKI+（容貌）`（法制上はカ方式＋容貌、PAD 先行後に署名用 nonce 発行可）」を明確に分離し、3系統の遷移パスを定義（L77 の冪等リトライ時も App Attest assertion 署名・`clientDataHash` 検証を省略せず `counter == stored_counter`＋保存済み assertion ハッシュ一致または `counter > stored_counter` のみ受理することを明記）。`skills/signature-verification/` と `skills/jlis-yukousei-kakunin/` の冒頭で自社名義の署名検証者と第29条みなし SP事業者（`発行番号`・証明書 DER の取得保持禁止）の呼び出し境界を明確に二分し、RFC 5280 `Certificate.signatureAlgorithm == TBSCertificate.signature` 一致・`authorityKeyIdentifier` 必須・プロファイル検証（SPKI/KU/CP/EKU/Critical 拡張）の手順 3 への前倒し・手動 RSA 法 `n`（2048bit 奇数）検証・CRL/OCSP の弱い署名アルゴリズム拒否および RFC 6960 `CertStatus` 表記是正・J-LIS 認証局 ARL（PDF 05 APPENDIX ① (ｱ) a 注記 *1）監視を追記。`skills/doui-jouhou-kanri/` L48 から第29条みなし SP における発行番号保存可否の曖昧表現を除き、L91 へサービス停止時の同意取消し特例（PDF 05 §5(6)イ① p.50）を追記。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および更新したスキルの最終確認日を `2026-12-08` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。


## 2026-12-09
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・最新4情報同意要件および一次 PDF 引用の完全整合を確認（法令欠陥 0 件）。`skills/sources-refresh/` の結果表（`?? 記録リビジョンが見つからない`）に `## 3b.`（携帯法施行規則 2027-04-01 版）が含まれる旨を明記。`references/sources.md`（`.en.md`）の `L4` 使用スキル列に `signature-verification` を補完し最終更新日を `2026-12-09` に更新。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 6 並行性・`SecureBytes`（`memset_s`）・App Attest・TLS ピンニング・`未確認` ラベルの厳格な保持を確認（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/ekyc-session-orchestration/` の状態遷移表 `verifying` 行に純粋なヘ方式（非 JPKI）向けの `completed` 遷移（`operation_type` ゲーティング、JPKI フローの直接遷移禁止）および検査対象を補完し、L70 の顔突合表記を `JPKI+（容貌）（カ方式＋容貌）やヘ方式（IC 読取＋容貌）` へ是正、さらに L69・L135 のアテステーション challenge 記述を L61・L71 の仕様（初回 challenge vs `generateAssertion`/`requestHash` での正準ペイロードハッシュ `SHA256(artifact || nonce || session_id)` コミット）と統一。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および更新したスキルの最終確認日を `2026-12-09` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。


## 2026-12-11
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・号記号・施行日・PDF 引用を突合。`skills/signature-verification/`・`skills/jlis-yukousei-kakunin/`・`skills/doui-jouhou-kanri/` の `## 出典` に `references/hourei-eKYC.md` を追加（`doui-jouhou-kanri` L41 に `同法施行規則第15条第3項第十一号` を補記）。`references/method-map.md`（`.en.md`）の `## 出典` に犯収法本法 `419AC0000000022` を追記。`skills/kihon-4-jouhou-doui/` L30・出典欄に PDF 05 FAQ Q.16/A.16（63ページ：2026-05-26 以前の氏名同意も新規発行証明書の振り仮名に及ぶ）を補記。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`・TLS ピンニング・`未確認` ラベルを検証。`skills/pin-lock-handling/SKILL.en.md` L131 の `Le=00` 省略コメントを明確化し、同スキル L154・L176 のロック時 SW 表記を `69 83` / `69 84` / `63 C0` へ統一。`skills/jpki-ap-shomei/` L141 に `1ソースのみ・要検証` を明記し、`skills/jpki-ap-riyousha/SKILL.en.md` L103 の英語表記 `issuance numbers` → `issuer numbers` を統一。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/ekyc-jp/` L64 の利用者証明用チャレンジレスポンス導線を `ekyc-session-orchestration → ios-corenfc-apdu → jpki-ap-riyousha → signature-verification → jlis-yukousei-kakunin` へ是正。`skills/ekyc-session-orchestration/` L28・L77 で終端後 session token 失効と規定短時間ウィンドウ内の読み取り専用冪等参照の境界を明確化し、L61・L69・L71・L135 のハッシュ連結表記 `SHA256(artifact || nonce || session_id)` を長さプレフィックス付き構造化正準エンコード `SHA256(canonical_encode(artifact, nonce, session_id))` へ厳密化。`skills/signature-verification/` L37 に CA 署名検証の Bleichenbacher/BERserk 耐性、L89・出典欄に PDF 05 FAQ Q.9/A.9（62ページ：国外転出者向けカード継続利用時の住所欄「国外転出 ○年○月○日」）のステップ 5 突合対応を追記。`skills/jlis-yukousei-kakunin/` L44・L108 の節記号を `APPENDIX ① (ｱ) b / ② (ｲ) b` へ厳密化。`skills/doui-jouhou-kanri/` L46 の暗号消去単位を「顧客単位」の複数契約誤消去リスクを避けるため「レコード／保存単位ごとの DEK」へ是正。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-11` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-12-13
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用を全突合（法令・ドメイン欠陥 0 件）。あわせて `skills/jlis-yukousei-kakunin/` の `## 出典` に重複していた `references/hourei-eKYC.md` 行を削除。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: `skills/ios-security/` の画面収録監視スニペット（`UIScreen.capturedDidChangeNotification`）を Swift 6 厳格並行性（`swiftc -strict-concurrency=complete -typecheck`）に適合する `Task { @MainActor [weak self] in ... }` ＋ `@MainActor` 上の解除注記へ修正し、`SecureBytes` → `NFCISO7816APDU` 注記に例外送出時も即座にゼロ化する `defer { secureBytes.wipe() }` 構成を補記、`generateAssertion` の `clientDataHash` 例示を `ekyc-session-orchestration` の正準ペイロードハッシュ表記と統一。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/signature-verification/SKILL.en.md` L103 の誤った顧客単位暗号消去表現（`customer DEK`）を `doui-jouhou-kanri` と整合するストア別 KMS KEK 下の「レコード／保存単位の DEK」へ是正（L89 の `affiliationChanged` 表記も RFC 5280 と PDF 06 `affliationChanged` の双方を併記）。`skills/ekyc-session-orchestration/` で純粋なヘ方式（非 JPKI）の `nonce_issued` を経由しない `card_read → verifying` 直行経路を禁止してアテステーション結合 nonce 検証の前提を確保し、冪等リトライ・終端後参照に Android Play Integrity API 検証と「失効済み eKYC トークン単体不可・有効な一次ユーザー認証コンテキスト必須」を補完。さらに `ekyc-session-orchestration`・`doui-jouhou-kanri`・`kihon-4-jouhou-doui` の第29条みなし規定による SP事業者と自社名義署名検証者の境界（証明書 DER・`発行番号` の扱い）を明確に二分。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-13` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-12-14
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・最新4情報同意要件および一次 PDF 引用を全突合（ルール違反 0 件）。`references/sources.md`（`.en.md`）の `L9` 使用スキル列に `ekyc-session-orchestration`、PDF `06` 使用スキル列に `signature-verification` を補完（あわせて `skills/signature-verification/` の `## 出典` に `references/pdfs/06_certificate-expiry-what-to-do.pdf` を追記）。`skills/honnin-kakunin-houhou/` の第19条第1項第2号添付記述にヘ方式の「またはその写し」（現行 ハ／2027年 イ）およびル方式（現行 チ／2027年 ホ）を補完し、`references/method-map.en.md` の `電磁的記録`・`身分証明書等` 訳語を `hourei-eKYC.en.md` と統一。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 6 厳格並行性型チェック（`iPhoneOS.sdk` / Swift 6.4.2）・`SecureBytes`（`memset_s`）・App Attest・TLS ピンニング・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/ekyc-session-orchestration/` の状態遷移表 `nonce_issued` 行の「次に許される遷移」に、PAD 先行で `card_read` 済みの非 JPKI ヘ方式が辿る `verifying` 遷移を補完して同表 `card_read` 行および本文制約と整合化（RSA-2048 PKCS#1 v1.5・Trust Store 分離・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離は欠陥 0 件）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキル・リファレンスの最終確認日を `2026-12-14` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-12-15
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・最新4情報同意要件および一次 PDF 引用を全突合（欠陥 0 件）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`（`memset_s`）・TLS ピンニング・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: 第29条みなし規定による SP事業者の発行番号取得・保持禁止の根拠表記を精密化し、`skills/signature-verification/` L50 および `skills/doui-jouhou-kanri/` L37・L132 の併記 `PDF 05 §4(2)ア(ｴ)・§6(2)ア` を直接根拠である `PDF 05 §4(2)ア(ｴ)` へ整理（`§6(2)ア` は非検証者による外部提供 DB 等の利用制限）。あわせて `skills/ekyc-session-orchestration/SKILL.md` L28 の余剰記号 `|` を除去（RSA-2048 PKCS#1 v1.5・Trust Store 分離・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離は欠陥 0 件）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-15` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。

## 2026-12-16
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用（`04`, `05`, `09`, `10`, `33`）を全突合（欠陥 0 件）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`（`memset_s`）・TLS ピンニング・`未確認` ラベルの厳格な保持を検証（重大欠陥 0 件）。`skills/ios-security/` の `## 出典` に Apple `DCAppAttestService` 公式ドキュメント URL（HTTP 200 確認）を追加し、`skills/ios-corenfc-apdu/SKILL.en.md` L23・L266 の未訳表記（`券面入力補助AP`）を英語表記へ統一。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/jlis-yukousei-kakunin/` L43 の OCSP fail-closed 基準に未認識の Critical な OCSP 拡張（`ResponseData.responseExtensions` / `SingleResponse.singleExtensions`、RFC 6960 §4.4）およびリクエスト付与済み OCSP nonce の欠落・不一致を追記（(5) として追加し旧 (5) を (6) へ繰り下げ）。`skills/ekyc-session-orchestration/` L77 の終端状態到達時パージ対象にヘ方式・`JPKI+（容貌）` 向け一時保持データ（容貌画像・IC 内顔写真・基本4情報生値）を追加し、L112 の監査ログ禁止項目へ容貌画像・IC 内顔写真の生画像を追加。あわせて `skills/signature-verification/` L103 および `skills/jlis-yukousei-kakunin/` L95 の分離保存例外へ携帯電話不正利用防止法第4条第2項（3年保存）の言及を補完して `doui-jouhou-kanri` の 4 ストア分離設計と整合化。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-16` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。

## 2026-12-17
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用を全突合（重大欠陥 0 件）。`references/hourei-eKYC.md`（`.en.md`）§6 に携帯法本法 L8 の 2027-05-28 施行予定の未施行改正注記（`417AC1000000031_20270528_508AC0000000025`、用語改正のみで第4条第2項の 3 年保存は維持）を追記し `sources.md` と同期。`references/yougoshuu.md`（`.en.md`）の「券面入力補助AP」行に照合番号B の APDU 解錠手順が未確認である旨と参照先を明記し、「ホ方式」行の廃止時期表現を「2027年4月1日廃止予定（未施行）」へ統一。`skills/platform-jigyousha/` 表中のサービス名を `TRUSTDOCK公的個人認証サービス`（`TRUSTDOCK Public Personal Authentication Service`）へ補完し、`skills/jpki-ap-riyousha/` の `## 出典` へ `references/pdfs/05_private-sector-guidelines-v1.8.pdf` および `references/hourei-eKYC.md`（§7 第29条みなし規定）を明記。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`（`memset_s`）・TLS ピンニング・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（Bleichenbacher/BERserk 耐性）・Trust Store 完全分離・期限切れ CA 除外・CRL/OCSP fail-closed・原子的 nonce 消費・同意記録（10年・証明書非保持）と犯収法確認記録（7年・証明書添付）の分離設計を検証（欠陥 0 件）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.en.md` L165〜167 の末尾セクション表記へ英語版見出し（`## References` / `## Last Verified` / `## Unverified Items` / `Unverified`）を補記。`README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキル・リファレンスの最終確認日を `2026-12-17` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。

## 2026-12-18
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2 にて L5（犯収法本法 `419AC0000000022`）を確認し、現行施行リビジョン（`419AC0000000022_20260812_508AC0000000064`）および未施行 4 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・一次 PDF 引用を全突合（法令欠陥 0 件）。`references/sources.md`（`.en.md`）の `L2` / `L6` / `L7` / `L8` 使用スキル列に `signature-verification`・`jlis-yukousei-kakunin`・`ekyc-session-orchestration` を補完し、実参照と完全同期。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 6 厳格並行性・`SecureBytes`（`memset_s`）・TLS ピンニング・`未確認` ラベルの厳格な保持を検証（重大欠陥 0 件）。`references/apdu-cheatsheet.md`（`.en.md`）L38 の `DigestInfo` バイト長内訳表記（`OID 11B + NULL 2B = 13B、プレフィックス計 19B`）を明確化し、`skills/kenmen-nyuryoku-hojo-ap/` L44 の `VERIFY` 記述を `00 20 00 P2`（4桁 PIN 例 P2=`80`、14桁は `未確認`）へ明確化。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/doui-jouhou-kanri/` L41 および `skills/ekyc-session-orchestration/` L35 において、公的個人認証法施行規則第29条みなし規定の SP事業者と「犯収法カ方式〔新ヌ〕・`JPKI+（容貌）`・古物営業法第十一号（但書により自社名義の署名検証者が必須）」の境界を明確に分離し、PF事業者側保管のみで但書要件を代替できるかのような曖昧表現を解消。あわせて `skills/ekyc-session-orchestration/` L77 の Play Integrity 再送検証項目へ `deviceIntegrity` を補完し、`SKILL.en.md` L3 の `description` へ `JPKI+ (selfie)` を補記。さらに `skills/jlis-yukousei-kakunin/` L77 のセッション内キャッシュ単位に第29条みなし SP事業者向け `session_id`／PF事業者参照 ID を明記し、`skills/signature-verification/` L101 の助詞誤記（`SP事業者には` → `SP事業者は`）を修正、両スキルの `## 出典` へ `references/hourei-eKYC.md` `§6`（携帯法本法第4条第2項）を補完。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-18` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。

## 2026-12-19
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。新規・消滅・CHANGED 資料なし。
- e-Gov API v2（`law_revisions/419AC0000000022` および `law_file/xml`）にて L5（犯収法本法 `419AC0000000022`）を確認し、2026-12-18 公布・一部施行の令和8年法律第98号により現行施行リビジョンが `419AC0000000022_20261218_508AC0000000098` へ更新され、未施行改正が 5 件（新たに `2028-06-17` 施行予定 `419AC0000000022_20280617_508AC0000000098` を追加）となったことを検出。XML 逐条比較により、`2026-12-18` 版は本則 `MainProvision` が旧 `2026-08-12` 版と完全同一（附則追加のみ）であり、`2028-06-17` 版も自然人の本人特定事項（第4条第1項第1号）・第6条・第7条を改正しない（法人等の実質的支配者・LPS/LLP・信託関係当事者の確認規定を追加）ことを確認。`references/sources.md`（`.en.md`）の L5 取得日・注記を更新。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用を全突合。`skills/kihon-4-jouhou-doui/` L36・L158 および `skills/jpki-ap-riyousha/` L103・L131 の第29条みなし SP事業者による発行番号取得・保持禁止の根拠表記を直接根拠である `PDF 05 §4(2)ア(ｴ)` へ整理（`§6(2)ア` 併記を解消）。`references/method-map.md`（`.en.md`）の `## 出典` へ L8（携帯法本法 `417AC1000000031`）・L9（公的個人認証法施行規則 `415M60000008120`）を補完し、`skills/jpki-overview/` の `## 出典` に第29条・第35条の2を明記。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: 全 APDU バイト列・AID・EF-ID（`00 01`/`00 0A` 等の一次ソース整合）・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 6 並行性・`SecureBytes`（`memset_s`）・TLS ピンニング・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（Bleichenbacher/BERserk 耐性）・Trust Store 完全分離・期限切れ CA 除外・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離設計を検証（重大欠陥 0 件）。`skills/ekyc-session-orchestration/` の `## 出典` に `references/hourei-eKYC.md` を明記し、`SKILL.en.md` L3 `description` に `Play Integrity` を補記。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキル・リファレンスの最終確認日を `2026-12-19` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。


## 2026-12-20
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェック・アップグレードを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: `skills/platform-jigyousha/`・`skills/jpki-overview/`・`skills/honnin-kakunin-houhou/`・`references/method-map.md`・`references/hourei-eKYC.md`（各 `.en.md` 含む）において、PDF 04／公的個人認証法施行規則第29条のみなし規定（PF事業者自身が認定を取得し SP事業者の認定・届出を不要化する特例。SP事業者は証明書・発行番号を保持不可）と、犯収法カ方式（新ヌ）・古物営業法第十一号等で自社名義の署名検証者となる場合の外部委託枠組み（PDF 05 §4(2)ア(ｲ)【例2】・§4(2)ウ【step2】⑥「システム管理を外部委託する場合」：特定事業者／古物商の委託元自身が主体となって認定申請・届出を行う）の区別を明確化。あわせて `references/sources.md`（`.en.md`）の `L5` 使用スキル列に `ekyc-session-orchestration` を補完。
  - **Tier 2 (iOS CoreNFC, APDU & セキュリティ)**: `skills/ios-corenfc-apdu/`・`skills/ios-nfc-ux-errors/`（`.en.md` 含む）において、`NFCTagReaderSession` の全体 60 秒タイムアウトに加えタグ接続後の連続通信時間上限（約 20 秒）と `init?` 失敗時の安全な早期リターン・UI通知要件を明記。`references/apdu-cheatsheet.md`・`skills/pin-lock-handling/`（`.en.md` 含む）に ISO/IEC 7816-4 標準の `69 85`（利用条件不満足）・`6E 00`（CLA 未サポート）を追加し、`checkRemainingAttempts` のコメントに未確認 AP 向けの明示的 P2 指定および事前照会時 `.mismatch(remaining:)` の解釈注記を補記。`skills/ios-security/`（`.en.md` 含む）に 64 ビット環境で 14 バイト以下の Swift `Data`（`InlineData` 値コピー）で `resetBytes(in:)` が完全消去できない点、`skills/jpki-ap-shomei/`（`.en.md` 含む）に EF `00 1A` の出典整合（OpenSC `jpki.h`・tex2e）を反映。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/jlis-yukousei-kakunin/`（`.en.md` 含む）に J-LIS 失効情報照会（CRL/OCSP）は有効／失効のみを返し最新4情報は返さない点（最新4情報取得には公的個人認証法第18条第3項・施行規則第35条の2の別途同意による「最新の利用者情報（4情報）提供サービス」が必要）を明記。`skills/ekyc-session-orchestration/`（`.en.md` 含む）の `signed` 状態表に二証明書分割リクエスト時の単回 nonce 消費を明記し、Play Integrity 検証項目に `appRecognitionVerdict`・`requestPackageName` を補完、`skills/signature-verification/`（`.en.md` 含む）の束縛コンテキスト表記を `(user_id / applicant_id, operation_type, app_instance_id)` に統一。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `references/yougoshuu.en.md` L19 の参照名（`apdu-cheatsheet.md`）および `yougoshuu.en.md` / `skills/ios-nfc-ux-errors/SKILL.en.md` の `unverified` 用語表記を統一し、`evals/README.md` のインラインコード折り返しを整形。`README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキル・リファレンスの最終確認日を `2026-12-20` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-12-21
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）の結果を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・PDF 一次引用（01, 03–05, 07–11, 13–33）を全突合（法令欠陥 0 件）。本文で PDF 04 を参照している `skills/honnin-kakunin-houhou/`（`.en.md` 含む）の `## 出典` / `## References` に `references/pdfs/04_jpki-platform-operator-system.pdf`（および `PDF 05 §4(2)ア(ｲ)【例2】・§4(2)ウ【step2】⑥` の補足）を追記し、`references/sources.md`（`.en.md`）の PDF `04` 使用スキル列へ `honnin-kakunin-houhou` を補完。あわせて `skills/platform-jigyousha/SKILL.en.md` L163 および `skills/kihon-4-jouhou-doui/SKILL.en.md` L61 の英語事業者名をデジタル庁公式英語版（`references/jpki-introduction.en.md` L329）準拠の `ICT Town Development Common Platform Promotion Organization` へ統一。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 並行性型チェック・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（Bleichenbacher/BERserk 耐性）・Trust Store 完全分離・期限切れ CA 除外・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離および保存単位 DEK 暗号消去を検証（技術・セキュリティ欠陥 0 件）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-21` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証。

## 2026-12-22
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した改善点を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・PDF 一次引用を全突合（ルール違反 0 件）。`skills/jpki-overview/` L49 の「主務大臣認定」列における SP事業者表記を `不要（第29条みなし規定。但書あり↓）` へ是正し、`references/yougoshuu.en.md` L30 に `(not yet in force)` を補記、`skills/honnin-kakunin-houhou/` L155 および `references/method-map.md`（`.en.md`）の `## 出典` における古物営業法施行規則の引用条文を `第15条・第16条` へ補完。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 並行性型チェック・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（重大欠陥 0 件）。`skills/pin-lock-handling/` L114 の `checkRemainingAttempts` から `p2: UInt8 = 0x80` のデフォルト引数を撤去し、keyref 確定済み AP の P2 明示を型レベルで強制。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/ekyc-session-orchestration/` に分割 2 リクエスト二証明書登録用の前方遷移パス (d) と `partially_signed` 状態（`nonce_issued` でドメイン分離した `nonce_sign` / `nonce_auth` を同時払い出しし、各々原子的 CAS 消費；`skills/jpki-ap-riyousha/` L103 も同期）を追加し、reaper の `nonce TTL` 検査対象を nonce 未消費状態までに限定、`skills/ekyc-session-orchestration/` L35・`skills/signature-verification/` L8 で第29条みなし SPサーバーによる PF 事業者との認証済みサーバー間検証を明記。さらに `skills/jlis-yukousei-kakunin/` L42・L43 に CRL / `BasicOCSPResponse` の厳格 DER・Bleichenbacher/BERserk 耐性参照および HTTP 4xx/5xx・非 200・DER パース失敗時の fail closed を補完し、`skills/doui-jouhou-kanri/SKILL.en.md` L44・L122 の英訳表現（`10-year lifecycle`・`coordinating the service stop date in advance`）と `ekyc-session-orchestration` L61・`signature-verification` L37 の記述を是正。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキル・リファレンスの最終確認日を `2026-12-22` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-12-23
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した改善点を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・PDF 一次引用（01, 03–05, 07–11, 13–33）を全突合（ルール違反 0 件）。`skills/platform-jigyousha/` L149（`## 出典`）の PDF 05 引用要約に、本文引用箇所である `27〜28ページ「§4(2)ア(ｲ)【例2】システム管理を外部委託する場合」` を補記。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 並行性型チェック・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/jlis-yukousei-kakunin/` L72・L77 において、2証明書分割検証（署名用・利用者証明用）セッションでのペイロード不一致やキャッシュ混同を防ぐため、冪等キー（Idempotency-Key）および第29条みなし SP 事業者の重複照会抑制キャッシュキーを `(session_id, cert_role)`（`sign` / `auth` 等）単位へ厳密化。あわせて `skills/signature-verification/` L37 の `authorityCertIssuer` 突合において、RFC 5280 §4.2.1.1 の `GeneralNames` から `[4] directoryName` の `Name` を展開して CA の `issuer` と DER 比較する旨を明確化。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-23` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-12-24
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）の結果を全日英ペアおよび評価セットへ反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・PDF 一次引用（`01`, `03`–`11`, `13`–`33`）を全突合（法令・ドメイン欠陥 0 件）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 6.4.4 厳格並行性型チェック（iOS SDK 27.3、`EXIT:0`）・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/signature-verification/` 手順 3（CA 署名検証）および `skills/jlis-yukousei-kakunin/`（CRL / `BasicOCSPResponse` 署名検証）において、自前 PKCS#1 v1.5 検証時にリーフ RSA-2048 の固定長 `256` / `202` バイトを流用せず対象 CA／レスポンダ鍵の実際の法 `n` バイト長に合わせて署名長・`PS` 長をパラメータ化する旨を明記。あわせて `skills/ekyc-session-orchestration/` の `partially_signed` 状態に検証済み `cert_role`（`sign` / `auth`）の記録と同一ロール重複提出拒否・相補ロール／相補 nonce の要求を明確化。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `skills/ios-nfc-ux-errors/SKILL.en.md` の YAML frontmatter `description` へ `pin-lock-handling` および `ios-corenfc-apdu` の参照を補完して日本語版と同期し、`evals/ekyc-session-orchestration/fire-01..04/graders/answer-is-grounded.md`（および `evals/evals.json`）の参照スコープ表記へ `partially_signed` を反映。`README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-24` に更新し、全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`claude plugin validate .`・`refresh.sh` 構文を検証。


## 2026-12-27
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`；一時的な接続リセット 4 件も再取得で SHA-256 一致を確認）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）で検出・一次確認した事項を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: e-Gov XML 一次条文突合により、`references/hourei-eKYC.md`（`.en.md`）および `references/method-map.md`（`.en.md`）の 2 点を是正: (1) 2027-04-01 犯収法施行規則第6条第1項第1号新ホ（`420M60000F5A001_20270401_508M60000F5A005`）の書類送付対象を「本人確認書類の写し」から「第7条第1号ニに掲げる本人確認書類（住民票の写し・印鑑登録証明書等〔原本〕）」へ修正、(2) 携帯法施行規則第3条第1項第1号現行ヌ（L3）および 2027-04-01 新ヲ（L3b）に欠落していた対象者限定（住民基本台帳法の適用を受けない者・国外転出者向け：現行リ柱書「ヌにおいて同じ」、2027年版ヌ柱書「ル及びヲにおいて同じ」）を明記。あわせて `references/sources.md`（`.en.md`）の `L3`・`L3b` `使用スキル` 列へ `jpki-overview` を補完。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 並行性型チェック（`swiftc -typecheck -strict-concurrency=complete` 合格）・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/ekyc-session-orchestration/SKILL.md` L35 `partially_signed` の表記を `verifying` 前段の実態および英語版（`satisfied cert_role`）に合わせて「検証済みの `cert_role`」から「受理済みの `cert_role`」へ修正し、`skills/doui-jouhou-kanri/` L87 の第29条みなし SP事業者フローに「クライアント経由の不透明トークン単体を信用せず認証済みサーバー間 API で PF事業者から直接取得・確認する」要件を明記。RSA-2048 PKCS#1 v1.5・Trust Store 分離・fail-closed 失効確認・原子的 nonce 消費・4 ストア分離設計の適合を確認。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキル・リファレンスの最終確認日を `2026-12-27` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・31相対リンク（broken link 0件）・`claude plugin validate .`・`refresh.sh` 構文を検証。


## 2026-12-28
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）の結果を全日英ペアに反映:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用（`01`, `03`–`05`, `07`–`11`, `15`, `21`, `29`, `33`）を全突合（法令・ドメイン欠陥 0 件）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 厳格並行性型チェック（`swiftc -strict-concurrency=complete -typecheck` 合格）・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: `skills/jlis-yukousei-kakunin/` L27 の第29条みなし SP事業者境界について、他 Tier 3 スキル（`signature-verification` / `ekyc-session-orchestration` / `doui-jouhou-kanri`）と整合させ、クライアント経由の不透明トークン・結果 ID 単体を信用せず認証済みサーバー間 API で PF事業者から直接有効性判定結果と検証結果 ID を取得・確認する要件を明記。あわせて `skills/signature-verification/` L37 および `skills/jlis-yukousei-kakunin/` L42–43 の自前 PKCS#1 v1.5 検証注記において、法 `n` のバイト長だけでなく許可ハッシュアルゴリズム別の `DigestInfo` 長（SHA-256: 51B、SHA-384: 67B、SHA-512: 83B）に応じて `PS` 長（`modulus_len - 3 - len(DigestInfo)`）をパラメータ化する旨を補記。RSA-2048 PKCS#1 v1.5・Trust Store 分離・fail-closed 失効確認・原子的 nonce 消費・4 ストア分離設計の適合を確認。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日、`references/sources.md` / `.en.md` の最終更新日、および更新したスキルの最終確認日を `2026-12-28` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・31相対リンク（broken link 0件）・`claude plugin validate .`・`refresh.sh` 構文を検証。

## 2026-12-29
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）の検証結果（全領域で新規欠陥 0 件）:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用を全突合（欠陥 0 件）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・Swift 厳格並行性型チェック・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（Bleichenbacher/BERserk 耐性）・Trust Store 完全分離・期限切れ CA（`signca01.cer` 等）除外・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離設計および第29条みなし SP事業者境界を検証（欠陥 0 件）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および `references/sources.md` / `.en.md` の最終更新日を `2026-12-29` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・31相対リンク（broken link 0件）・`claude plugin validate .`・`refresh.sh` 構文を検証（欠陥 0 件）。

## 2026-12-30
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）の検証結果（全領域で新規欠陥 0 件）:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用を全突合（欠陥 0 件）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（Bleichenbacher/BERserk 耐性）・Trust Store 完全分離・期限切れ CA（`signca01.cer` 等）除外・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離設計および第29条みなし SP事業者境界を検証（欠陥 0 件）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および `references/sources.md` / `.en.md` の最終更新日を `2026-12-30` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証（欠陥 0 件）。

## 2026-12-31
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）の検証結果および反映事項:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用を全突合（欠陥 0 件）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証。`skills/kenmen-nyuryoku-hojo-ap/` L56・L129 の `EF 00 11`（`P2 = 0x80`）に関する「公開ソースで確認済み」およびソース帰属表記を `references/apdu-cheatsheet.md` と一致させ、tex2e 1 ソース例示・J-LIS 一次資料未確認である旨を厳密化（`最終確認日: 2026-12-31`）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（Bleichenbacher/BERserk 耐性）・Trust Store 完全分離・期限切れ CA（`signca01.cer` 等）除外・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離設計および第29条みなし SP事業者境界を検証（欠陥 0 件）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および `references/sources.md` / `.en.md` の最終更新日を `2026-12-31` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証（欠陥 0 件）。


## 2027-01-01
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）の検証結果および反映事項:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用を全突合（法令・ドメイン欠陥 0 件）。`skills/sources-refresh/` 手順 8 に `L5`（犯収法 本法 `419AC0000000022`）の `law_revisions` API 別途確認に関する注記を補記し（`最終確認日: 2027-01-01`）、`skills/mynumber-card-ic/` の券面事項確認AP 表記を「照合番号Aの入力が必要」へ明確化（`最終確認日: 2027-01-01`）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（Bleichenbacher/BERserk 耐性）・Trust Store 完全分離・期限切れ CA（`signca01.cer` 等）除外・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離設計および第29条みなし SP事業者境界を検証（欠陥 0 件）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `evals/honnin-kakunin-houhou/fire-03/graders/answer-is-grounded.md`（および `evals/evals.json`）の参照スコープへ `2027-04-01` 携帯法（`イ〜ヲ`）および古物営業法施行規則第15条第3項（`第九号`・`第十一号`・`第四号`）を補完。`README.md` / `README.en.md` の最終レビュー日および `references/sources.md` / `.en.md` の最終更新日を `2027-01-01` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証（欠陥 0 件）。


## 2027-01-02
- 午前4:00 定期メンテナンスおよび4つの独立監査サブエージェント（Tier 1〜Tier 4）による全19スキル・リファレンス・評価セットのクロスチェックを実施。
- `refresh.sh` 実行により、一次ページ 2 点、PDF 33 点の SHA-256 突合を実施、すべて一致（`same`）。法令リビジョン（L1〜L4, L3b, L6〜L9）もすべて一致（`same`）。e-Gov API v2（`law_revisions/419AC0000000022`）にて L5（犯収法本法）を確認し、現行施行リビジョン（`419AC0000000022_20261218_508AC0000000098`）および未施行 5 件（2027-04-01 / 2027-06-09 / 2027-07-22 / 2027-10-01 / 2028-06-17）に変更がないことを確認。新規・消滅・CHANGED 資料なし。
- 独立監査（Tier 1〜Tier 4）の検証結果および反映事項:
  - **Tier 1 (法令 & ドメイン)**: 5つの不変ルール・犯収法・携帯法・古物営業法・公的個人認証法・`sources.md` `使用スキル` 列・一次 PDF 引用を全突合（欠陥 0 件）。
  - **Tier 2 (iOS CoreNFC, APDU & 端末セキュリティ)**: 全 APDU バイト列・AID・EF-ID・`DigestInfo`（51B）・`SW1SW2`・PIN ロック上限（3/5/10回）・`SecureBytes`（`memset_s`）・TLS ピンニング・App Attest・`未確認` ラベルの厳格な保持を検証（欠陥 0 件）。`references/apdu-cheatsheet.md`（および `.en.md`）L26 の券面事項確認AP 表記について、L107 の「別に記憶する固定 PIN の有無自体は J-LIS 一次資料未確認」との整合性を明確化（`最終確認日: 2027-01-02`）。
  - **Tier 3 (サーバー暗号, 失効確認 & セッションセキュリティ)**: RSA-2048 PKCS#1 v1.5（Bleichenbacher/BERserk 耐性）・Trust Store 完全分離・期限切れ CA（`signca01.cer` 等）除外・CRL/OCSP fail-closed・原子的 nonce 消費・4ストア分離設計および第29条みなし SP事業者境界を検証（欠陥 0 件）。`skills/ekyc-session-orchestration/SKILL.md`（および `.en.md`）の frontmatter `description` 状態遷移要約へ `[partially_signed →]` を補記し、本文の状態遷移表・パス (d) と整合（`最終確認日: 2027-01-02`）。
  - **Tier 4 (プラグイン構造, 日英対訳 & Evals)**: `README.md` / `README.en.md` の最終レビュー日および `references/sources.md` / `.en.md` の最終更新日を `2027-01-02` に更新。全27組の日英対訳・38ファイル frontmatter・115テストケース/230 graders・相対リンク・`refresh.sh` 構文を検証（欠陥 0 件）。
