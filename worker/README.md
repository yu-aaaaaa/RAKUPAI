# ラクパイ ⇔ Claude 中継（Cloudflare Worker）

ゲームオーバー画面の「Claudeのひとこと」を出すための小さなサーバーです。
ゲームは結果の数字（点数・役など）だけを送り、Worker が Claude に文章を頼んで、返事の文だけをゲームに返します。

- APIキーは Cloudflare の「シークレット」に入れるので、ブラウザやGitHubには出ません
- 呼べるのは `ALLOWED_ORIGINS` に書いたページだけ（既定は `https://yu-aaaaaa.github.io`）
- 受け付けるのは決まった形の結果データだけ（2KBまで）。文章はWorkerの中で組み立てるので「何でも聞けるClaude」としては使えません
- 1つのIPアドレスから 60秒に10回まで
- モデルは `wrangler.toml` の `MODEL`（既定 `claude-haiku-5-5`）

## 公開の手順（初回だけ）

1. Cloudflare のアカウントを作る（無料プランで可）: https://dash.cloudflare.com/sign-up
2. Claude API のキーを作る: https://platform.claude.com/ の「API Keys」。支払い設定も必要です
3. パソコンでこのフォルダを開いて、次を順に実行（Node.js 20以上が必要）

```sh
cd worker
npm install
npx wrangler login                          # ブラウザで Cloudflare にログイン
npx wrangler secret put ANTHROPIC_API_KEY   # 聞かれたら APIキーを貼り付ける（画面には出ません）
npx wrangler deploy
```

4. 最後に表示される `https://rakupai-claude.<あなたのサブドメイン>.workers.dev` が Worker のURLです
5. `index.html` の次の行にそのURLを入れて main に反映すると、機能がオンになります

```html
<meta name="rakupai-claude" content="https://rakupai-claude.xxxx.workers.dev">
```

空のままなら機能はオフで、ゲームは今までどおり動きます。

## 動作確認

```sh
curl -X POST https://rakupai-claude.xxxx.workers.dev \
  -H 'Origin: https://yu-aaaaaa.github.io' -H 'Content-Type: application/json' \
  -d '{"kind":"result","stats":{"score":5400,"ments":12,"yaku":[["一盃口",2]]}}'
# → {"text":"……"}
```

ゲーム側は、meta を書き換えずに `?ai=<WorkerのURL>` を付けて開いても試せます。

## ローカルで試す（APIキーなし）

`worker/.dev.vars`（Gitには入りません）に次を書くと、本物の代わりに偽のClaudeサーバーへつなげられます。

```
ANTHROPIC_API_KEY=test
ANTHROPIC_BASE_URL=http://127.0.0.1:8899
ALLOWED_ORIGINS=http://127.0.0.1:8080
```

```sh
npx wrangler dev --port 8787             # Worker
python3 -m http.server 8080              # リポジトリ直下で。ゲームは http://127.0.0.1:8080/?ai=http://127.0.0.1:8787
```

本物のキーで試すなら `.dev.vars` に本物の `ANTHROPIC_API_KEY` を書き、`ANTHROPIC_BASE_URL` の行を消します。

## 料金の目安

1回のひとことで入力・出力あわせて数百〜千トークンほど。Haiku 5.5 なら1回あたり約0.1円以下です。
使いすぎが心配なら Claude Console で月の上限額を設定してください。
