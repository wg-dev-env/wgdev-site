# wgdev-site

アプリ共通のプライバシーポリシー・サポートページ。

> [!WARNING]
> **このリポジトリのページはすべて下書きです。** 法的に確定した文面ではありません。
> 公開前に、[要確認一覧](#要確認一覧) を片付け、文面全体（特にプライバシーポリシーの国外移転・開示請求、利用規約の免責・管轄）の内容確認を行ってください。
> 提供者名・連絡先メール・ドメインは未確定のため、[統一トークン](#統一トークン) のまま置いています。

## サイトの構成

GitHub Pages でそのまま配信できる静的サイトです。素の HTML / CSS のみで、ビルド工程はありません。

```
/                       index.html                   提供者トップ（アプリ一覧・問い合わせ先）
/privacy/               privacy/index.html           共通プライバシーポリシー
/privacy/ramenlog/      privacy/ramenlog/index.html  一杯図鑑のアプリ別ページ（差分）
/privacy/gasotrack/     privacy/gasotrack/index.html Gasotrack のアプリ別ページ（差分）
/privacy/moshterm/      privacy/moshterm/index.html  Iroha Terminal のアプリ別ページ（差分）
/privacy/saunalog/      privacy/saunalog/index.html  TotonoiNote のアプリ別ページ（差分）
/privacy/drivespot/     privacy/drivespot/index.html Long Drive Holic のアプリ別ページ（差分）
/privacy/growpace/      privacy/growpace/index.html  GrowPace のアプリ別ページ（差分）
/privacy/growfit/       privacy/growfit/index.html   GrowFit のアプリ別ページ（差分）
/support/               support/index.html           共通サポート（問い合わせ方法・FAQ）
/terms/                 terms/index.html             利用規約（アプリ内課金・自動更新サブスクの条件を含む）
                        assets/style.css             全ページ共通のスタイル
                        .nojekyll                    GitHub Pages の Jekyll 処理を止める（素の HTML をそのまま配信）
```

- 各ページは 1 ファイルに日本語（`#ja`）と英語（`#en`）を並べています。英語へのリンクは `…/#en` を使います。
- サイト内リンクはすべて相対パスです。ドメインが決まる前でもローカルで確認でき、ドメイン確定後もそのまま動きます。
- 体裁は Gasotrack の既存ポリシーページ（`public/index.html`）を土台にしています。スマホ幅で読め、OS の設定に合わせてライト／ダークを切り替えます。
- 解析タグ・外部スクリプト・外部フォントは読み込みません（本文中の外部サイトへのリンクのみ）。
- アプリ別ページのパスは、Bundle ID の末尾を小文字にしたもの（`com.wgdev.ramenlog` → `ramenlog`、Iroha Terminal は `com.wgdevenv.moshterm` → `moshterm`、TotonoiNote は `com.watarugoto.SaunaLog` → `saunalog`、Long Drive Holic は `com.wgdev.drivespot` → `drivespot`、GrowPace は `com.wgdev.GrowPace` → `growpace`）を使っています。GrowFit だけは例外で、Bundle ID（`com.wgdev.GrowFitLog`）の末尾ではなく表示名に合わせて `growfit` にしています。アプリ固有の FAQ を作るときは `/support/<同じ名前>/` に置きます（未作成）。
- Bundle ID の接頭辞が異なるアプリ（`com.wgdev`・`com.wgdevenv`・`com.violinscoremk`）も、同じ提供者のアプリとして共通ポリシーの下に置きます（接頭辞ごとに提供者やポリシーを分けません）。

### アプリ別ページの役割

共通ポリシー（`/privacy/`）には、全アプリに共通して言えることだけを書いています。
アプリごとに異なる事項（取り扱う情報、利用する外部サービス、課金の有無、データの削除方法）はアプリ別ページに分け、共通ポリシーで「アプリ別ページが優先する」と定めています。
アプリ別ページの記載は、各アプリのコードで確認できた事実だけです（確認できなかった点は下の要確認一覧へ）。
ただし Gasotrack のページは、決定済みのアプリ側の改修（下の要確認一覧の Gasotrack の項）が出荷された後の状態を書いています。
Iroha Terminal のページも、課金と RevenueCat を残すという決定に沿って、アプリ内課金を提供している状態を書いています（下の要確認一覧の Iroha Terminal の項）。

確認に使ったコード:

| アプリ | リポジトリ・ブランチ | 主に見たところ |
|---|---|---|
| 一杯図鑑 | 53_RamenDB `main`（`b2a9cf3`） | `ios/project.yml`（権限文言・依存）、`App/IppaizukanApp.swift`（CloudKit 構成）、`Services/`（位置情報・地図検索・Firestore 同期・Trip Pass・全削除・書き出し）、`Resources/TripPass.storekit` |
| Gasotrack | 51_Gasotrack `origin/develop`（`15488ab`） | `FuelTrackerApp.swift`（CloudKit・Mixpanel 初期化）、`AnalyticsManager.swift` と呼び出し元（送信イベントと付く値）、`GeofenceManager.swift`・`EVSettingsView.swift`（自宅位置）、`VehicleFormView.swift`・`FirestoreFuelService.swift`・`StationSearchService.swift`（参照 DB への検索）、`DataBackupService.swift`、mixpanel-swift 6.4.1 のソース（自動で付く項目） |
| Iroha Terminal | 64_MoshTerm/blink `moshterm`（`50f0a546`） | `Blink/Info.plist`（権限文言）、`Blink/AppDelegate.m`・`Blink/Subscriptions/`（RevenueCat の初期化・購入・復元）、`Blink/GeoManager.m`・`Blink/Commands/geo.m`（位置情報）、`BlinkConfig/`（接続先・鍵の保存先）、`Blink/Custom/Diagnostics/`（診断記録）、purchases-ios 5.95.0 のソース（`HTTPClient.swift` の送信ヘッダ）。ほかは調査報告書 `apps-privacy-audit-s1` の Iroha Terminal の節による |
| TotonoiNote | 52_Sauna_log `main`（`edeae9d`） | `project.yml`（権限文言・依存・entitlements）、`TotonoiNote/Services/HealthKitService.swift`・`TotonoiNote Watch App/Services/`（ヘルスケアの読み取り項目・ワークアウトの保存・モーション・通知）、`LocationService.swift`・`MapFacilitySearchService.swift`（位置情報・地図検索）、`FirestoreService.swift`（`saunas`・`articles` の読み取り）、`StoreService.swift`・`Products.storekit`（月額・年額の自動更新サブスク）、`SessionCSVExporter.swift`（書き出し）、`firestore.rules` |
| Long Drive Holic | 61_DriveSpot `main`（`edd92d4`） | `ios/project.yml`・`DriveSpot.entitlements`（権限文言・背景測位・CloudKit・WeatherKit）、`Models/`（保存する項目）、`Services/PlaceNameResolver.swift`（逆ジオコーディング）・`Services/WeatherProvider.swift`・`Features/Drive/HomeWeatherModel.swift`（天気）、`Services/DriveCoachNarrator.swift`（端末内の Foundation Models）、`Features/Collection/SpotDetailView.swift`（Apple マップへのリンク）、`Features/Settings/SettingsView.swift`（全削除）、`PrivacyInfo.xcprivacy` |
| GrowPace | 68_GrowPace `main`（`45d2dfc`） | `ios/project.yml`（権限文言・背景モード・依存）、`GrowPace/Services/HealthKitReader.swift`・`HealthKitBodyReader.swift`（ヘルスケアの読み取り項目）、`HealthKitWorkoutWriter.swift`・`RecordingSaver.swift`（計測した記録の保存）、`LocationService.swift`（計測中の位置情報）、`WeatherProvider.swift`（天気・大まかな位置）、`WatchGoalSender.swift`（Watch へ送る項目）、`App/StoreBootstrap.swift` と `Models/`（CloudKit に同期する項目）、`GrowPaceWatch/`（Watch の計測と受信）、`PrivacyInfo.xcprivacy` |
| GrowFit | 59_GrowFitLog `main`（`568fe17`） | `ios/project.yml`・`*.entitlements`・`Info.plist`（権限文言・背景モード・CloudKit・Live Activity）、`App/StoreBootstrap.swift`（同期するモデル）・`Models/`（保存する項目）、`GrowFitLogWatch/Services/HeartRateReader.swift`・`StaleWorkoutCleaner.swift`（ヘルスケアの読み取り）、`Services/FirestoreGymService.swift`・`Features/Gym/GymSearchView.swift`（`gyms` の読み取りと送る都道府県）、`Services/RestNotification.swift`・`GrowFitLogWatch/Services/WatchRestNotification.swift`・`Services/RestActivity.swift`（通知・Live Activity）、`Shared/WatchPayloads.swift`（iPhone と Watch の間で送る内容）、`App/StoreBackupManager.swift`・`Services/StoreRestoreService.swift`（端末内の退避と復旧）、`Features/Settings/SettingsView.swift` ほか（削除の手段）、`PrivacyInfo.xcprivacy`。Firestore のルールは 52_Sauna_log `main` の `firestore.rules` |

### ローカルでの確認

```sh
python3 -m http.server 8000   # リポジトリのルートで実行
# http://localhost:8000/ を開く
```

`file://` で直接開くと、ディレクトリへのリンク（`privacy/` など）が `index.html` に解決されません。確認はローカルサーバー経由で行ってください。

## 統一トークン

未確定の値は `【…】` の形のトークンで置いています。表記は Gasotrack の既存ポリシー（`docs/privacy-policy.md`・`public/index.html`）のプレースホルダと同じなので、同じ置換で両方を埋められます（Gasotrack 側の置換はこのリポジトリの作業範囲外）。

| トークン | 意味 | 置き換える値の形 |
|---|---|---|
| `【提供者名】` | 提供者名（日本語） | 屋号など。日本語ページの本文で使用 |
| `【Provider Name】` | 提供者名（英語） | 英語ページの本文、全ページのヘッダー・フッター・`<title>` で使用 |
| `【連絡先メールアドレス】` | 公開用の連絡先メール | `support@<ドメイン>`。`mailto:` のリンク先にも入っている |
| `【Contact Email】` | 同上（英語ページ側） | `【連絡先メールアドレス】` と同じ値 |
| `【ドメイン】` | サイトのドメイン | `example.app` の形（`https://` やスラッシュは付けない）。各ページの `<link rel="canonical">` で使用 |
| `【制定日】` | 制定日（日本語） | `2027年1月1日` の形。公開日に合わせる |
| `【Effective Date】` | 制定日（英語） | `January 1, 2027` の形。`【制定日】` と同じ日付 |

### 出現箇所（ファイルごとの出現回数）

| ファイル | 提供者名 | Provider Name | 連絡先メールアドレス | Contact Email | ドメイン | 制定日 | Effective Date |
|---|---|---|---|---|---|---|---|
| `index.html` | 5 | 6 | 2 | 2 | 1 | – | – |
| `privacy/index.html` | 3 | 5 | 2 | 2 | 1 | 1 | 1 |
| `privacy/ramenlog/index.html` | 2 | 5 | 2 | 2 | 1 | 1 | 1 |
| `privacy/gasotrack/index.html` | 2 | 5 | 2 | 2 | 1 | 1 | 1 |
| `privacy/moshterm/index.html` | 2 | 5 | 2 | 2 | 1 | 1 | 1 |
| `privacy/saunalog/index.html` | 2 | 5 | 2 | 2 | 1 | 1 | 1 |
| `support/index.html` | 2 | 4 | 2 | 2 | 1 | – | – |
| `terms/index.html` | 3 | 5 | 2 | 2 | 1 | 1 | 1 |
| **合計** | **21** | **40** | **16** | **16** | **8** | **6** | **6** |

### 置換のしかた

```sh
# 例（macOS の sed）。値は確定したものに置き換えて実行する
grep -rl '【' --include='*.html' . | xargs sed -i '' \
  -e 's/【提供者名】/（確定した提供者名）/g' \
  -e 's/【Provider Name】/(Provider Name)/g' \
  -e 's/【連絡先メールアドレス】/support@example.app/g' \
  -e 's/【Contact Email】/support@example.app/g' \
  -e 's/【ドメイン】/example.app/g' \
  -e 's/【制定日】/2027年1月1日/g' \
  -e 's/【Effective Date】/January 1, 2027/g'

# 置換漏れが無いことを確認する（何も出なければよい）
grep -rn '【' --include='*.html' .
```

## 要確認一覧

推測で書かず、ここに残した事項です。

### 全体（公開前の内容確認）

- **文面全体の確認**: 下書きであり、法的な確認を経ていない。特に次の箇所。
  - プライバシーポリシー 7「国外での取り扱い」: 個人情報保護法上、外国にある第三者への提供に当たる場合に必要な情報提供（移転先の国名・その国の制度など）が足りるか。
  - プライバシーポリシー 9「開示・訂正・削除などのご請求」: 当方が保有する情報（問い合わせメール、分析データ）への対応手順。
  - 利用規約 第7条（免責）・第9条（管轄）: 消費者契約法との関係、専属的合意管轄の書き方。
- **利用規約と Apple 標準 EULA の関係**: 現在の下書きは「Apple の標準 EULA も適用され、規約に無い事項は標準 EULA に従う」としている。App Store Connect で標準 EULA のまま使うか、独自 EULA として登録するかを決める。
- **提供者名とストア表示名**: App Store Connect の販売者名（個人アカウントでは本名になる可能性）とページの提供者名をどう揃えるか（提供者情報マスター §4）。
- **特定商取引法に基づく表記**: アプリ内課金のあるアプリで別途の表記が要るかどうか。
- **アプリ一覧に載せるアプリ**: トップページには、アプリ別ページを作った 7 本だけを載せている。残りは申請準備に合わせて追加する。

### Gasotrack

ポリシーとコードの食い違いを調べたうえで（燃費 DB への検索語の送信、Mixpanel に付く数値・識別子・端末情報、位置情報の「常に許可」など）、次の方針が決まった。アプリ別ページはこの方針で書き直してある。

- 燃費 DB の検索（車名欄の入力を自動で送る）と、Mixpanel に付く数値（燃費の値・充電量・節約額）は、コードを変えずに文面で開示する。
- アプリ側を次のとおり改修する（**別作業で進行中**）: 自宅リマインダーを位置情報の「使用中のみ」で動く方式にする／Mixpanel の IP アドレスからの地域推定を止める／設定画面に「利用状況の送信」（英語 "Share usage data"）のスイッチを足す。
- App Privacy の回答に「端末ID」（Identifiers → Device ID）と「その他のデータ」（Other Data → Other Data Types）を追加する（どちらも用途は分析、ユーザーに紐づかない、トラッキングなし）。
- ポリシーは共通サイトへ一本化する。

残っている事項:

- **スタンド検索の都道府県の送信**: アプリはスタンド情報を都道府県で絞って取得する方式に変わる（選んだ都道府県を検索条件として送る。未選択なら過去の給油記録のスタンド住所から推定した都道府県を送る。店名などの検索語は送らない）。ページの「外部サービス」の表はこの方式で書いている。この改修を含む版が出荷されるまで、ページの記載が実際のアプリより先行する。
- **アプリ側の改修との順序**: ページは上の改修が済んだ後の状態（「使用中のみ」で足りる、IP からの地域推定をしない、「利用状況の送信」で止められる）を書いている。改修を含む版が出荷されるまで、ページの記載が実際のアプリより先行する。公開・申請は改修版の出荷に合わせる。
- **Mixpanel の管理画面での確認**: プロジェクトの保存期間（年数。ページは「Mixpanel の保存期間に従う」とだけ書いている）と、イベントに City / Region が付いているか（改修前の版で送ったぶんを含む）。
- **Firebase `car-fuel-db` の確認**: Data Access 監査ログが無効か（有効だと検索語が残るため、App Privacy に Search History の追加が要る）、セキュリティルールが読み取り専用か。
- **Firebase `gasoinformation` の確認**: スタンド検索が都道府県を検索条件として送るようになるため、`car-fuel-db` と同じく Data Access 監査ログが無効かを確かめる（セキュリティルールは `gas_stations` のみ公開読み取り・書き込み禁止）。
- **App Privacy 回答の反映**: 上の回答を App Store Connect に入力し、アプリの `PrivacyInfo.xcprivacy` の宣言もそろえる（App Store Connect 上の入力済みかどうかは未確認）。
- **Gasotrack リポジトリの既存ポリシーページ**（`docs/privacy-policy.md`・`public/index.html`）: 撤去する変更を Gasotrack 側で用意済み（未マージ。このリポジトリの作業範囲外）。
- **App Store Connect に登録するポリシー URL**: アプリ内のリンク（審査ガイドライン 5.1.1(i)）は `/privacy/gasotrack/` を指す変更を Gasotrack 側で用意済み（未マージ）。App Store Connect にも同じ URL を登録する（登録は未実施）。

### 一杯図鑑（53_RamenDB）

- **App Privacy「データを収集していない」との整合**: アプリから利用者の記録を外へ送る処理は無い（Firestore は読み取りのみ、分析 SDK 無し）。ただし Firebase SDK（FirebaseCore・FirebaseFirestore）の通信そのものが App Privacy 上の「収集」に当たらないかは確認していない。
- **英語の名称**: コード上の英語の表示名は `Ramen Pass`（`Resources/InfoPlist.xcstrings`）、申請ステータス一覧では「Ramen Passport」。ストア名が決まったらページの英語表記を揃える。
- **Trip Pass**: 内容（30 日・自動更新なし）はコード内の StoreKit 設定ファイルによる。App Store Connect の商品は未作成のため、商品の確定後に価格・期間・内容をページと照合する。
- **App Store Connect に登録する URL**: プライバシーポリシー URL を `/privacy/ramenlog/` にするか `/privacy/` にするか。en-US ロケールぶんも同じ URL（`#en`）でよいか。

### Iroha Terminal（64_MoshTerm）

アプリ本体は Blink Shell（GPL-3.0）のフォーク `64_MoshTerm/blink` の `moshterm` ブランチにある。調査報告書の判断事項 3 に対し、課金と RevenueCat は残す方針になった。ページはその方針で、アプリ内課金を提供し RevenueCat で購入状況を確認している状態を書いている。共通ポリシー 3(4) は「端末上で確認」をやめ、課金管理サービスを使う場合はアプリ別ページに書く、という形に直した。

ページに書かずに残した事項（未確認）:

- **課金の商品構成**: 検討中のため、ページには商品名・価格・期間・サブスクかどうかを書いていない（「購入前に表示する」とだけ書いた）。いまコードにある商品 ID は Blink 本家のもの（`Blink/Subscriptions/EntitlementsManager.swift:40-44`）で、Iroha Terminal の商品ではない。商品が決まったら、ページ 4 と利用規約 第3条を照合する。
- **RevenueCat への送信内容の版依存**: 送信する端末・アプリの情報と IDFV（`X-Apple-Device-Identifier` ヘッダ）は、ローカルの `Package.resolved`（git 管理外）が指す purchases-ios 5.95.0 のソースで確認した。リリースビルドで使う版は未確認（`Package.resolved` が管理されておらず、指定は「5.0.0 以上の 5.x」）。版を上げたら照合する。
- **RevenueCat の API キー**: `developer_setup.xcconfig`（git 管理外・未読）に `REVCAT_PUBKEY` が入っているか、空の場合に通信が起きるかは未確認。実機で RevenueCat の debug ログを見て確かめる。
- **RevenueCat 側の保持**: 購入履歴・IDFV の保持期間、RevenueCat のダッシュボードで他サービスへの連携（Integrations）を有効にしていないか。連携を有効にするとページと App Privacy の回答の変更が要る。
- **`whatsnew` コマンド**: RevenueCat の匿名 ID（`pid`）を付けて `WHATS_NEW_GITHUB_URL`（xcconfig で指定、実際の値は未確認）へリクエストする（`Blink/WhatsNew/Models.swift:76-94`）。ページには書いていない。リリース版で使えるなら、送信をやめるかページに足す。
- **Blink Build の画面**（`api.blink.build` へメール・RevenueCat の ID を送り、`Purchases.logIn` で独自の利用者 ID を設定する。`Blink/BuildApi.swift`）: 通常は到達しないと推定（未確認）。到達しうると App Privacy で User ID・連絡先・「紐づく」の申告が要るため、ページは「到達しない」前提で書いた。コードから外すのが前提。
- **接続先を削除したときのパスワード**: キーチェーンのパスワードを消すコードが無く、残ると推定（報告書 §6）。ページはキーチェーンの一般的な注意だけ書いた。
- **Mac での配布**: Mac Catalyst が有効（`SUPPORTS_MACCATALYST = YES`）。共通ポリシー・利用規約・サポートの対象範囲には macOS を加えた。Mac でも配るなら、アプリ別ページの「iOS / iPadOS」にも macOS を足す。配らないなら App Store Connect で Mac の提供を外す。
- **Blink 由来であることの記載**: GPL-3.0 のフォークであることとソースの公開先は、ページに書いていない。配布できるかの確認（申請フローの要確認事項）とあわせて決める。
- **App Privacy の回答**: 回答案はリポジトリ外（Firstmate のタスク資料 `iroha-billing-privacy-followup/app-privacy-answers.md`）にまとめた。要旨は「購入履歴（Purchases → Purchase History、目的は App Functionality と Analytics）と、RevenueCat に送られる IDFV（Identifiers → Device ID、目的は App Functionality）を申告し、どちらもユーザーに紐づけない・トラッキングなし」。Device ID は RevenueCat の案内では不要とされているが、SDK が毎回送っており保持の有無が確かめられないため申告する案にした。App Store Connect への入力は未。
- **App Store Connect に登録するポリシー URL**: `https://【ドメイン】/privacy/moshterm/` か `/privacy/` か。

アプリ側で別途必要な対応（このリポジトリでは直さない）:

- 設定の「Privacy Policy」「Terms of Use」の行き先が Blink 本家（`blink.sh/pp`・`blink.sh/blink-gpl`）のまま（`PurchasesUserModel.swift:413-418`、`Settings/SettingsView.swift:217-228`）。このサイトの URL へ替える（審査ガイドライン 5.1.1(i)）。課金画面にも規約・ポリシーへのリンクを置く。
- `PrivacyInfo.xcprivacy` が無い。UserDefaults・ファイルの日時・起動からの経過時間・入力モードの各 API の理由と、収集するデータ（購入履歴）を宣言する。RevenueCat の SDK は自身のマニフェストで購入履歴（目的 App Functionality・紐づけなし・トラッキングなし）を宣言している。
- Blink の課金 UI・商品 ID・設定の「Subscription / TestFlight Plan」表示・Blink+ のペイウォール（`SceneDelegate.swift:104-145`）を、Iroha Terminal の課金に置き換える。
- 利用者に見える「Blink」の表記（用途説明文、`support@blink.sh`、Blink の Discord・GitHub などへのリンク）を直す。
- 使っていない用途説明文（Apple Music・Bluetooth・Siri）と背景モード（`remote-notification`・`fetch`）、Blink 本家の iCloud コンテナ（`iCloud.sh.blink.blinkshell`）の宣言を外す。
- `NSLocalNetworkUsageDescription` を足し、用途説明文を日本語で具体的にする（特に位置情報のバックグラウンド取得）。
- RevenueCat のログ出力が `Purchases.logLevel = .debug` のまま（`Blink/Subscriptions/Purchases.swift:81`）。リリース版では下げる。
- 上の `whatsnew` と Blink Build の扱い。

### TotonoiNote（52_Sauna_log）

アプリ別ページは、コードで確認できた事実だけで書いた。ページに書かずに残した事項（未確認）:

- **ヘルスケア由来のデータを iCloud に置いていること**: セッション中の心拍数・心拍変動のサンプルは SwiftData のモデルとして CloudKit のプライベートデータベースへ同期される。審査ガイドライン 5.1.3(ii) は個人の健康情報を iCloud に保存することを認めていないため、この構成のまま申請できるかを確認する（ページは現状どおり「記録の一部として iCloud に保存する」と書いている）。
- **アプリ内のリンク**: `ProPaywallView` と設定画面に、利用規約（`/terms/`）とプライバシーポリシー（`/privacy/saunalog/`）へのリンクがまだ無い（審査ガイドライン 3.1.2(c)・5.1.1(i)）。URL が確定したらアプリ側に足す。
- **課金の商品**: 月額・年額の自動更新サブスクと、年額の1週間の無料体験は、コード内の StoreKit 設定ファイル（`Products.storekit`）による。App Store Connect の商品と一致しているかは未確認。ページには価格と無料体験の期間を書いていない。
- **すべてのデータを消す手段**: アプリ内に一括削除の機能は無い。ページは「アプリの削除」と「iCloud のストレージ管理からの削除」を案内している。アプリ内に一括削除を足すなら、ページ 7 を書き直す。
- **ヘルスケアから読んだ値のうち保存するもの**: 安静時心拍数・睡眠・周囲の音の大きさについて、記録として保存する値と表示にだけ使う値の線引きは、モデルの全項目までは照合していない。ページは「記録に関係する値は記録の一部として保存する」と書いている。
- **健康効果の表現**: ページには「医療機器ではない」とだけ書いた。アプリ内とストアの文言（「ととのい」の判定、回復の表示、サウナから出るタイミングの提案）が審査ガイドライン 1.4.1 に触れないかは別途確認する。
- **Firebase SDK の通信**: 利用者の記録は送っていないが、SDK の通信そのものが App Privacy 上の「収集」に当たらないかは、一杯図鑑と同じく確認していない。
- **App Store Connect に登録するポリシー URL**: `https://【ドメイン】/privacy/saunalog/` か `/privacy/` か。

### GrowPace（68_GrowPace）

アプリ別ページは、コードで確認できた事実だけで書いた。ページに書かずに残した事項・アプリ側の対応:

- **手で入れた体の記録を iCloud に置いていること**: 体重・体脂肪・体調・疲れ・睡眠・痛みのメモの手入力は、SwiftData のモデルとして CloudKit のプライベートデータベースへ同期される。ヘルスケアから読んだ値はアプリに複製しない。審査ガイドライン 5.1.3(ii) については、同期を残したまま審査メモで説明する方針（ページも iCloud に保存すると書いている）。
- **アプリ内のリンク**: 設定画面に、プライバシーポリシー（`/privacy/growpace/`）とサポート（`/support/`）へのリンクがまだ無い。アプリ側で足す。
- **目標の削除**: 目標を消す機能がアプリの通常の画面に無い。ページは、手入力の記録・体重などはアプリ内で、まとめて消すときは iCloud のストレージ管理から、と案内している。アプリ内に目標の削除を足すなら、ページ 6 を書き直す。
- **健康効果の表現**: ページには「準備の達成率と現状のタイムは目安で、医療の助言でも結果の保証でもない」と書いた。ストアの文言は審査ガイドライン 1.4.1 に沿って別途確認する。
- **App Store Connect に登録するポリシー URL**: `/privacy/growpace/` を入れる予定。

### GrowFit（59_GrowFitLog）

2026-12-29 に App Store の申請対象に入れると決まった。アプリ別ページは、コード（`main` の `568fe17`）で確認できた事実だけで書いた。ページに書かずに残した事項（未確認）と、アプリ側で申請前に要る対応:

- **体重・体調・筋肉痛のチェックインを iCloud に置いていること**: 手入力のこれらの値は SwiftData のモデルとして CloudKit のプライベートデータベースへ同期される。ヘルスケアから読む心拍数は保存も同期もしない。審査ガイドライン 5.1.3(ii) が「個人の健康情報」に手入力の体重・体調を含めるかによっては、この構成のまま申請できるかが問題になる（同期の方針は未決。ページは現状どおり「端末内と利用者ご自身の iCloud に保存する」と書いている）。方針が変わったら、ページの 2（表の 1〜3 行目）・3（4 つ目の項目）・5（iCloud の行）・7（すべてのデータの削除）を直す。
- **ヘルスケアの書き込みの用途説明文**: `NSHealthUpdateUsageDescription`（「ワークアウトとしてヘルスケアに保存します」）が残っているが、書き込みの許可は求めていない（`HeartRateReader.swift:38` の `toShare: []`）。読み取りの説明文は心拍数の表示に直してある。アプリ側で書き込みの説明文を外す。
- **Watch の背景モードと旧ビルドの後始末**: `WKBackgroundModes: workout-processing` と `StaleWorkoutCleaner`（旧ビルドが始めたワークアウトを回収して `finishWorkout()` で終える）が残っている。App Store から入れた利用者には回収対象が無いので、ページは「ヘルスケアに書き込まない」と書いた。申請前にアプリ側で両方を外す（審査ガイドライン 2.5.4）。
- **アプリ内のリンク**: 設定の ABOUT はバージョンだけで、プライバシーポリシー（`/privacy/growfit/`）とサポートへのリンクが無い（審査ガイドライン 5.1.1(i)）。アプリ側に足す。
- **Firebase SDK の通信**: 利用者の記録は送っていないが、SDK が付ける情報（SDK の版、アプリの識別情報など）と、SDK の通信そのものが App Privacy 上の「収集」に当たらないかは、TotonoiNote と同じく確認していない。Firestore（TotonoiNote と同じプロジェクト）の Data Access 監査ログが無効かも未確認。
- **iPad での配布**: `project.yml` に `TARGETED_DEVICE_FAMILY` の指定が無く、XcodeGen の既定（iPhone と iPad）と 4 方向の回転の宣言から、iPad でも配布されると判断した（未確認）。iPad で配らないなら、ページの「iPadOS」とトップページの「iPad」を外す。
- **App Store Connect に登録するポリシー URL**: `https://wg-dev-env.github.io/wgdev-site/privacy/growfit/` か `/privacy/` か。

### アプリ別ページが未作成のアプリ

差分ページはまだ作っていない。作るときは各アプリのコードで次の点を確認する。
「コード上の手がかり」はリポジトリを `import` 文などで眺めただけのもので、**未検証**。

| アプリ | 確認すべき点 | コード上の手がかり（未検証） |
|---|---|---|
| 61_DriveSpot（`com.wgdev.drivespot`） | 走行中の位置情報の扱い（取得のタイミング、バックグラウンド取得の有無、保存先）。Firebase で何を送受信するか | CoreLocation・MapKit・CoreMotion・CloudKit・FirebaseCore を import。拡張ターゲット（`DriveActivity`）あり |
| 66_PetitCarnet（`com.wgdev.petitcarnet`） | iCloud 共有で他の利用者に見える情報。位置情報・写真の扱い | CloudKit・CoreLocation・MapKit・PhotosUI を import |
| 23_IPA_SA（SAStudy、`com.wgdev.sastudy`） | 取り扱う情報が端末内で完結するか | Vision を import |
| 24_IPA_SC（SCStudy） | すべて | ローカルにクローンが無く未確認 |
| 58_ViolinScoreMK（Bowscore、`com.violinscoremk.bowscore`） | マイク・音声の用途と保存先 | AVFoundation を import |
| Kakeibo・DriveScope | 申請対象に入るか（提供者情報マスターの Bundle ID 一覧にはあるが、申請ステータス一覧には無い） | — |

## 公開までの残り手順

1. **ドメインを確定・取得する**（提供者情報マスター §2）。
2. **`support@<ドメイン>` でメールを受信できるようにする。**
3. **提供者名（日本語・英語）を確定し、[トークンを置換する](#置換のしかた)。** 制定日は公開日に合わせる。置換後に `grep -rn '【' --include='*.html' .` で漏れが無いことを確かめる。
4. **[要確認一覧](#要確認一覧) を片付け、文面の内容確認を終える。**
5. **GitHub Pages を有効にする**（リポジトリの Settings → Pages で、`main` ブランチの `/`（root）を公開元にする）。
6. **カスタムドメインを設定する**（Settings → Pages の Custom domain にドメインを入れ、DNS に GitHub Pages 向けのレコードを登録し、証明書の発行後に「Enforce HTTPS」をオンにする）。
7. 公開された URL をブラウザで開いて確認し、各アプリ（アプリ内のリンク）と App Store Connect（プライバシーポリシー URL・サポート URL・必要なら利用規約）に反映する。
