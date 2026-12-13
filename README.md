# win-wallpaper-saver

[English](#english) | [日本語](#日本語)

---

## English

**win-wallpaper-saver** is a lightweight, zero-installation Windows batch script that backs up your current desktop wallpaper into your Pictures folder as a timestamped `.jpg` file simply by double-clicking.

### Features

- **Simple Execution:** Just double-click the `.bat` file to save your current wallpaper immediately. No installation or background processes required.
- **Automatic Folder & Timestamp Naming:**
  - Automatically creates a `SavedWallpapers` folder inside your Windows Pictures directory (supports custom Pictures folder locations such as OneDrive).
  - Appends a timestamp (`WallpaperYYMMDDHHMMSS.jpg`) so previously saved wallpapers are never overwritten.
- **Zero Dependencies:** Uses only built-in Windows Command Prompt and PowerShell commands—no third-party tools or runtime installations needed.

### Tested Environments

- Confirmed working with **Bing Wallpaper**.

### Specification

| Item | Detail |
| :--- | :--- |
| **Source Path** | `%APPDATA%\Microsoft\Windows\Themes\TranscodedWallpaper` |
| **Destination Folder** | `%USERPROFILE%\Pictures\SavedWallpapers` (auto-created) |
| **Output Filename** | `WallpaperYYMMDDHHMMSS.jpg` (e.g., `Wallpaper261213192430.jpg`) |

> **Note on Windows Spotlight & Slideshow:**
> Windows only generates the `TranscodedWallpaper` cache file when your background is set to **Picture** (or updated via apps like Bing Wallpaper that set the desktop image). If your background is set to built-in **Windows Spotlight** or **Slideshow**, the file will not exist in the Themes folder and the script will display `Error: TranscodedWallpaper not found.`

### Usage

1. Get the script using **either** method:
   - **Download ZIP:** Click the green **`<> Code`** button near the top of this repository page, select **`Download ZIP`**, and extract the archive.
   - **Clone via Git:**
     ```bash
     git clone https://github.com/shiro-qube/win-wallpaper-saver.git
     ```
2. Double-click **`SaveWallpaper.bat`**.
3. Confirm the green `Saved: ...` message in the console window, then press `Enter` to exit.

### Project Structure

```text
win-wallpaper-saver/
├── README.md
├── LICENSE
└── SaveWallpaper.bat
```

### Disclaimer

- **Personal Use Only:** This tool is intended strictly for personal, non-commercial use.
- **Copyright & Redistribution:** Wallpapers obtained through third-party wallpaper applications (such as Bing Wallpaper) remain the property of their respective copyright holders. Do **not** redistribute, republish, or use saved images outside the terms of service of the original provider.
- **Use at Your Own Risk:** This software is provided "as is", without warranty of any kind. The author assumes no responsibility for any damages, data loss, or issues resulting from the use of this script.

### Contributing

Issues and Pull Requests are welcome!
- **Edge-case environments:** If the script fails to resolve your Pictures directory or encounters permission issues on a specific Windows version, please open an issue with the error message displayed in the console.

### License

[MIT License](LICENSE)

---

## 日本語

**win-wallpaper-saver** は、現在設定されているWindowsのデスクトップ壁紙を、ダブルクリックするだけでピクチャフォルダ内にタイムスタンプ付きの `.jpg` ファイルとして保存できる軽量なバッチスクリプトです。

### 特徴

- **手軽な実行:** `.bat` ファイルをダブルクリックするだけで現在の壁紙を即座にバックアップできます。インストールや常駐ソフトは不要です。
- **保存先フォルダの自動作成＆タイムスタンプ命名:**
  - ピクチャフォルダ内に `SavedWallpapers` フォルダを自動作成します（OneDrive等でピクチャフォルダの場所を変更している環境にも対応）。
  - ファイル名に実行日時（`WallpaperYYMMDDHHMMSS.jpg`）を付与するため、過去に保存した壁紙が上書きされません。
- **外部ツール不要:** Windows標準のコマンドプロンプトとPowerShellのみで動作するため、追加のランタイムやライブラリの導入は一切不要です。

### 動作確認済み環境

- **Bing Wallpaper** にて動作確認済みです。

### 仕様一覧

| 項目 | 内容 |
| :--- | :--- |
| **コピー元ファイル** | `%APPDATA%\Microsoft\Windows\Themes\TranscodedWallpaper` |
| **保存先フォルダ** | ピクチャフォルダ内の `SavedWallpapers`（未作成時は自動作成） |
| **出力ファイル名** | `WallpaperYYMMDDHHMMSS.jpg`（例: `Wallpaper261213192430.jpg`） |

> **Windows スポットライト・スライドショー設定時の仕様について:**
> Windowsの個人用設定で背景が **「画像」** に設定されている場合（またはBing Wallpaper等の壁紙アプリ経由で設定されている場合）に `TranscodedWallpaper` が生成されます。Windows標準の **「Windows スポットライト」** や **「スライドショー」** に設定されている場合は対象ファイルが存在しないため、`Error: TranscodedWallpaper not found.` と表示されます。

### 使い方

1. 以下の**どちらか**の方法でファイルを入手します。
   - **ZIPでダウンロード:** このページ上部にある緑色の **`<> Code`** ボタンをクリックし、**`Download ZIP`** を選択してダウンロード後、ZIPファイルを解凍します。
   - **Gitでクローン:**
     ```bash
     git clone https://github.com/shiro-qube/win-wallpaper-saver.git
     ```
2. **`SaveWallpaper.bat`** をダブルクリックして実行します。
3. 黒い画面に緑色で `Saved: ...` と表示されたことを確認し、`Enter` キーを押してウィンドウを閉じます。

### ディレクトリ構造

```text
win-wallpaper-saver/
├── README.md
├── LICENSE
└── SaveWallpaper.bat
```

### 注意事項・免責事項

- **個人利用限定:** 本ツールは個人での私的利用のみを目的としています。
- **著作権および再配布の禁止:** 第三者の壁紙アプリ（Bing Wallpaper など）を通じて取得・表示された画像の著作権は各権利者に帰属します。保存した画像の再配布・公開、または提供元の利用規約に反する利用は行わないでください。
- **自己責任での利用:** 本スクリプトの使用によって生じたいかなる損害や不具合についても、作者は一切の責任を負いません。ご自身の責任においてご利用ください。

### コントリビュート（貢献）

バグ報告・改善提案・Pull Requestを歓迎します！
- **環境依存の不具合報告:** 特定のWindows環境でピクチャフォルダのパス取得に失敗する場合やエラーが出る場合は、画面に表示された `Error:` メッセージを添えてIssueでお知らせください。

### ライセンス

[MIT License](LICENSE)
