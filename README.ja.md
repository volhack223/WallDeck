<p align="center">
  <img src="docs/images/icon.png" alt="WallDeck Icon" width="108" />
</p>

<h1 align="center">WallDeck</h1>

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README.en.md">English</a> | <b>日本語</b>
</p>

<p align="center">
  <a href="https://github.com/volhack223/WallDeck/releases/latest">
    <img src="https://img.shields.io/github/v/release/volhack223/WallDeck?style=flat-square&color=0969da&label=Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/volhack223/WallDeck/releases">
    <img src="https://img.shields.io/github/downloads/volhack223/WallDeck/total?style=flat-square&color=8250df&label=Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Free-No%20Ads-1f883d?style=flat-square" alt="Free & No Ads" />
</p>

<p align="center">
  Android 向け高フレームレート（120Hz）ライブ壁紙＆Steam ワークショップ独立クライアント<br/>
  <b>Web インタラクティブ壁紙・動画壁紙・Scene 壁紙・ローカル画像の動的化・ホーム／ロック画面別プレイリスト</b>対応<br/>
  <b>クローズドソース・永久無料・広告なし・転売厳禁</b>
</p>

> 🐾 **にゃんっ～WallDeck の秘密基地へようこそ！マスコットの「ジーミー（姫咪）」だよ～**  
> Android スマホでぬるぬる **120Hz ライブ壁紙** を動かしたり、**Steam ワークショップ** に直結したり、お気に入りの端末画像に呼吸ズームやパーティクル演出をつけたい？ぜ～んぶジーミーと WallDeck に任せてにゃ！✨

> [!IMPORTANT]
> **Steam ＆ ワークショップ直結対応**：CM ノードのローカルキャッシュとデュアルルート並行接続により、安定したログイン・閲覧・8 スレッド高速ダウンロードを実現しています。
>
> **ご利用の前提条件**：
> 1. アプリ内の「アカウント」タブから Steam にログイン・認証してください（認証情報は端末内に暗号化保存され、第三者サーバーへ送信されません）。
> 2. ログインする Steam アカウントで正規版 **Wallpaper Engine** を所持している必要があります。

> [!WARNING]
> **💢 ジーミーのシャーッ！警告（公式配布・転売防止）**：
> - 本アプリは **[volhack223](https://github.com/volhack223)** が個人開発し、現在は無断再パッケージや転売を防ぐため**クローズドソース・永久無料**で配布していますにゃ。**今後の安定化やコミュニティの反響次第で、段階的なオープンソース化も検討予定です！**
> - **有料グループ、ライセンスキー、会員制、有料ダウンロード代行などは一切存在しません。** 有料で購入された場合は転売被害ですので、速やかに返金申請・通報してくださいにゃ！
> - 必ず本リポジトリの **[Releases](https://github.com/volhack223/WallDeck/releases)** からダウンロードし、SHA-256 チェックサムを照合してからインストールしてください。アプリ上部に赤い「非公式署名／改ざん警告」が表示された場合は直ちにアンインストールしてください。

> **免責事項**：本アプリは正規 Steam ユーザー向けの非公式・独立無料ツールであり、Valve、Steam、および Wallpaper Engine 公式とは一切関係ありません。海賊版コンテンツや保護解除機能は提供しません。

---

## 機能プレビュー

### 1. ホーム画面エフェクトと自由な構図調整
120Hz 高リフレッシュレートでのホーム／ロック画面描画に対応。ローカル画像・動画・Scene 壁紙のドラッグ移動、ピンチ拡大縮小、自由回転に加え、ジャイロ視差、呼吸ズーム、タップ波紋、5 種類のパーティクル演出を備えています。Scene 壁紙はリアルタイムのパラメータ調整やレイヤー単位の ON/OFF にも対応。

| 壁紙設定とダイナミックエフェクト | 画面フィット＆自由構図（拡大縮小・回転） |
| :---: | :---: |
| <img src="docs/images/01_desktop_effects.jpg" alt="壁紙設定とエフェクト" width="260" /> | <img src="docs/images/02_adaptive_composition.jpg" alt="自由構図調整" width="260" /> |

### 2. ローカルライブラリと Steam ワークショップ直結
ローカルライブラリとワークショップの双方で **1 / 2 / 3 / 4 列** 表示切替に対応。年齢制限・カテゴリ・並び替えフィルターや端末内の画像・動画・ZIP 一括インポートに加え、ワークショップ側ではダウンロード済みバッジ、8 スレッド並列ダウンロード（一時停止・レジューム・キャンセル）、通知バー進捗表示を備えています。

| ローカルライブラリ（複数列表示） | Steam ワークショップ直結（取得済みバッジ） | ワークショップ多条件フィルター |
| :---: | :---: | :---: |
| <img src="docs/images/03_local_library.jpg" alt="ローカルライブラリ" width="240" /> | <img src="docs/images/04_workshop_direct.jpg" alt="Steam ワークショップ" width="240" /> | <img src="docs/images/07_workshop_filters.jpg" alt="ワークショップフィルター" width="240" /> |

### 3. プレイリスト切替と省電力管理
複数プレイリストの作成、ホーム／ロック画面の個別設定、タイマー・ランダム切替、音声制御に対応。リアルタイム消費電力モニターを内蔵し、120Hz / 60Hz / 30Hz の FPS 上限設定や描画倍率調整のほか、画面消灯時や他アプリ起動時は自動で 0Hz ディープスリープへ移行します。

| マルチプレイリスト設定 | 消費電力モニター＆FPS／解像度管理 |
| :---: | :---: |
| <img src="docs/images/05_playlist_rotation.jpg" alt="プレイリスト設定" width="260" /> | <img src="docs/images/06_power_management.jpg" alt="省電力管理" width="260" /> |

---

## 主な特徴

- **Steam ワークショップ直結クライアント**：ログイン保持、ノードキャッシュによる高速再接続、**8 スレッド高速ダウンロード**（一時停止・再開・キャンセル対応）。
- **全形式ライブ壁紙エンジン**：**Web インタラクティブ壁紙**、**動画壁紙**（縦横切替・シーク・倍速・A-B ループ）、**Scene 壁紙**（リアルタイム調整・レイヤー切替）、**ローカル画像／動画の動的化**（WebP / GIF 対応）。
- **マルチカラム表示**：ローカルライブラリ・ワークショップともに **1 列 / 2 列 / 3 列 / 4 列** をワンタップ切替。
- **徹底した省電力設計**：FPS 上限（120Hz / 60Hz / 30Hz）、Web 描画倍率（2.0x / 1.5x / 1.0x）、低バッテリー時自動停止、バックグラウンド・消灯時の 0Hz スリープ。
- **改ざん防止＆プライバシー保護**：公式署名チェックを内蔵。通常時はデバッグログを非表示とし、トークンを自動マスクした `.txt` エラーログ出力に対応。

## ダウンロードとインストール

1. **[Releases](https://github.com/volhack223/WallDeck/releases)** ページから最新の `WallDeck-vX.Y.Z-release.apk` をダウンロードします。
2. ファイルの **SHA-256 チェックサム** がリリースページ記載の値と一致することを確認してインストールします。
3. **「アカウント」** タブで正規版 **Wallpaper Engine** を所持している Steam アカウントにログイン・認証します。
4. **「ワークショップ」** から壁紙を直接ダウンロードするか、**「ライブラリ」** から端末内の画像・動画・ZIP をインポートします。
5. 構図やエフェクトを調整し、ホーム画面またはロック画面に適用してください。

### 動作環境

- Android 8.0（API 26）以上（Android 12+ および 120Hz 対応端末を推奨）

## 不具合報告（エラーログ添付）

クラッシュやログイン不具合、描画異常が出たら **[Issues](https://github.com/volhack223/WallDeck/issues)** からジーミーと作者に教えてにゃ：
1. アプリの **「アカウント」** タブ下部にある **「フィードバックとエラーログ」** カードを開きます；
2. **「エラーログを書き出す (.txt)」** をタップします（認証情報は自動で伏字処理され、端末機種・バージョン・エラー記録のみ含まれます）；
3. 端末機種・Android バージョン・再現手順・書き出した `.txt` ログを添えて Issue を作成してください。

## 作者＆オープンソース予定

- 作者：[volhack223](https://github.com/volhack223)
- 現在はクローズドソースの永久無料ソフトとして配布しています（二次配布・再パッケージ・透かし除去・商用転売は厳禁）。**今後の安定化や反響次第でオープンソース化も検討予定です。** 気に入ったらぜひ Star でジーミーにお魚をプレゼントしてにゃ！🐾
