---
name: deploy-artifact
description: 作った HTML 資料（Artifact）を motty93/artifacts に入れ、Cloudflare Workers の自分のドメインで配る。公開（URL を知っていれば誰でも）と非公開（Cloudflare Access でログインした人だけ）を資料ごとに選ぶ。「/deploy-artifact」「この資料をデプロイして」「Workers に載せて」「自分のドメインで公開して」で使用。
argument-hint: [載せる HTML のパス（省略時は直前に作った資料）]
---

# Deploy Artifact

claude.ai の Artifact は既定で非公開で、共有メニューを操作しないと他人は開けない。渡す相手が決まっている資料や、あとから参照する資料を、自分のドメインで配れる形にする。

- リポジトリ: `~/github.com/motty93/artifacts`
- 置き方・メタデータ・デプロイ・Cloudflare 側の設定は、そのリポジトリの `README.md` に従う（このスキルには書かない。両方に書くと片方が古くなる）
- デプロイは main への push で Cloudflare（Workers Builds）が実行する。手元からは出さない

## 載せるかどうか

- あとから参照する資料、URL で人に渡す資料 → 載せる
- セッション限りの使い捨て（一時的なチェックリスト、確認用の下書き）→ claude.ai の Artifact のままでよい
- 迷ったら本人に聞く

## どちらのサイトに置くか

**本人に聞いて決める。推測で公開側に置かない。** 非公開のものを公開側に置く事故だけが取り返しがつかない（URL を知っていれば誰でも開け、キャッシュや索引に残る）。逆向きの間違いは、非公開側に置いて「見えない」と言われるだけで済む。

- 公開（`sites/public/`）: 社外の人にも見せてよい。個人情報・社内の話・裏の取れない数字を含まない
- 非公開（`sites/private/`）: それ以外。Cloudflare Access のポリシーで開ける人を決める
- **会社の機密を含む資料は、このリポジトリに置かない。** polaris の中身・顧客データ・社外に出せない数字を含むものは、polaris の `docs/artifacts/` に置いて `artifacts.growthhack.dev` で配る。こちらは個人アカウントで、会社の権限管理の外にあるため

## ワークフロー

1. 載せるかと、どちらのサイトかを決める
2. リポジトリの決まったパスに HTML を置く（スクラッチパッドに書いてからコピーせず、直接書く）
   - ラジオボタンやテキストエリアの値を残したいページは、`template.html` をコピーして作る。保存は htmx、画面の中の状態は Alpine（詳しくは README）
3. メタデータを入れる。claude.ai でも公開している資料は `artifact-url` にその URL も入れる
4. `npm run index` で索引を作り直し、出た警告を潰す。索引は手で書かない
5. `npm run dev`（非公開側は `npm run dev:private`）で開き、崩れとリンク切れを直す
6. 公開後の URL と「誰が開けるか」を報告し、コミットと push を「## あなたがやること」で渡す。push でデプロイが走るので、初回は README の「Cloudflare 側の設定」が済んでいるか先に確かめる

## 罠

- 非公開サイトの URL を人に渡す前に、ログアウトした状態のブラウザで開き、ログイン画面に移ることを確かめる。Access は Worker 単位の設定なので、管理画面で外れていても見た目では気づけない
- 索引と各サイトの `lib/` は生成物で git に入らない。Cloudflare 側の Build command（`npm run index`）が外れていると、索引も htmx・Alpine も無いサイトになる
- Artifact 用に書いた HTML をそのまま置かない。doctype・charset・head が無いと文字化けしてスタイルも崩れる（claude.ai は公開時に包んでいる）。`npm run index` の警告で分かる
- 急ぐときだけ手元から `npm run deploy` を使う。その前に `npx wrangler whoami` で個人アカウントに入っていることを確かめる（会社のアカウントへ誤って出さないため）
- 索引づくりは Node で書いてある。テキスト処理に Python を使わない
