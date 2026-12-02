# 売上かんたん確認（バレエ教室の月売上）

- hacomonoの売上を、4つの事業ごとに毎月確認して、月ごとに保存するアプリ（PWA）。短い名前は「月売上」。
- 公開先（予定）：**https://ballet-uriage.pages.dev** （Cloudflare Pages、プロジェクト名 `ballet-uriage`）
- 見た目は「報酬かんたん計算」（ballet-kyuyo.pages.dev）とおそろい。ウサギは報酬アプリのウサギが、トウシューズとチュチュで踊りながら ¥ の金貨を持っている絵（`icons/icon.svg`）。

## 事業（hacomonoの店舗ID）
1=GUNA（大人）、2=レンタル、3=スクール（子ども）、5=EBC

## できること
- **まとめ**：その月分の売上（4事業と合計）、支払方法ごと（口座振替・カード・現金）、引き落とせなかった分、月ごとのグラフ（下に同じ数字の表）
- **名簿**：事業ごとに1人1行。名前・支払方法・その月分の額・受けたレッスンと回数（レンタルは日時）・払ったもの・メモ（未払いの額と理由、無断キャンセル、その月は払わず前に買った回数券などで受けた、返金）。名簿の合計＝その事業の売上（画面に ✓ が出る）
- **お金の予定**：口座振替（27日引き落とし・休日なら翌営業日／2日の夜に結果／翌月末に入金・引き落とせた分だけ）、カード（fincodeの入金予定日と金額）
- 月ごとに保存。同じ月を取り込み直すと、その月を置きかえる
- CSV（Excel用）：その月の名簿、月ごとの売上。印刷・PDF。バックアップ（JSON）、ほかの端末へリンクで送る

## hacomonoのブックマーク「売上に送る」（パソコンのChrome）
- 画面の「売上に送る」ボタンをブックマークバーにドラッグして入れる。hacomonoの管理サイト（https://erinaballet-company-admin.hacomono.jp/）で押して、何月分かを入れる。
- 中身は `index.html` の `uriageBookmarklet()`。ログイン中の管理画面と同じサイトの `/api/...` を **GET で読むだけ**。hacomonoのデータは何も変えない。会員の項目は名前（姓・名）だけを使う。
  - 売上 `/api/purchase/purchases` → 明細 `/api/purchase/purchases/{id}`（その月の前後3か月に払われたものだけ。4件ずつ並行）
  - 口座振替 `/api/purchase/transfers`・`/api/purchase/transfer-details`
  - 会員名 `/api/member/members`、その月の予約 `/api/reservation/reservations`、カードの入金 `/api/purchase/fincode-sales-accounts`
  - fetch は30秒で打ち切り、3回まで再試行。ログインが切れていたら、ログインし直すよう出す
- 読んだもの（その月に関係する明細・予約・名前）をアプリのアドレスの `#uriage=` に入れて開く（gzipで圧縮。`#` より後ろはサーバーに届かない）。受け取りは `checkHash()` → `applyRec()`。
- **計算はアプリ側**（`compute()`）。ルールを直しても、ブックマークを入れ直さなくてよい（アプリのアドレスが変わったときだけ入れ直す）。
- hacomonoの公式APIではないので、hacomono側の仕組みが変わると動かなくなることがある。

## 計算のルール（`月別売上/_tools/collect_sales.js`・`build_monthly.py` と同じ）
- 金額は明細の `price`（`total_price` はクーポンを二重に引くので使わない）。返金は差し引く（`reversal_type` 1=返金された元、2=返金）
- `payment_type` 1=現金 2=カード 3=口座振替。口座振替の購入は飛ばして、振替明細から取る
- 振替明細の status：5=引き落とし済み、1=請求予定、2=エラー、3=対象外。売上に入れるのは「5」と「1 で `is_unready` でないもの」。エラーと未請求（口座準備中）は「未払い」として別に出す
- 何月分か：明細の `period`（YYYYMM）があればその月（月謝）、なければ払った月（回数券・1回券・レンタル・入会金）
- 名簿の予約：3=出席、1=予約中、4=無断キャンセル。レンタルは店舗2。EBCの人が受けたレッスンはEBCの名簿にも出す
- 2026年11月分で、Excel（12月3日時点）と4事業の売上が1円まで、名簿も1人ずつ一致することを確認済み

## データについて
- 名前や金額は **使っている端末のブラウザの中だけ**（localStorage `uriage-kantan`）。サーバーや外部サービスには送らない。
- このリポジトリには名前・金額を置かない。`.gitignore` で json / csv / pdf / xlsx を除外している。

## ファイル
| ファイル | 中身 |
|---|---|
| `index.html` | アプリ本体（画面・計算・ブックマーク・CSV・バックアップ） |
| `sw.js` | オフライン用。新しい版が出たら自動で切り替える |
| `manifest.webmanifest` / `icons/` | アプリとして入れるための設定とアイコン（`icons/icon.svg` が元絵。Chromeで512pxに描き、192・180〈iPhone用〉・32 に縮小） |
| `deploy.ps1` | Cloudflare Pages への公開 |

## 直して公開するとき
1. `index.html` の `APP_VERSION` と、`sw.js` の `CACHE` の番号を1つ上げる
2. コミットして GitHub に push
3. `.\deploy.ps1` を実行（ログインが切れていたら、ブラウザで Cloudflare の「Allow」を押す）
4. 公開先を開き、画面いちばん下のバージョンが上がっていることを確認

手元で試すとき：`python -m http.server 8766 --directory .` で http://localhost:8766 を開く。
