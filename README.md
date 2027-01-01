# ポンピングワールド — 全17地域・全50ステージ (PWA)

「ポンピングワールド風（ボール速度75%版）」HTMLゲームを、元のゲーム内容・挙動を変更せずオフライン対応の Progressive Web App（PWA）としてパッケージ化したリポジトリです。

## 構成ファイル

- `index.html` — ゲーム本体（元HTMLにPWA用メタタグ・マニフェスト参照・Service Worker登録処理のみ追加）
- `manifest.webmanifest` — Web App Manifest（横画面推奨・standalone表示・アイコン定義）
- `sw.js` — オフライン動作・キャッシュ更新用 Service Worker
- `icons/`
  - `icon.svg` — ベクターアイコン
  - `icon-192.png` — 192x192 PNG アイコン
  - `icon-512.png` — 512x512 PNG アイコン
  - `icon-512-maskable.png` — 512x512 maskable アイコン（セーフゾーン確保）
  - `apple-touch-icon.png` — 180x180 iOS ホーム画面アイコン

## ローカル起動・確認

Service Worker は `https://` または `http://localhost`（`127.0.0.1`）環境で有効になります。

```bash
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開いてください。

## 主なゲーム仕様

- 全17地域・全50ステージ収録（タイトル画面から `STAGE SELECT` で選択可能）
- ボール速度 75% 調整版（`BALL_TIME_SCALE = 0.75`）
- 縦画面でも自動的に横画面レイアウトへ回転表示（回転切替・全画面ボタン搭載）
- 外部通信ゼロの完全ローカル動作・ハイスコア／アンロック状態は `localStorage` に保存
