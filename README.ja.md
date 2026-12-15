<p align="center"><img src="media/icon.png" width="96" alt=""></p>

# YouTube Music Player for VS Code

[English](README.md) · [한국어](README.ko.md) · **日本語** · [简体中文](README.zh-CN.md)

VS Code で YouTube Music と YouTube の音楽を聴いたり、YouTube の動画を観たりできます。（非公式の拡張機能）

![サイドバーのプレーヤー、リスト、再生キュー、YouTube](docs/images/screenshots-en.png)

## 機能

- **探して再生**: 聴きたい曲や観たい動画を探して再生できます。
- **YouTube Music に似た画面**: サイドバーで見慣れたプレーヤーと再生キュー、シャッフル・リピートが使えます。
- **VS Code のタブで YouTube**: エディターのタブで YouTube の動画を観られます。
- **自分のライブラリ**: 一度ログインすれば、自分の再生リスト、高評価、登録チャンネルが見られます。
- **ステータスバーで操作**: ステータスバーやショートカットで再生、一時停止、次の曲へ。

## はじめに

1. アクティビティバーのアイコンをクリックしてサイドバーを開きます。
2. `YouTube Musicを開く` または `YouTubeを開く` をクリックします。
3. （任意）右上の人のアイコンから Google アカウントにログインします。

**必要なもの**: Chrome、Edge、Whale、Brave、Vivaldi のいずれか。既定のブラウザがこのどれかならそれを使い、そうでなければ Chrome か Edge を探します（Windows には Edge が入っています）。このブラウザが画面外で YouTube を再生するので、別のウィンドウは出ません。普段使いのブラウザのプロファイルには触れません。

## 設定

| 設定 | 既定値 | 説明 |
| --- | --- | --- |
| `vscodeYoutube.player.display` | `vscode` | `vscode`: VS Code 内で再生 · `window`: 小さな別ウィンドウ |
| `vscodeYoutube.browser.path` | 自動 | プレーヤーとして使うブラウザの実行ファイル |
| `vscodeYoutube.statusBar.enabled` | `true` | ステータスバーのプレーヤー |
| `vscodeYoutube.language` | 自動 | 表示言語（`ja`、`en`、`ko`、`zh-cn`）。空なら VS Code の言語 |
| `vscodeYoutube.video.fitToWindow` | `true` | 動画ページで動画だけを全体に表示 |
| `vscodeYoutube.window.closeWithVSCode` | `true` | VS Code を閉じるとプレーヤー用ブラウザも閉じる |

## コマンド

コマンドパレットで `YouTube Music Player:` から探せます。開く、再生/一時停止、次へ、前へ、シャッフル、リピート、ミュート、音量を上げる・下げる・選ぶ、アカウント、表示言語、PIP、診断情報のコピーがあります。キーボードショートカットも割り当てられます。

## プライバシー

- すべてお使いのコンピューターの中で動きます。外部のサーバーや API は使わず、データはどこにも送りません。
- ログイン情報はこの拡張機能専用のブラウザプロファイルにだけ保存されます。ログアウトするとその Cookie だけを消します。
- 広告ブロック、ダウンロード、再生制限の回避などの機能はありません。ブラウザで YouTube を観るのと同じです。

## 困ったときは

コマンドパレットで `YouTube Music Player: 診断情報をコピー` を実行すると、状態と最近のログがクリップボードにコピーされます（ユーザー名とメールアドレスは伏せられます）。何が起きたかと一緒に [GitHub Issue](https://github.com/21HoKim/youtube-music-player-vscode/issues) に書いてください。

> YouTube と YouTube Music は Google LLC の商標です。この拡張機能は Google・YouTube とは関係のない個人のプロジェクトです。
