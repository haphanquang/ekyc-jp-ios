---
name: ekyc-session-orchestration
description: サーバー側で 1 回の eKYC セッションを設計・実装する際に使用。eKYCセッション設計（サーバー）、nonce・チャレンジの生成と束縛、状態遷移・ステートマシン（created → nonce_issued → card_read → [partially_signed →] signed → verifying → validity_checked → completed / rejected / expired）、session token による端末バインディング、リプレイ・中継攻撃（中継）対策、冪等性（Idempotency-Key）、画像インジェクション対策（容貌撮影時のサーバー側 liveness・真贋判定）、状態遷移ごとの監査ログを扱う。アプリ側の IC 読取・署名生成、署名検証の暗号処理、J-LIS 有効性確認の詳細は対象外（各スキルへ委譲）。
---

# サーバー側 eKYC セッション設計（nonce・ステートマシン・リプレイ／中継／インジェクション対策）

アプリ（`jpki-ap-shomei` / `jpki-ap-riyousha`）が IC チップを読み取り、サーバーが署名を検証し（`signature-verification`）、電子証明書の有効性を確認する（`jlis-yukousei-kakunin`）——この一連を **1 本のサーバー管理セッション**としてつなぎ、リプレイ・中継・画像インジェクションを防ぐための設計リファレンス。

このスキルは**オーケストレーション層**を担当する。各ステップの中身（APDU、署名アルゴリズム、証明書チェーン、PF事業者 API）は再説明せず、状態の持ち方・遷移条件・nonce の束縛・監査だけを定義する。

犯収法の方法名（号記号）と施行時期はこのスキルで断定しない。`honnin-kakunin-houhou` / `references/method-map.md` を参照。犯収法上の確認記録の保存期間（7 年）は `honnin-kakunin-houhou` の「確認記録の作成・保存」、同意情報の扱い・同意の有効期間（10 年）は `doui-jouhou-kanri` を参照。

## このスキルを使う場面

- サーバーで eKYC セッションを開始し、状態遷移を管理するエンドポイント群を設計・実装するとき
- nonce / チャレンジをどこで生成し、どのステップまで有効とし、いつ使い捨てるかを決めるとき
- session token をアプリインスタンスに束縛し、別コンテキストからの再利用を弾く設計をするとき
- リプレイ・中継（中継＝リレー）攻撃に対して、署名結果を「このセッションの nonce」に縛る仕組みを入れるとき
- 状態変更する各呼び出しに Idempotency-Key を付け、リトライで二重に前進しないようにするとき
- 容貌撮影を含むフロー（`JPKI+（容貌）` やヘ方式等）で、liveness / 真贋判定をサーバー側の責務として設計するとき
- 状態遷移ごとの監査ログに何を残すか決めるとき

アプリ側の IC 読取・署名生成は `jpki-ap-shomei` / `jpki-ap-riyousha`、署名検証は `signature-verification`、有効性確認は `jlis-yukousei-kakunin`、PF事業者 / SP事業者の役割分担は `platform-jigyousha` を参照。

## セッションの状態遷移

1 セッション ＝ 1 つの状態機械。**前方向の遷移のみ**を許し、いずれかのステップが失敗したら `rejected`、全体 TTL または nonce TTL を超えたら `expired` に落とす。`completed` / `rejected` / `expired` は終端で、そこから他状態へは戻らない。終端に達したら session token を失効させ（以後いかなる新規操作・状態遷移も拒否。ただし直前の通信断に対する安全な回復のため、規定の短時間ウィンドウ内における有効な一次ユーザー認証コンテキスト（失効済み eKYC session token 単体での認可は不可）＋同一 `(session_id, user_id / applicant_id, app_instance_id)`・同一 `Idempotency-Key`・同一正準ペイロードハッシュ＋有効な端末整合性アテステーション（iOS App Attest assertion または Android Play Integrity トークン）検証済みのリトライに限り、完全に読み取り専用の冪等結果参照のみを許可する）、状態変更を締め切る。

| 状態 | 何が起きた | 次に許される遷移 | タイムアウト |
|---|---|---|---|
| `created` | アプリがセッション開始を要求。サーバーが session token を発行し、要求元の `(user_id / applicant_id, operation_type, app_instance_id)` に束縛。まだ nonce は無い | `nonce_issued` / `card_read`（`JPKI+（容貌）` やヘ方式等の PAD 先行時） / `rejected` / `expired` | 全体 TTL |
| `nonce_issued` | サーバーが CSPRNG で nonce を生成してセッションおよび `(user_id / applicant_id, operation_type, app_instance_id)` に束縛し、署名対象データ（JPKI 時は本文 ＋ nonce の to-be-signed、ヘ方式等の非 JPKI 時は提出ペイロード紐付け用チャレンジ；二証明書登録を 2 リクエストに分割する `operation_type` 時はドメイン分離した `nonce_sign` と `nonce_auth` の両方を同時払い出し）を用意してアプリへ返した | `card_read` / `partially_signed`（分割二証明書登録の第1署名受理時） / `signed` / `verifying`（PAD 先行で `card_read` 済みの非 JPKI ヘ方式時） / `rejected` / `expired` | nonce TTL（短。例: 数分） |
| `card_read` | アプリが IC チップ読取と暗証番号 VERIFY を完了（容貌撮影を含むフロー時は容貌撮影＋サーバー側 PAD 判定も完了）。なお純粋な JPKI（カ方式／`jpki-ap-shomei`・`jpki-ap-riyousha`）では 1 回の NFC かざしで PIN `VERIFY`・署名生成・証明書読取が不可分に完了するため、独立通信せず `nonce_issued` → `signed` 直接遷移（または `{ signature, certificate }` 到着時に `card_read` ＋ `signed` を同時記録）してよい。`JPKI+（容貌）`（カ方式＋容貌撮影）等の署名付き容貌フローでは容貌撮影とサーバー側 PAD（`card_read`）がカードかざし前の短い署名用 `nonce` TTL を消費しないよう、`created` → `card_read`（PAD 完了）→ `nonce_issued` → `signed` の順序を採ってよい（なお純粋なヘ方式〔`kenmen-nyuryoku-hojo-ap`＋`kenmen-jikou-kakunin-ap`＋容貌〕自体は JPKI 電子署名・証明書 DER・`jlis-yukousei-kakunin` を伴わないが、事前に `nonce_issued` を経ていれば `verifying` へ進み、PAD 先行で `card_read` を先に行った場合は必ず `nonce_issued` を経てアテステーションにチャレンジをコミットさせてから `verifying` へ進む） | `nonce_issued`（PAD 先行時） / `signed`（JPKI フロー） / `verifying`（`nonce_issued` 済みの非 JPKI ヘ方式等） / `rejected` / `expired` | 全体 TTL |
| `partially_signed` | （`operation_type` で限定された分割 2 リクエスト二証明書登録時のみ）署名用または利用者証明用の第1署名を受理し、受理済みの `cert_role`（`sign` / `auth`）を記録するとともに、対応する単回 nonce（`nonce_sign` または `nonce_auth`）を第1ペイロード／冪等記録の保存と同一 DB トランザクション内で原子的 CAS 消費したうえで、未提出の相補ロールと対応 nonce による第2署名の到着を待機中（同一ロールの重複提出は拒否。第29条みなし SP 時は PF とのサーバー間検証済み結果を参照） | `signed` / `rejected` / `expired` | nonce TTL（`nonce_issued` 起算・第2 nonce 消費まで） |
| `signed` | アプリが JPKI 署名フロー（カ方式、`JPKI+（容貌）`〔容貌画像に JPKI 電子署名を付与〕、利用者証明等）において nonce 入りデータへの電子署名＋証明書 DER（**利用者証明等の但書のない JPKI フローにおいて第29条みなし規定による SP事業者として実装する場合は、アプリ／PF事業者 SDK から PF事業者側へ直接送信し、SPサーバーはクライアント経由の不透明トークン単体を信用せず、認証済みサーバー間 API で PF事業者から「当該 `(session_id, user_id / applicant_id, operation_type)` に対する SP サーバー期待 `nonce`／署名対象データの検証結果」を直接取得・確認する**。なお犯収法カ方式および `JPKI+（容貌）` は但書により自社名義の署名検証者が必須）をサーバーへ送信した（純粋な JPKI の 1 回 NFC かざしでは `nonce_issued` → `signed` の直接遷移、または `card_read` ＋ `signed` の一括記録を許容し、状態飛ばしとして拒否しない；二証明書登録を 2 リクエストに分割する場合は、`nonce_issued` で同時払い出し済みの `nonce_sign` / `nonce_auth` を第1リクエストで `partially_signed`、第2リクエストで `signed` へと各々 CAS 消費し両方が揃ってから `verifying` へ進む）。純粋なヘ方式（非 JPKI）では電子署名を生成しないため本状態を経由せず、`nonce_issued` および `card_read` を完了したうえで `verifying`（App Attest/Play Integrity で nonce に束縛した IC 読取情報・顔写真・容貌の突合）へ進み、`jlis-yukousei-kakunin`（CRL/OCSP）は呼ばない | `verifying` / `rejected` / `expired` | 全体 TTL |
| `verifying` | サーバーが JPKI 検証（署名検証・証明書チェーン・有効期限・**nonce 突合**・基本4情報突合〔`signature-verification`〕）、または純粋なヘ方式（非 JPKI）の IC 読取情報（基本4情報・顔写真）・容貌・アテステーション結合 nonce 検証を実行中 | `validity_checked`（JPKI フロー時） / `completed`（純粋なヘ方式等の非 JPKI フロー時のみ、`operation_type` で限定し JPKI フローの直接遷移は禁止） / `rejected` / `expired` | 処理タイムアウト＋全体 TTL |
| `validity_checked` | PF事業者 API 経由で電子証明書の有効性確認が完了し「有効」だった（`jlis-yukousei-kakunin`）。失効・期限切れ・ネットワークエラー・タイムアウト時は fail-closed で `rejected` に落とし、決して `completed` に進めない | `completed` / `rejected` / `expired` | 処理タイムアウト＋全体 TTL |
| `completed` | 全ステップ成功。確認記録を確定し、session token を失効 | （終端） | — |
| `rejected` | いずれかのステップが失敗（署名不一致・nonce 不一致・失効・4情報不一致・liveness 不合格・タイムアウト等）。事由を記録し session token を失効 | （終端） | — |
| `expired` | 全体 TTL または nonce TTL を超過。事由を記録し session token を失効 | （終端） | — |

- **全体 TTL は短く保つ**（IC 読取・撮影・通信の現実的な所要時間 ＋ 余裕。長時間開いたセッションは攻撃者の作業時間になる）。具体値は運用・離脱率とのトレードオフで決め（標準推奨ベースラインは下記「nonce / チャレンジ」の「TTL の推奨基準」参照）、公式な一次推奨 SLA が存在しない点は `未確認事項` に残す。
- 状態を飛ばす不正な遷移（`created` → `signed` 等）、許可されていない後退遷移、終端からの遷移はすべて拒否し `rejected` として監査に残す。正規の遷移パスは `operation_type` / フロー種別のゲーティングにより次の 4 系統のいずれかに厳格限定し、**`nonce_issued` ↔ `card_read` や `signed` → `nonce_issued` 等の循環・後退遷移を禁止する**: (a) 純粋な JPKI（カ方式／`jpki-ap-shomei`・`jpki-ap-riyousha`）: `created` → `nonce_issued` → `signed`（1 回の NFC セッション内で PIN `VERIFY`・署名生成・証明書読取が不可分に実行されるため、直接遷移または `card_read` ＋ `signed` 一括記録を正当とみなし、状態飛ばしとして拒否しない）、(b) JPKI 署名＋容貌撮影（ベンダー資料の `JPKI+（容貌）`＝法制上はカ方式＋容貌）等の PAD 先行フロー: `created` → `card_read`（容貌撮影・PAD 完了）→ `nonce_issued` → `signed`（または `created` → `nonce_issued` → `card_read` → `signed` のいずれか一方向のみを許可）、(c) 純粋なヘ方式（IC 読取＋容貌撮影、JPKI 電子署名なし）: `created` → `nonce_issued` → `card_read`（容貌撮影・PAD 完了・IC 読取）→ `verifying`、または PAD 先行時は `created` → `card_read`（PAD 完了）→ `nonce_issued` → `verifying`（IC 読取＋アテステーション結合提出）のいずれか一方向のみを許可し（**nonce 未発行のまま `card_read` → `verifying` へ直行する経路は禁止**）、`signed` および `jlis-yukousei-kakunin` は通らない、(d) 分割 2 リクエスト二証明書登録（`operation_type` で限定）: `created` → `nonce_issued`（ドメイン分離した `nonce_sign` と `nonce_auth` を同時払い出し）→ `partially_signed`（第1署名の nonce を CAS 消費）→ `signed`（第2署名の nonce を CAS 消費）→ `verifying`（または 1 回の原子的 `signed` リクエストを使うパス (a)、もしくは親登録 ID に紐付けた 2 本の独立単回セッションに分離する）。
- **セッション作成・nonce 発行のレート制限と同時セッション数制限**: `(user_id / applicant_id, operation_type)` ごとに同時アクティブセッション数の上限（例: 1 件、新規開始時は旧セッションを失効）と、セッション作成・nonce 発行・署名提出のレート制限を設ける。検証失敗時に nonce が消費済みとなる設計上、無制限な新規 nonce 再発行による CPU／PF事業者 API 枯渇を防ぎ、連続失敗や `pin-lock-handling` のカード閉塞シグナル時はセッションを停止・クールダウンする。
- `verifying` / `validity_checked` での失敗は再試行の余地があるもの（ネットワーク・5xx）と確定失敗（署名不一致・失効）を区別する。確定失敗は即 `rejected`。再試行は `jlis-yukousei-kakunin` の有界リトライ設計に従い、上限到達で `rejected`。このとき、原子的な nonce 消費（`signature-verification`）と受信した `signed` ペイロード／冪等状態（`verifying` への遷移。なお分割 2 リクエスト二証明書登録パス (d) では第1リクエストで `nonce_1` 消費＋`partially_signed`＋第1冪等状態の保存、第2リクエストで `nonce_2` 消費＋`signed`／`verifying`＋第2冪等状態の保存）の保存は**同一の原子的 DB トランザクション**で行い、下流の `jlis-yukousei-kakunin` 呼び出しが一時的な 5xx／ネットワークエラーで失敗した際に、同じ `Idempotency-Key` でのリトライが「nonce 消費済み」で失敗せず `verifying` から再開できるようにする。
- **滞留セッションの回収（reaper）**: `created`〜`validity_checked` のどの状態でも**バックグラウンドの定期ジョブ**でタイムアウトを検査し、作成時刻からの全体 TTL、**nonce 未消費の状態（`nonce_issued`、post-`nonce_issued` 経路の `card_read`、および `partially_signed`）における `nonce_issued` からの nonce TTL**、ならびに **nonce 消費済みで処理中（`verifying` / `validity_checked`）における処理タイムアウト**を評価して、超過したセッションを `expired`（処理中に下流が応答しない場合は `rejected`）へ落として監査エントリを残す（`verifying` / `validity_checked` に入った後に短い `nonce TTL` で正当な検証処理を誤タイムアウトさせない）。プロセス再起動・クラッシュ・下流の無応答で `verifying` / `validity_checked` のまま宙に浮くセッションを残さない。終端化のたびに session token を失効させる。

## nonce と端末バインディング

### nonce / チャレンジ

- **nonce はサーバーが生成する。** CSPRNG（暗号論的に安全な乱数生成器）で金融グレードに適合する最低 256bit（32バイト）の暗号論的エントロピーを取り、`nonce_issued` の状態に入るときにそのセッション ID および `(user_id / applicant_id, operation_type, app_instance_id)` の組へ束縛する（アカウント間セッション固定／差し替え攻撃を防ぐため、`app_instance_id` だけでなく主体・操作種別にも必ず束縛する）。
- **アプリは nonce を発明しない。** アプリが署名するのは、サーバーが「本文（申込内容のハッシュ等）＋ その nonce」から組み立てた署名対象データ（またはそのハッシュ）だけ（`jpki-ap-shomei` / `jpki-ap-riyousha` の前提と一致させる。生バイト列を渡すか SHA-256 ハッシュを渡すか、DigestInfo でラップするかはアプリ側スキルの `未確認事項` とすり合わせる）。
- **単回・短 TTL。** nonce は 1 セッションの 1 回の署名提出リクエストにだけ使える（二証明書登録で署名用・利用者証明用の両署名を送信する場合は、1 回の原子的 `signed` リクエストに両署名を含めて同一 nonce を 1 回だけ消費するか、2 リクエストに分けるなら `nonce_issued` で同一 `session_id` に束縛・ドメイン分離した個別の単回 nonce〔`nonce_sign` / `nonce_auth`〕を同時払い出しして `partially_signed` → `signed` の順に各 1 回消費する）。使用済み・期限切れ・別セッション発行の nonce を含む署名は `verifying` で失敗させる。消費は確認と同じ原子的操作（条件付き UPDATE / compare-and-set）で行い、検証失敗時も消費済みのままにする（`signature-verification` 手順 1）。**TTL の推奨基準**: セッション全体の TTL は **5〜10分**、署名用 nonce の TTL は **3〜5分（最大でも 5分以下）** を厳格な標準推奨値とする。短時間に限定することで、中間者（MITM）や中継（リレー）攻撃者が被害者の署名セッションを横取り・転送して不正利用するタイムウィンドウを最小化する。
- nonce をログ・URL・エラーメッセージにそのまま出さない（監査ログには識別子／ハッシュで残す）。
- **本文（署名対象）は「利用者が何に署名したか」が意味を持つ具体的な文言にする（WYSIWYS）。** 「本人確認への同意」「◯◯銀行 普通預金口座開設の申込」等、取引・同意の内容を人間可読の形で含める。裸のランダム値やセッション ID だけに署名させない。攻撃者が被害者のカードに「攻撃者のセッションの本文」を署名させても、本文が被害者の意図と食い違えば審査・監査で検知できる。**既定の受け渡しは「サーバーは本文と nonce を含む to-be-signed バイト列（正準形式）をアプリへ返し、アプリが本文を画面表示し、アプリ自身が SHA-256 を計算して署名する」**（`jpki-ap-shomei`「前提」）。サーバーは自分が保持する to-be-signed で検証するので、アプリが別の内容をハッシュしていれば検証で落ちる。ハッシュだけを渡す構成は、利用者が署名内容を確認できず、サーバーやその経路の侵害で任意の内容に署名させられるため例外扱いにする。to-be-signed の正準形式（エンコード・区切り）はサーバーとアプリで固定し、`未確認事項` のハッシュ形式とすり合わせる。署名は、この本文に対してのみ意味を持つ。

### 端末バインディング

- `created` でサーバーが **session token** を発行し、単なるアプリインスタンス（`app_instance_id`）だけでなく **`(user_id / applicant_id, operation_type, app_instance_id)` の組**にサーバー側で束縛する（アカウント間のセッション固定／バインディング攻撃の防止）。以後のすべての状態変更呼び出しでこの token と束縛コンテキストの一致を要求し、**発行時と異なるコンテキストからの使用（別アカウント／申請者、別操作種別、別インスタンス、想定外の経路）は拒否**して `rejected` にする。
- **端末バインディングだけでは中継（リレー）を防げない。** session token は bearer なので、転送されればどの端末からでも使える。**口座開設等の eKYC では、プラットフォームに応じた端末整合性アテステーション検証を既定にする**。iOS では Apple の App Attest（`DCAppAttestService` の `attestKey(_:clientDataHash:)` / `generateAssertion(_:clientDataHash:)`、DeviceCheck の `DCDevice` は用途が異なり単独では不足）、Android では **Google Play Integrity API**（または Key Attestation）を用いる。サーバーが発行した **challenge を、初回鍵登録（`attestKey`）時および署名用 nonce 未発行の段階（PAD 先行フローの `card_read` 等）ではサーバー発行のセッション開始／初回アテステーション用 challenge（既に発行済みであればセッション nonce のハッシュ等）に、署名提出等の `nonce_issued` 以降の状態変更リクエスト（`generateAssertion` / `requestHash`）時は下記「クロスアーティファクト」の長さプレフィックス付き正準エンコードによるペイロードハッシュ（`SHA256(canonical_encode(artifact, nonce, session_id))`：各可変長フィールドに長さプレフィックスまたはドメイン分離区切りを付与した構造化直列化）にコミット**し、iOS では `clientDataHash` に、Android では `requestHash` にそれを含めて assertion / token を作り、サーバーが challenge の一致およびアテステーション署名・端末適合性（iOS では Apple ルートへの連鎖、`rpIdHash == SHA256("<TeamID>.<BundleID>")`、本番用 `aaguid`〔開発環境用 `appattestdevelop` の本番拒否〕および assertion カウンタの単調増加、Android では Google Play Integrity API レスポンスの `requestPackageName`・`packageName`・`certificateSha256Digest`・`appRecognitionVerdict`〔例: `PLAY_RECOGNIZED`〕・`appLicensingVerdict`・`deviceIntegrity`〔`MEETS_STRONG_INTEGRITY` / `MEETS_DEVICE_INTEGRITY` 等〕）を検証する。これで「正規アプリの、この端末インスタンスが、このセッションの nonce と送信ペイロードに対して」署名したことまで縛れる。非対応端末（古い OS 等）向けのフォールバックを持つ場合は、そのセッションを目視審査キューへ回すなど扱いを分ける。attestation object / authenticator data の各フィールド検証・カウンタ許容差・キー失効時の再登録・Apple ルート証明書のピン留め・Play Integrity 判定基準は各社の一次ドキュメントで実装前に確認すること（`未確認事項`）。
- 端末バインディングは「アプリが正規」を示すだけで、「カードと PIN を持つ人間が本人」を示すものではない。後者は JPKI の署名検証と有効性確認、および（ヘ方式時は）容貌の突合で担保する。

## リプレイ・中継対策

- **nonce の単回性 ＋ 短 TTL**（上記）。異なる `Idempotency-Key`（または別セッション）で同じ nonce・同じ署名値が二度出てきた場合、非終端セッションであれば再利用として `rejected` へ遷移させ、既に終端状態（`completed` / `rejected` / `expired`）に達しているセッションに対するリプレイ要求は終端状態を変更せずに HTTP 4xx で拒否する（同一 `Idempotency-Key` かつ同一ペイロードハッシュの再送は下記 `## 冪等性` に従う）。過去に受理した署名のハッシュを一定期間記録し、突合する。
- **署名結果を「このセッションの nonce」に束縛。** `verifying` で、署名対象データに含まれる nonce が「サーバーが当該セッションに払い出した値そのもの」であることを照合する（`signature-verification` の nonce 突合ステップ）。別セッションで正当に作られた署名をこのセッションに持ち込めない。
- **タイムスタンプ／有効期限チェック。** セッション作成時刻・nonce 発行時刻を記録し、各遷移で全体 TTL / nonce TTL を検査する。クロックはサーバー基準。
- **アプリインスタンス束縛（App Attest / Play Integrity API）を既定にする**（上記「端末バインディング」）。転送された署名 blob ＋ token を非正規アプリから持ち込む経路は、初回鍵登録／`nonce_issued` 前のアテステーション検証（サーバー発行の初回アテステーション用 challenge／nonce ハッシュ）および `nonce_issued` 以降の状態変更アサーション（nonce 等を含む構造化正準ペイロードハッシュ `SHA256(canonical_encode(artifact, nonce, session_id))` へのコミット）で塞ぐ。
- **中継（リレー）攻撃の残余リスク。** 攻撃者が**実物のカードと正しい PIN を制御**して被害者の手続きに割り込むケースは、nonce の単回性・App Attest だけでは防げない（正規アプリ・正規端末で攻撃者自身が操作している）。この残余リスクは、`JPKI+（容貌）`（カ方式＋容貌）やヘ方式（IC 読取＋容貌）による顔の突合、繰り返しの当人認証（`jpki-ap-riyousha`）、および WYSIWYS な本文（上記）で低減する設計にする。方法の選定と号記号は `honnin-kakunin-houhou` を参照（ここで再導出しない）。
- **クロスアーティファクト／二証明書バインディング（混在・すり替え防止）**: 1 つの eKYC セッション内で提出されるすべての証跡（セルフィー画像・PAD 結果、`kenmen-jikou-kakunin-ap` の IC 顔写真、`kenmen-nyuryoku-hojo-ap` の基本4情報、JPKI 署名用証明書・署名値、および登録時の利用者証明用証明書・署名値）は、サーバー側（**第29条みなし規定による SP事業者の場合は、証明書 DER や発行番号を受領・解析しない PF事業者側／不透明結果 ID 連携**）で同一の `session_id` および `(user_id / applicant_id, operation_type, app_instance_id)` に厳密に紐付けて保存し、各リクエストの構造化正準ペイロードハッシュ（例: 長さプレフィックスまたは JCS/CBOR 等で境界を明示した `SHA256(canonical_encode(artifact, nonce, session_id))` — 裸の `||` 連結による可変長境界の曖昧性を排除）を App Attest の `clientDataHash` / Play Integrity の `requestHash` にコミットさせる。`completed` へ進む前に、同一セッション内の各証跡間（IC 基本4情報・JPKI 証明書・申込入力、および IC 顔写真・セルフィー等）をサーバー側で相互突合する。特に `jpki-ap-riyousha` のアカウント登録（自社名義の署名検証者等における `(issuer DER, 発行番号)` の紐付け、または第29条みなし SP事業者における不透明な PF事業者参照 ID の紐付け）では、**1 回の原子的 `signed` リクエスト**で署名用（WYSIWYS な `本文 + nonce`）と利用者証明用（`nonce` チャレンジ）の**両方の署名と証明書を提出**してドメイン分離されたペイロードにまたがり単回 nonce を 1 回だけ原子的消費（CAS）するか、リクエストを分ける場合は `nonce_issued` で同一 `session_id` に束縛・ドメイン分離した個別の単回 nonce（`nonce_sign` / `nonce_auth`）を同時払い出しして `partially_signed` → `signed` の順にそれぞれ CAS 消費し、同一 `session_id`・`user_id` に対して**両方の署名検証が成功したときのみ**登録を確定する。
- セッション token・nonce・署名対象データはすべてサーバー保持。アプリが自己申告した状態（「liveness は端末で確認済み」等）を信用して遷移しない。

## 冪等性

- **状態変更する各呼び出し（開始、署名提出、再検証トリガ等）に Idempotency-Key を要求する。** アプリがリトライ時に同じ key を送れるようにし、サーバーは key ＋ セッション ID ＋ 対象状態 ＋ **正準リクエストボディの SHA-256 ハッシュ**の組で「最初の結果」を記録する。
- **同じ key の再送はリクエストボディハッシュの一致を確認したうえで最初の結果をそのまま返す（または未完了の下流処理を再開する）。** 同一 `Idempotency-Key` で異なるペイロードが送られた場合は `409 Conflict`（または `422`）で即拒否する。2 度目の呼び出しで状態を二重に前進させない（`signed` を 2 回受けて 2 回検証しない、`completed` を 2 回確定しない）。同一 `Idempotency-Key` かつ同一ペイロードハッシュの再送時は、既に保存済みの冪等レコードを先に解決してから App Attest の `counter > stored_counter` 厳格増加チェックを免除する（初回処理でカウンタ更新後に起きた通信断リトライを自己拒否しないため）。**ただし、冪等キャッシュへのヒットのみをもってアテステーション検証自体を省略してはならず**、非終端（`verifying` 再開）および終端後のいずれの再送（終端時は eKYC `session token` 失効後も規定の短時間ウィンドウ内における読み取り専用の冪等キャッシュ参照に限定し、失効済み eKYC トークン単体ではなく**有効な一次ユーザー認証コンテキスト**を必須とする）においても、束縛された `(session_id, user_id / applicant_id, app_instance_id)` コンテキストの認証に加えて、プラットフォーム別の端末整合性アテステーションを暗号的に検証する: iOS では App Attest assertion の署名および `clientDataHash` を検証したうえで**同一リクエストの純粋な再送（`counter == stored_counter` かつ保存済み assertion ハッシュと一致）または新規 assertion（`counter > stored_counter`）** のみを受け入れ（カウンタ逆行は即拒否）、Android では Google Play Integrity トークンの署名・`requestPackageName`・`packageName`・`certificateSha256Digest`・`appRecognitionVerdict`・`appLicensingVerdict`・`deviceIntegrity`・`requestHash == SHA256(canonical_encode(...))` および規定ウィンドウ内の `timestampMillis` 鮮度を検証したうえで同一リクエストの再送または新規取得トークンのみを受け入れる。特に署名提出時は、**原子的な nonce 消費（`signature-verification`）と受信した `signed` ペイロード／冪等状態（`verifying`）の永続化を同一の原子的 DB トランザクションで実行**する。これにより、下流の `jlis-yukousei-kakunin` が一時的な 5xx・ネットワークエラーで失敗しても、同じ `Idempotency-Key` によるリトライが「nonce 消費済み」エラーにならず `verifying` から有効性確認を再開できる。なお、セッションが終端状態（`completed` / `rejected` / `expired`）に達した時点で、冪等ストア／`card_read`・`verifying` 状態に一時保持していた容貌画像・IC 内顔写真・基本4情報の生値（および**自社名義の署名検証者における**証明書 DER・生署名値）は即座にパージ（暗号消去／削除）し、法令上保存が義務付けられた分離済み証跡ストア（例: 犯収法ヘ方式の第19条第1項第2号ハ〔2027年4月以降はイ〕やカ方式／新ヌ・携帯法・古物営業法の各専用ストア）以外には残さない（`signature-verification` / `doui-jouhou-kanri`；第29条みなし規定による SP事業者のサーバーは最初から証明書 DER・発行番号を受領・一時保持しない）。
- 処理中に同じ key が来た場合は「処理中」を返し、並行実行しない（セッション単位のロック）。
- 確定した結果（`rejected` / `completed` / 有効性確認の判定）はリトライで別の結果に化けさせない（`jlis-yukousei-kakunin` の「結果を別の結果に化けさせない」と同じ原則）。
- PF事業者 API 呼び出しにも別途 Idempotency-Key を伝播し、二重課金・二重記録を防ぐ（`jlis-yukousei-kakunin`）。

## 画像インジェクション対策（容貌撮影を含むフロー時）

フローに容貌撮影を含む場合（IC チップ読取に容貌撮影を組み合わせる方法。「ヘ方式」等の号記号・適用時期は `honnin-kakunin-houhou` を参照）、**liveness / 真贋判定 / カメラインジェクション検知はサーバー側の責務**とする。

- **アプリが「本人が実際に写っている」ことを保証したという前提を置かない。** 端末アプリは改変・エミュレート・映像差し替えが可能。判定はサーバーが受け取った画像（および付随データ）に対して行う。
- LIQUID eKYC は、顔画像を用いた不正検知として次を挙げている（**LIQUID のアプローチ**として参照。一般原則の例示であり、CV の中身はここで再教育しない）:
  - **容貌真贋判定** — ディスプレイ攻撃・写真攻撃によるなりすましを検知する真贋判定。同社の顔認証向けなりすまし検知 AI「**Liquid PAD**」（`references/pdfs/33_guide-liquid-ekyc.pdf` p19）。
  - **カメラインジェクション攻撃判定** — スマホや PC のカメラ制御をハッキングし、ツールで仮想的な映像に差し替えた攻撃かどうかを判定（同 p19）。
  - **容貌パッシブ判定** — ランダムアクション（表情筋 ＋ フラッシュ）を省いても真贋を確認できる有償オプション。スコアが低い場合は目視確認へ（同 p10）。
  - 過去ユーザー同一人物判定・顔／本人特定事項の使いまわし判定・警告リスト判定（約 10,000 件の容貌データ等）との突合（同 p10・p19）。
- **PAD（Presentation Attack Detection）の国際規格 `ISO/IEC 30107`** は実在の標準。LIQUID は「Liquid PAD」が第三者評価機関 Fime 社から `ISO/IEC 30107` の公式確認書を受領したとしている（同 p20）。自前実装・他ベンダー採用いずれでも、真贋判定の評価軸として `ISO/IEC 30107` を基準にできる。
- 設計上の扱い: 容貌撮影を含むフロー（`JPKI+（容貌）`〔カ方式＋容貌撮影〕、または純粋なヘ方式〔IC 読取＋容貌撮影、JPKI 署名なし〕等）では `card_read` の完了条件に「サーバー側 liveness / 真贋判定（PAD）に合格」を含め、不合格は `rejected`。このうち `JPKI+（容貌）` のように JPKI 署名を伴うフローでは、容貌撮影とサーバー側 PAD（`card_read`）がカードかざし前の短い署名用 `nonce` TTL を食い潰して期限切れにしないよう、撮影・PAD 完了後に署名用 `nonce` を払い出すか TTL を分離する（一方、純粋なヘ方式は JPKI 電子署名を伴わず IC 内基本4情報・顔写真とセルフィーの突合を行う）。スコアが閾値未満のグレーゾーンは目視審査キューへ回し、自動で `completed` にしない。判定結果（スコア、判定モデル、警告リスト該当有無）を監査ログに残す。
- 犯収法ヘ方式等における容貌画像の確認記録への添付・保存期間（契約終了日等から 7 年。施行規則第19条第1項第2号）は `honnin-kakunin-houhou`「確認記録の作成・保存」および `references/hourei-eKYC.md` を参照（同意情報ストアとの分離設計は `doui-jouhou-kanri`）。

## 監査

**すべての状態遷移**（成功・失敗・拒否された遷移試行を含む）を追記専用（append-only）／改ざん困難な形で記録する。

各エントリに最低限残す:

- セッション ID、遷移前状態 → 遷移後状態
- タイムスタンプ（タイムゾーン付き）
- アクター（アプリインスタンス ID / session token の識別子、サーバー処理、PF事業者応答 等）
- 事由（成功、または失敗・拒否の理由コード: `nonce_mismatch` / `nonce_expired` / `signature_invalid` / `chain_invalid` / `four_info_mismatch` / `revoked` / `expired_cert` / `liveness_failed` / `token_context_mismatch` / `ttl_exceeded` / `idempotency_replay` 等）
- nonce の識別子（生値は残さない）、Idempotency-Key
- 関連する下流結果の参照 ID: 署名検証の結果 ID（`signature-verification`）、有効性確認の参照 ID・照会日時・確認方式（`jlis-yukousei-kakunin`）、liveness / 真贋判定のスコアと判定
- 容貌撮影を含むフロー時（ヘ方式／`JPKI+（容貌）`）: 容貌の突合結果・警告リスト該当有無

- ログは後から編集・削除できない設計にする（追記のみ、ハッシュチェーン／WORM ストレージ等。具体手段は運用要件で決める）。
- 監査ログは犯収法の確認記録・確認方法の証跡につながる。**保存期間（確認記録は契約終了日等から 7 年）は `honnin-kakunin-houhou` の「確認記録の作成・保存」、方法の号記号は `honnin-kakunin-houhou` / `references/method-map.md` を参照し、このスキルで断定しない。**
- 監査ログに容貌画像・IC 内顔写真の生画像・基本4情報の生値・個人番号（マイナンバー）・暗証番号・秘密鍵・証明書 DER を残さない（突合に必要な範囲を超えて保持しない。`signature-verification` / `jlis-yukousei-kakunin` / `doui-jouhou-kanri` の「保存しない」項目と一致させる）。

## 出典

`references/pdfs/` の PDF は第三者の著作物のためリポジトリに含めない。手元に無ければ `bash references/refresh.sh` で取得する（URL・SHA256 は `references/sources.md`）。

- `references/pdfs/33_guide-liquid-ekyc.pdf`（p10, p19-20 — JPKI+（容貌）概要と目視確認の条件、「高度な不正検知判定機能」＝容貌真贋判定・カメラインジェクション攻撃判定・過去ユーザー同一人物判定・顔／本人特定事項の使いまわし判定・警告リスト判定、なりすまし検知 AI「Liquid PAD」、`ISO/IEC 30107` の公式確認書を Fime 社から受領）※ベンダー資料。不正検知の手法・数値は同社の説明であり公的仕様ではない
- `signature-verification`（`verifying` 段の署名検証・証明書チェーン・有効期限・nonce 突合・基本4情報突合。「暗号的に正しい」≠「有効」）
- `jlis-yukousei-kakunin`（`validity_checked` 段の PF事業者 API 経由の有効性確認、有界リトライ・冪等キー・fail closed・監査ログ項目）
- `jpki-ap-shomei` / `jpki-ap-riyousha`（アプリ側の IC 読取・署名生成の前提。「チャレンジ（nonce）はサーバーが生成する」「アプリが nonce を発行しない」）
- `platform-jigyousha`（PF事業者 / SP事業者の役割分担、有効性確認の委託境界）
- `honnin-kakunin-houhou` / `references/method-map.md` / `references/hourei-eKYC.md`（本人確認方法の号記号・施行時期の唯一の定義元。IC読取＋容貌撮影を伴う方法（ヘ方式等）の位置づけ。犯収法施行規則第19条・同法第6条第2項〔7 年保存〕、古物営業法施行規則第15条第3項第十一号・同法第16条・第18条第1項〔3 年保存〕、携帯電話不正利用防止法第4条第2項〔3 年保存〕、公的個人認証法施行規則第29条・第35条の2の一次条文）
- `doui-jouhou-kanri`（同意情報の管理、最新4情報提供サービスの同意の有効期間 10 年と犯収法確認記録 7 年ストアの分離設計）
- <https://www.digital.go.jp/policies/mynumber/private-business/jpki-introduction>（デジタル庁「公的個人認証サービス（JPKI）」§5 認証の仕組み、チャレンジレスポンス、有効性確認の方式。取得日 2026-09-08、HTTP 200）
- <https://developer.apple.com/documentation/devicecheck/dcappattestservice>（Apple「DCAppAttestService」— App Attest の `generateKey()` / `attestKey(_:clientDataHash:)` / `generateAssertion(_:clientDataHash:)`。取得日 2026-09-08、HTTP 200）
- <https://developer.apple.com/documentation/devicecheck/validating-apps-that-connect-to-your-server>（Apple「Validating apps that connect to your server」— サーバー発行 challenge の検証、assertion のカウンタ検証。取得日 2026-09-08、HTTP 200）
- <https://developer.android.com/google/play/integrity/overview>（Google「Play Integrity API」— Android 端末整合性・アプリ改ざん検証、`requestHash` によるリクエスト紐付け、`MEETS_STRONG_INTEGRITY` / `MEETS_DEVICE_INTEGRITY` 判定。取得日 2026-12-02、HTTP 200）

## 最終確認日: 2027-01-02

## 未確認事項

- **全体 TTL・nonce TTL の具体値。** IC 読取・容貌撮影・通信の現実的所要時間と離脱率のトレードオフで決める設計判断。一次的な推奨値の出典は持っていない。
- **App Attest / Play Integrity API の組み込み詳細。** iOS はクラス名（`DCAppAttestService`）と challenge を `clientDataHash` に含めて assertion を作りサーバーが検証する流れ、Android は `Play Integrity API` による `requestHash` 紐付けと `deviceIntegrity` / `appIntegrity` 判定の概要まで各社公式ドキュメントで確認済み。attestation object / authenticator data の各フィールド検証、カウンタ許容差、キー失効時の再登録フロー、Apple ルート証明書ピン留め、ならびに Google Play Integrity トークンの復号・サーバー検証 API・判定基準（`MEETS_STRONG_INTEGRITY` 等の適用要件や非対応端末フォールバック）は各社の一次ドキュメントで実装前に確認すること。本スキルは初回アテステーション用 challenge／状態変更時の nonce を含む構造化正準ペイロードハッシュ（`SHA256(canonical_encode(artifact, nonce, session_id))`）へのコミットを推奨するが、各プラットフォームの challenge / `clientDataHash` / `requestHash` の長さ・形式の制約に収まるかは実装時に確認する。
- **署名対象データの受け渡し形式**（サーバーが生 nonce を渡すのか SHA-256 ハッシュか、DigestInfo でのラップの要否、ハッシュ長）。`jpki-ap-shomei` / `jpki-ap-riyousha` / `signature-verification` の `未確認事項` と共通。サーバー実装をアプリ側スキルと整合させること。
- **監査ログの改ざん困難性の実装手段**（ハッシュチェーン、WORM ストレージ、外部タイムスタンプ等）。犯収法の確認記録としての保存期間（7 年）・方法の号記号は `honnin-kakunin-houhou`（「確認記録の作成・保存」）で確認する。
- **中継（リレー）攻撃の残余リスクへの具体的対策の十分性。** 実物カード ＋ 正しい PIN を握る攻撃者に対して、容貌の突合や繰り返し当人認証がどこまで有効かは運用・脅威モデル依存。一次的な評価基準は持っていない。
- **LIQUID の不正検知機能（容貌真贋判定・カメラインジェクション攻撃判定・警告リスト判定）の適用条件・精度・誤検知率。** `references/pdfs/33_guide-liquid-ekyc.pdf` はベンダー資料で、数値（警告リスト約 10,000 件等）・特許技術の内容は同社の説明。採用時は契約先ベンダーの仕様書で確認すること。
- **容貌パッシブ判定 / アクティブ判定のスコア閾値と目視審査への振り分け基準。** 同資料は「スコアが低い場合は目視確認」とのみ記載。
