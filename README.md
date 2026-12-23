# OTORA

**Android 向け Bluetooth オーディオ・再生情報モニター**

接続中の Bluetooth 機器のコーデック・サンプリング周波数・ビット深度・ビットレートに加え、再生アプリが申告する原音源メタデータや、リアルタイムのスペクトラムアナライザー／VUメーター／ベクトルスコープ／スペクトログラムをひとつの画面とホーム画面ウィジェットで確認できるアプリです。

[![Latest Release](https://img.shields.io/github/v/release/yukicchi-world/otora-releases?label=Latest%20Release)](https://github.com/yukicchi-world/otora-releases/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Package](https://img.shields.io/badge/Package-app.otora.monitor-555)

> このリポジトリは **OTORA の公開 APK リリース配布用** リポジトリです。

---

## スクリーンショット

### 縦画面・ホーム画面ウィジェット

| 縦画面（スペクトラム・VUメーター） | 縦画面（レコード表示・LDAC） | ホーム画面ウィジェット | Bluetooth コーデック・送信設定 |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/portrait-spectrum-vu.png" width="200" alt="縦画面 スペクトラム・VUメーター"> | <img src="assets/screenshots/portrait-vinyl-vu.png" width="200" alt="縦画面 レコード表示・LDAC"> | <img src="assets/screenshots/home-widget.png" width="200" alt="ホーム画面ウィジェット"> | <img src="assets/screenshots/codec-settings.png" width="200" alt="Bluetooth コーデック・送信設定"> |

### 横画面

| 横画面（スペクトラム・VUメーター） | 横画面（カセット・ベクトルスコープ・スペクトログラム） |
| :---: | :---: |
| <img src="assets/screenshots/landscape-spectrum-vu.png" width="420" alt="横画面 スペクトラム・VUメーター"> | <img src="assets/screenshots/landscape-cassette-spectrogram.png" width="420" alt="横画面 カセット・ベクトルスコープ・スペクトログラム"> |

※ スクリーンショットには開発版の画面が含まれます。正式版（`public` チャンネル）では一部ベータ機能・試験的機能が非表示または無効化されています。

---

## 主な機能

- **Bluetooth 接続・コーデック情報表示**
  - 接続機器名、接続状態、A2DP 接続台数、選択中出力先、コーデック（`LDAC` / `LHDC V5` / `aptX Adaptive` 等）、サンプリング周波数、ビット深度、チャンネルモード、再生状態を表示します。
- **原音源メタデータ表示**
  - 公開メディアセッション等から取得した曲名・アーティスト名・アルバム名、音源仕様（例：`24 bit / 48 kHz / ALAC` や `16 bit / 44.1 kHz`）、再生形式ビットレート（アプリ報告値）を表示します。
- **リアルタイム音声ビジュアライザー**
  - スペクトラムアナライザー（ピークホールド付き）
  - L/R RMS VU メーター（capture dBFS 表示）
  - ベクトルスコープ（L/R PCM・M/S）
  - スペクトログラム（FFT 相対表示）
  - カセットテープ／レコード盤などの再生ビジュアル表示
- **Shizuku 連携・実送信ビットレート測定**
  - Shizuku 経由での追加情報取得（エンコーダー報告ビットレート・品質モード等）に対応しています。
  - Android 17 以上では、設定を保存していない場合に実送信ビットレート測定が初期オンになります。
  - Shizuku カード上で `DUMP` 権限の状態確認・付与ができます。
- **ホーム画面ウィジェット**
  - 接続機器・コーデック・ビットレート・曲情報・スペクトラムアナライザー・再生コントロールをホーム画面から確認・操作できます。
  - 3 行表示ウィジェットでは曲名とアーティスト名を分離して表示し、スクロール表示にも対応しています。
- **アプリ内アップデート確認**
  - `app.otora.monitor` パッケージに対応したアップデート確認機能を備えています。

---

## ダウンロード・導入手順

1. [Releases ページ](https://github.com/yukicchi-world/otora-releases/releases/latest) から最新の APK（`OTORA-x.x.x-public.apk`）をダウンロードします。
2. 端末で APK を開き、インストールします（提供元不明アプリのインストール許可が必要な場合があります）。
3. 起動後のガイドに沿って、必要な権限（通知・Bluetooth・メディア関連など）を許可してください。
4. Shizuku 連携・実送信ビットレート測定を利用する場合は、端末に Shizuku を導入・起動し、OTORA 内の設定カードから連携および `DUMP` 権限を付与してください。

### 最新リリース
- **バージョン**: `OTORA 1.0.1` (`v1.0.1`)
- **パッケージ名**: `app.otora.monitor`
- **APK サイズ**: 約 6.3 MB

---

## 注意事項

- **パッケージ名の変更について（1.0.0 以降）**
  - 正式公開にあたり、パッケージ名が `local.xperia.btviewer` から **`app.otora.monitor`** に変更されています。
  - 旧版（`local.xperia.btviewer`）からは設定・データを引き継げないため、新規インストールと再設定が必要です。
  - `1.0.0` 以降は同一パッケージのため、上書き更新でそのまま引き継げます。
- **表示値と実動作について**
  - コーデック・サンプリング周波数・ビット深度などの表示は接続設定値です。設定値や公開メタデータだけでは、実際の復号 PCM・SRC 回避・ロスレス伝送の実動作は断定できません。

---

## 不具合報告・フィードバック

不具合の報告や機能のご要望は、アプリ内のフィードバックボタン（GitHub / Discord / X）または [Issues](https://github.com/yukicchi-world/otora-releases/issues) からお寄せください。
