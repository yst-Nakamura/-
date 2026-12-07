# CLAUDE.md — AI引き継ぎ用コンテキスト

このファイルはAIコーディングツール（Claude Code等）が次のセッションでコンテキストを回復するためのドキュメントです。

---

## プロジェクト概要

看護小規模多機能型居宅介護向けの加算管理ダッシュボード。RMシステムCSVをアップロードするだけで、看護体制強化加算の算定可否を自動判定するWebアプリ。

## 技術スタック

- **フロントエンド**: 単一HTMLファイル（`index.html`）。CSS・JSすべてインライン。外部ライブラリなし
- **バックエンド**: Google Apps Script（GAS）Web App。REST APIとして機能
- **DB**: Google Sheets（シート名: facilities / monthlyData / terminalEntries / ishaValues / katsudanData）
- **ホスティング**: GitHub Pages のみ。旧 Netlify は本番への転送専用（下記）

## 重要なURL・キー

```
GAS URL: https://script.google.com/macros/s/AKfycbw5vg_DYk2oMifFJmkPng6ms8-9BbN-JykrVbqYGu9MBJsDU73c58cNVX8Q3Gfb0no6/exec
GitHub Pages: https://yst-nakamura.github.io/-/
Netlify（旧予備・本番への転送専用。本体を上げないこと）: https://imaginative-sprinkles-74ecb5.netlify.app/
パスワードハッシュ: 2b68c603cd53027a45cd35c50e9d75b936cd2628ae0a3144acbbc291ad618275 (yst0001)
```

## ファイル配置

```
Documents/
├── 加算管理kangosmall_dashboard.html  ← ローカル編集用（index.htmlと同一内容を維持）
├── kangosmall_gas.js                  ← GASソース
└── kangosmall-deploy/                 ← Gitリポジトリ
    └── index.html                     ← デプロイ用（こちらを push する）
```

**修正手順**: `加算管理kangosmall_dashboard.html` を編集 → `kangosmall-deploy/index.html` に同じ修正を適用 → `git push origin main`

**絶対ルール（ユーザー指定）**: コード変更（バグ修正・機能追加・UI修正を問わず）時は、**両ファイルの `CHANGELOG_DATA` 配列の先頭に新バージョンのエントリを必ず追加**する。バージョンは直前をインクリメント（例: v1.6.4 → v1.6.5）、dateは当日、labelは「新機能」「改善」「バグ修正」から選ぶ。CHANGELOG_DATA は各ファイルの末尾付近（3300行前後）にある。デプロイ前の全チェック項目は deploy-checklist スキルを参照。

## ファイル内セクションの探し方

3,300行の単一ファイル。全文Readせず、以下で位置を特定して部分Readする:

- CSS/HTMLセクション: `===== セクション名 =====` 形式のコメントをGrep（1〜590行）
- JS関数: `function 関数名` をGrep（588行目の `<script>` 以降）
- 修正ログ: `CHANGELOG_DATA` をGrep（末尾付近）

## CSVフォーマットの重要仕様

RMシステムのSEI_RM CSV（Shift-JIS）：

```
ヘッダー行: 1B20,事業所コード,YYYYMM（年月が6桁）
データ行:   ...,YYYY,MM,...（年と月が別列 = col[2]とcol[3]）
```

→ 月フィルターは `col[2] + col[3].padStart(2,'0')` で6桁を構成して比較すること（`col[3]`だけでは2桁になりlength===6が常にfalse）

短期看護小規模の除外: `svcType=37`（小多機は34/35）の行をスキップし、`baseCode` が null の利用者を `filteredUsers` で除外する。

**GASへ保存するのは必ず `filteredUsers`**。v1.6.22 まで除外前の `users` を保存していたため、取込直後は正しく見えても再読み込みで短期利用者が復活していた（短期混入が何度直しても再発した真因）。古い保存データ向けに `_applyRawData` の読み込み時にも除外している（v1.6.24）。

**`parseCSV` の集計ロジックを変えたら `PARSER_VERSION` を必ず上げる**。保存データに刻まれた版数が古い直近3ヶ月の月に「要再取込」マークが出る。

日割請求: 同一利用者が複数行に分かれるため、加算は `u.items.some(i => i.name === itemName)` で重複チェック。

**過去月の請求（v1.6.31〜）**: CSV には対象月（ヘッダーの年月＝請求月）以外の行（月遅れ請求・返戻や過誤の再請求）が含まれる。`parseCSV` は行の年月（サービス提供月）ごとに振り分け、過去月の分は**ダッシュボードにその月がある場合だけ**その月に反映する（無い月は作らず、取込後の案内で知らせる）。各利用者に請求月 `_claimYm` を刻み、**同じ月・同じ利用者は `_claimYm` の大きい方（後の請求）を優先**する。その月の CSV を取り込み直しても、後の請求月で反映した分（`_claimYm > ym`）は `mergeOwnMonth` で残る。月次データの GAS 保存は `saveMonthsToGas` → `queueGasJob` で1件ずつ順番に送る（同じ月の保存が同時に届くと GAS 側で行が重複・欠落しうるため）。取込版数の判定 `monthParserVersion` はその月で一番古い利用者の `_pv`（古い取り込みの月に後の請求を足しても「要再取込」を消さないため）。

## 主要関数一覧

| 関数 | 役割 |
|------|------|
| `parseCSV(text, svcType)` | CSVを行の年月ごとに振り分けて monthData を構築。過去月の請求は既存の月に反映 |
| `getLevel(baseCode)` | 基本コードから介護度（1〜5）を取得。全角・半角両対応 |
| `evalReqs(threeM, termValid, ishaVal, katsudanRegistered)` | 看護体制強化加算Ⅰ・Ⅱの判定 |
| `calcThreeMonths(targetYm, facId)` | 指定月算定のための前3ヶ月集計 |
| `checkTerminal(ym, facId)` | ターミナルケア加算の有効判定（12ヶ月） |
| `saveKatsudan(ym, registeredRaw)` | 喀痰吸引届出状況の保存。boolean/string両方を受け付ける |
| `showAvgLevelHistory(facId)` | 平均介護度推移モーダルの表示 |
| `gasPost(payload)` | GASへのPOSTリクエスト共通関数 |
| `loadAllData()` | 起動時のGASからの全データ読み込み |

## GAS側アクション一覧

**`kangosmall_gas.js` の `doPost` の switch が正。名前を推測で書かないこと**（以前この表が誤っていて、それを元に書かれた D1 同期が一部一度も動いていなかった）。

| action | 処理 |
|--------|------|
| （GET `doGet`） | `getAllData()` で全シートのデータをJSONで返す |
| `addFacility` | 事業所の新規作成。IDはGASが採番し戻り値 `{ success, id, name }` で返す |
| `saveServiceType` | サービス種別変更 |
| `renameFacility` | 事業所名変更 |
| `deleteFacility` | 事業所と関連データを削除 |
| `saveMonthlyData` | facilityId+ymの既存行削除→新データappend（再アップロードで上書きされる）。**取込版数（`parserVersion` または利用者の `_pv`）が `MIN_PARSER_VERSION` 未満の保存は断る**（古い版のダッシュボードからの上書き防止、2026-10-06〜） |
| `deleteMonth` | facilityId+ymの行削除 |
| `saveTerminal` | ターミナルケア実績を事業所単位で丸ごと置き換え（`entries` 配列） |
| `saveIsha` | 医師指示割合の保存 |
| `saveKatsudan` | 喀痰吸引届出状況の保存（職員名は `staffJson` 文字列） |

**GAS の更新手順**: `Documents\kangosmall_gas.js` を Apps Script（プロジェクト名「加算管理アプリ」）に全文貼り付けて保存 →「デプロイを管理」で**既存のデプロイ（ID が `AKfycbw5vg_DYk2o…Gfb0no6`）を編集して「新バージョン」**でデプロイ。「新しいデプロイ」は URL が変わるので使わない。反映確認は GET の応答の `gasVersion`（`GAS_CODE_VERSION`）。2026-10-06 時点はバージョン6（`gasVersion: 2026-10-06`）。トリガーは無し。**`kangosmall_gas.js` は git 管理外**なので、編集したら Dropbox の開発バックアップにもコピーする。

D1 バックアップ（`kango-dashboard-db`）へは `gasPost` 後に `d1KangoSync` で非同期コピーする。送信先は**看護専用 Worker `kango-dashboard-worker`**（ソース `D:\Claude-Projects\kango-dashboard-worker`、git 管理、公開は同フォルダの `deploy.ps1`、詳細は `手順書.md`）。2026-10-06 まではシフト作成アプリと共用の `shift-app-worker` を使っていたが独立させた。**`shift-app-worker` は触らないこと**（シフトアプリ・看護ポータル・毎朝の勤務集計が乗っている）。そこに残る `/api/kango/*` は未使用。
`kango_monthly_users.user_json` に利用者をまるごと保存するので、D1 からでも金額・区分・取込版数まで復元できる。D1 の中身を GAS に合わせ直すには設定（⚙️）の「バックアップを作り直す」。

## データ構造（メモリ）

```javascript
facilityData = {
  [facId]: {
    monthData: {
      [ym]: {    // e.g. "202601"
        ym,
        label,
        users: {
          [userId]: {
            name: string,
            baseCode: string | null,  // 短期は null（保存時に除外済み）
            items: [{ name, tanka, kaisu }],
            totalRec, insuranceTotal, userSvcType,
            _pv: number,              // 取込時のパーサ版数（PARSER_VERSION）
            _claimYm: string          // 請求月（そのデータが入っていた CSV の対象月）。月遅れ・再請求なら ym より後
          }
        }
      }
    },
    terminalEntries: [{ ym, label }],
    manualIsha: { [ym]: number },
    katsudan: { registered: true|false|null, staff: string[] }
  }
}
```

## 既知の問題・地雷

1. **再請求CSV**: 〔v1.6.31 で解消〕以前はターミナルケア加算が再請求月に記録された（または記録されなかった）。今は過去月の行を本来のサービス月に振り分けるので、直近12ヶ月以内ならその月で自動記録される。過去に間違った月で手入力した記録は残っているので、気づいたら手で直す
2. **GASデータは過去の取り込み結果がそのまま残る**: parseCSVはクライアント側処理のため、パース修正をデプロイしても**保存済みの月データは自動では直らない**。該当月を**再アップロードするだけで上書きされる**（`saveMonthlyData` が facilityId+ym の既存行を削除してから書き込むため、事前の月削除は不要）。
   - 短期利用者の混入 → v1.6.22 で読み込み時にも除外するため、表示上は再取込なしで是正される
   - **過去月の混入** → 保存データに月の情報が残らないため**自動検出は不可能**。再アップロードでしか直らない（旧版の月フィルタバグ `col[3]` のみで6桁判定していた時期の取り込みが原因）
   - 見分け方: 登録利用者数がRM側の実数より多い／身に覚えのない利用者が明細に出ている
3. **型変換**: GASから返ってくる `registered` は文字列の場合があるため `=== true || === 'true'` の両方をチェックすること
4. **スプレッドシートの日付自動変換**: 「2026年7月」「2026-07」は日付に変換され、世界標準時の `"2026-06-30T15:00:00.000Z"` で返る（日本時間では7月1日）。年月は必ず `toYm()` で正規化し、ラベルは保存値を使わず `ymLabel(ym)` で作り直す
5. **前3ヶ月の取り込み漏れ**: 欠けている月がある場合、`calcThreeMonths` の `gapMonths` に入り、`evalReqs` と詳細画面は可・不可とも「要確認」にする。残りの月だけで判定すると要件未達のまま請求するおそれがあるため
6. **旧 Netlify 予備サイトに本体を上げない**: 2026年6月以降更新が漏れた古い版が、本番と同じスプレッドシートを古いコード（月フィルタのバグ・重複チェックなし・短期除外なし）で上書きしていた。2026-10-06 に転送専用にした（ソース `D:\Claude-Projects\kango-netlify-redirect\publish`）。取込版数 `_pv` が空の月は古いコードで取り込まれたもの
7. **事業所の種別は GAS（facilities.serviceType）が正**: 各ブラウザの localStorage（`kango_svctype_overrides`）にも記録されるが、v1.6.31 までは GAS が「看多機」のときにブラウザの記録を消さず、種別を変えて戻すと一部の人だけ古い種別で表示された。v1.6.32 から GAS に種別があれば開くたびにブラウザ側を合わせる（GAS に種別が無い古い事業所だけブラウザの記録を使う）

## デプロイコマンド

```powershell
cd "C:\Users\024886-nakamura.024886-4313-10\Documents\kangosmall-deploy"
git add index.html
git commit -m "fix: 説明"
git push origin main
```
