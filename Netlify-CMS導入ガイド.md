# Netlify CMS  
## イントロダクション  
Netlify CMSはオープンソースのCMS．大概の静的サイトジェネレーターに対応している．  
ReactアプリケーションでGithHubやGitLab, BitbucketAPIを使ったGitワークフローのラッパーの役割をする．  

- **ウェブベースUI**: リッチテキスト編集，リアルタイムプレビュー，そしてドラッグ&ドロップメディアアップロード．  
- **マルチプラットフォーム**: 多くの静的サイトジェネレーターで機能する．  
- **簡単導入**: 2ファイルをサイトに追加するだけ．バックエンドとの接続はビルドプロセスに追加するかCDNにリンクするだけ．  
- **モダンな認証**: GitHubやGitLab，BitbucketまたはJSON web tokenが使える．  
- **柔軟なコンテンツタイプ**: カスタムフィールドとコンテンツタイプを無制限に指定できる．  
- **拡張可能**: カスタムしたプレビュー，UIウィジェット，エディタプラグインを作成可能．   

## Netlify CMS vs. Netlify  
- Netlify CMSを使って，Netlifyを使わずにサイトをCIやホスティング，CDNなどにデプロイすることができる  
- Netlifyを使って，Netlify CMSを使わずにエディタで静的サイトを編集することができる  
- Netlify CMSとNetlifyを一緒に使えばワンクリックで強力なCMSサイトが手に入る！  

ref: [Introduction - netlify cms](https://www.netlifycms.org/docs/intro/)  
# サイトに導入する  
## ファイル構成  
`admin`フォルダにNetlify CMSの全ファイルが入る．どこにこのフォルダを置くかは静的サイトジェネレーターによる．  
Hugoの場合は，`/static`．  

### admin/index.html  
１つ目のファイル，`admin/index.html`，はNetlify CMSの管理画面のエントリーポイント．`yoursite.com/admin`からアクセスできる．  

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Content Manager</title>
</head>
<body>
  <!-- Include the script that builds the page and powers Netlify CMS -->
  <script src="https://unpkg.com/netlify-cms@^2.0.0/dist/netlify-cms.js"></script>
</body>
</html>
```

### admin/config.yml  
2つ目のファイル，`admin/config.yml`，はNetlify CMS導入の心臓部でちょっと複雑．Netlifyを使う場合はまぁまぁ単純．  

Netlify, GitHubを利用した場合の設定例  
```yaml
# バックエンドプロトコルと公開するbranchを指定
backend:
  name: git-gateway
  branch: master # Branch to update (optional; defaults to master)
# 下書き，レビュー，投稿承認のインタフェースを有効にする
# 通常CMSで保存した内容は直接`backend`で指定したbranchにpushされる
publish_mode: editorial_workflow
# エディタからドラッグ&ドロップで画像をアップロードするときの保存先
media_folder: "static/images/uploads" # Media files will be stored in the repo under static/images/uploads
# ビルド後の公開されたサイト上でのメディアの場所
public_folder: "/images/uploads" # The src attribute for uploaded media will begin with /images/uploads
# Netlify CMS設定の心臓部
# コンテンツタイプとエディタのフィールド（UI）を定義する
# see: https://www.netlifycms.org/docs/configuration-options/
collections:
  - name: posts
    slug: "{{year}}-{{month}}-{{day}}_{{slug}}"
    fields:
      - label: "Title"
        name: "title"
        widget: "string"
        pattern: ['.{20.}', "Must have at least 20 characters"]
      - label: "Body"
        name: "body"
        widget: "markdown"
```

ref: [Configuration Options - nerlify cms](https://www.netlifycms.org/docs/configuration-options/)  

## 認証  
Netlifyが簡単に始められるのでそれを利用する．もちろん，認証に違うバックエンドを利用することもできる．その場合は[Backends](https://www.netlifycms.org/docs/backends-overview/)ドキュメントを参照のこと．  

### Netlifyを設定する  
NetlifyはIdentityと呼ばれる認証サービスを提供している．これを利用するために，サイトのリポジトリをNetlifyと接続する．  
今回はこの作業は完了している．  

### IdentityとGit Gatewayを有効にする  
IdentityとGit GatewayはCMS管理ユーザにGitの権限を与えずにサイトを管理させることができる．  
Netlifyのサイトダッシュボードから:
1. **Settings > Identity**で**Enable Identity service**を選択  
2. **Registration preference**の**Open**または**Invite only**を選択．多くの場合，招待されたユーザだけがCMSにアクセスできることが望まれるはずだ．
3. GoogleやGitHubなどのサービスによるone-clickログインを許可するなら，**External providers**から利用するサービスのチェックボックスにチェックする．  
4. **Services > Git Gateway**までスクロールして，**Enable Git Gateway**をクリックする．これはGitホストを認証し，API access tokenを生成する．このとき，**Roles**は空のままにしておく．詳しくは[Netlify Identity documentation](https://docs.netlify.com/visitor-access/identity/)を参照のこと．  

### Netlify Identityウィジェットを追加する  
バックエンドで認証の準備ができたら，接続するためのフロントエンドが必要．次のスクリプトタグを２箇所に埋め込むだけ．  

```html
<script src="https://identity.netlify.com/v1/netlify-identity-widget.js"></script>
```
これを`admin/index.html`の`<head>`に追加する．  
同様に，サイトのメインページの`<head>`タグに追加する．すなわち，サイトのデフォルトテンプレートか"partical"とか"include"テンプレートに仕込む必要がある．もしくは，Netlifyが提供している[Script Injection](https://docs.netlify.com/site-deploys/post-processing/snippet-injection/)機能が使える．  

ユーザがログインするとき，ログインが終わったらCMSにリダイレクトするために以下のスクリプトをサイトのメインページの`<body>`タグを閉じる直前に挿入する．
```html
<script>
  if (window.netlifyIdentity) {
    window.netlifyIdentity.on("init", user => {
      if (!user) {
        window.netlifyIdentity.on("login", () => {
          document.location.href = "/admin/";
        });
      }
    });
  }
</script>
```
注：このスクリプトはIE11じゃ動かない

### CMSにアクセスする  
準備完了！CMSにアクセスしてみる．  

ref: [Add to Your Site - netlify cms](https://www.netlifycms.org/docs/add-to-your-site/)  