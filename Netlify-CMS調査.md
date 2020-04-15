
# Netlify CMS調査
## 観点
- 現環境でのNetlify CMS導入方法(InfoをCMSで追加、編集したい)
- リッチテキストで記入できるか
- Indentifyで複数アカウントの認証できるか
- Preview機能があるか、ある場合どの程度まで再現できるか

---

# Netlify CMS導入方法  
## 前提：現環境  
- Github
- Netlify
- Hugo

## 導入方法  
`/static`配下に`admin/index.html`と`admin/config.yml`を設置する．  
詳細は[Add to Your Site | Netlify CMS](https://www.netlifycms.org/docs/add-to-your-site/)を参照のこと．   
`admin/config.yml`の設定については[Configuration Options - Nerlify CMS](https://www.netlifycms.org/docs/configuration-options/)を参照のこと．  

## InfoをCMSで追加，編集する  
Netlify CMSは`admin/conig.yml`でそのUIを設定する．  
`collections`がそのkeyになるが，**File collections**という設定があり，これを利用すれば（トップページの？）Infoを編集するCMSを利用することができると思われる．  
詳細は[Collection Types | Netlify CMS](https://www.netlifycms.org/docs/collection-types/#file-collections)を参照のこと．  


# リッチテキストでの記入  
Introductionに
> **Fast, web-based UI**: With rich-text editing, real-time preview, and drag-and-drop media uploads.  

とあるので，できるはず．  
違う説明に利用されているが，エディタのスクリーンショットが乗っていたので掲載する．  
![editer-image](https://www.netlifycms.org/img/screen%20shot%202018-01-05%20at%204.25.07%20pm.png)  


# Identifyで複数アカウントの認証ができるか  
5ユーザまでなら無料でできる．  
詳細は[Plans and Pricing | Netlify](https://www.netlify.com/pricing/#identity)，[Identity usage and billing | Netlify Docs](https://docs.netlify.com/visitor-access/identity/usage-and-billing/#change-levels)を参照のこと．  


# Preview機能  
editorial workflowを有効にすれば，コンテンツを公開することなく保存したり作成したりすることがきる．  
Deploy Preview Linksはコンテンツが公開される前にコンテンツを見る方法を提供する． 


## Deploy preview linksを利用する条件
- Netlify CMSバージョン2.4.0以上  
- バックエンドにGitHubを使っていること  
- editorial workflowを有効にしていること  
- コミットをビルドしてステータスをリポジトリに通知するCD環境（Netlifyとか）  

詳細は[Deploy Preview Links | Netlify CMS](https://www.netlifycms.org/docs/deploy-preview-links)を参照のこと．  

## 所管  
どういう風にプレビューできます，というサンプルはなかったが，書き方からすると本番と同じビューで見れると思われる．  