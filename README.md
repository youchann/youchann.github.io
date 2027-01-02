# youchann.github.io

個人開発アプリのサポートページとプライバシーポリシーを配信する GitHub Pages のリポジトリ。

App Store Connect は提出時にプライバシーポリシーURLとサポートURLを必須で要求するため、その実体をここに置いている。
Google Cloud の OAuth 同意画面も、外部向けの本番モードにするにはホームページ URL とプライバシーポリシー URL を必須で要求するので、YouTube 投稿ツール（ai-bgm-lab リポジトリ）の分もここに置く。独自ドメインは取得しておらず、ホスティング費用は¥0。

## 構成

| パス | URL | 内容 |
|---|---|---|
| `index.html` | `/` | アプリ一覧 |
| `hiit-forge/index.html` | `/hiit-forge/` | HIIT Forge サポート（日本語）**← ASC のサポートURL** |
| `hiit-forge/en/index.html` | `/hiit-forge/en/` | 同上（英語） |
| `hiit-forge/privacy/index.html` | `/hiit-forge/privacy/` | HIIT Forge プライバシーポリシー（日本語）**← ASC のプライバシーポリシーURL** |
| `hiit-forge/privacy/en/index.html` | `/hiit-forge/privacy/en/` | 同上（英語） |
| `kabe/index.html` | `/kabe/` | Kabe サポート（日本語）**← ASC のサポートURL** |
| `kabe/en/index.html` | `/kabe/en/` | 同上（英語） |
| `kabe/privacy/index.html` | `/kabe/privacy/` | Kabe プライバシーポリシー（日本語）**← ASC のプライバシーポリシーURL** |
| `kabe/privacy/en/index.html` | `/kabe/privacy/en/` | 同上（英語） |
| `maitsuki/index.html` | `/maitsuki/` | まいつき サポート（日本語のみ。アプリが日本語のみのため）**← ASC のサポートURL** |
| `maitsuki/privacy/index.html` | `/maitsuki/privacy/` | まいつき プライバシーポリシー（日本語のみ）**← ASC のプライバシーポリシーURL** |
| `oshi-tsucho/index.html` | `/oshi-tsucho/` | 推し通帳 サポート（日本語のみ。アプリが日本語のみのため）**← ASC のサポートURL** |
| `oshi-tsucho/privacy/index.html` | `/oshi-tsucho/privacy/` | 推し通帳 プライバシーポリシー（日本語のみ）**← ASC のプライバシーポリシーURL** |
| `sudare/index.html` | `/sudare/` | Sudare サポート（日本語のみ。アプリが日本語のみのため）**← ASC のサポートURL** |
| `sudare/privacy/index.html` | `/sudare/privacy/` | Sudare プライバシーポリシー（日本語のみ）**← ASC のプライバシーポリシーURL** |
| `shizukuno/index.html` | `/shizukuno/` | YouTube チャンネル Shizukuno の紹介（日本語）**← Google OAuth のホームページ URL** |
| `shizukuno/en/index.html` | `/shizukuno/en/` | 同上（英語） |
| `shizukuno/privacy/index.html` | `/shizukuno/privacy/` | 投稿ツール Shizukuno Uploader のプライバシーポリシー（日本語）**← Google OAuth のプライバシーポリシー URL** |
| `shizukuno/privacy/en/index.html` | `/shizukuno/privacy/en/` | 同上（英語） |

## 方針

- 素の静的HTML。ビルド不要、依存なし（`.nojekyll` で Jekyll も通さない）
- 外部リソースを一切読み込まない。アクセス解析・フォント・CDN・JavaScript なし
  （「何も収集しない」と書いたページがトラッカーを積んでいたら本末転倒なので）
- 日本語と英語で**同一の事実**を書く。プライバシーポリシーで両言語の内容がずれるのは事故
- **アプリ側のリポジトリで GitHub Pages を有効にしない**。同名リポジトリの Project Pages は
  このユーザーサイトの同名パス（`youchann.github.io/kabe/` など）を上書きしてしまう
- ポリシーの記述は実装より先に決まっている制約でもある。アプリ側の挙動を変えるときは、
  このページと矛盾しないか先に確認する（特に診断ログに含める項目）
