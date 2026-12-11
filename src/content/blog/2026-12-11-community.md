---
title: 'Superlinear Academy 社区精選：消防ゲーム、人物発言アーカイブ、AI写真分析サービス'
description: 'Superlinear Academyの最新投稿から3件。AIと作った消防鸚鵡のiOSゲーム、発言の出典を辿れるPeopleAtlas、複数AIエージェントで開発したFilmAnalysisを紹介します。'
pubDate: '2026-12-11'
tags: ['生成AI', 'Superlinear Academy', '個人開発', 'AIエージェント']
sources:
  - title: '陀山鹦鹉：在appstore上架一款救火小游戏（限免两周）'
    author: '王峰'
    url: 'https://www.superlinear.academy/c/share-your-projects/appstore'
  - title: '我用 AI 做了一个人物言论档案：不只看名人说了什么，还能追溯他们在哪里说的'
    author: 'wangxiaolou'
    url: 'https://www.superlinear.academy/c/share-your-projects/ai-b569fd'
  - title: '从个人爱好到全球化产品：我的 AI 摄影网站 FilmAnalysis 正式上线 Product Hunt'
    author: 'Tim（夏洛克克）'
    url: 'https://www.superlinear.academy/c/share-your-projects/ai-filmanalysis-product-hunt'
---

今日のSuperlinear Academyは、個人開発者がAIを使って「作る」だけでなく「どう磨き、どう出すか」まで踏み込んだ3本を取り上げます。

## 陀山鸚鵡：AIと作った消防ゲームをApp Storeへ

王峰さんは、中国の故事「陀山鸚鵡」（燃える山に羽を濡らして水を運ぶ鸚鵡の話）をモチーフにしたiOSゲームを公開しました。最初は縦スクロールのシューティングでしたが「飛行機に鸚鵡の皮を被せただけ」だと感じ、横スクロールの滑空ゲームへ作り直し、さらに縦画面化と画風の変更（青緑山水と敦煌壁画風）まで進めています。BGMはGeminiで生成し、コードもAIに指示して実装。国内版は版号の問題で、海外ストアのみ・2週間の限定無料配信です。

印象的なのは「AI味」を「スタイルのない曖昧さ」と捉え、あえて画風を選べる設計にした点です。

**日本の現場で使うなら：** 社内向けの小さなツールやデモでも、AIの出力をそのまま使わず「どこで人の判断を入れるか」を決めるのが品質の分かれ目になりそうです。

## PeopleAtlas：人物の発言を「出典つき」で辿れるアーカイブ

wangxiaolouさんのPeopleAtlasは、CZ氏やVitalik氏などWeb3界の人物の公開発言を、インタビューや講演の原典とひも付けて整理するサイトです。本人発言として確認済みのものと、未確認の候補を区別する「Verification」の仕組みを置き、AI機能の追加より資料の真正性と人手による検証を優先すると述べています。将来は過去の予測と結果を記録するPrediction Trackerも構想中です。

**日本の現場で使うなら：** 社内ナレッジ検索やRAGでも、「誰が・どこで言ったか」を追えるデータ構造が信頼性の鍵になります。誤った帰属を防ぐ設計の参考になります。

## FilmAnalysis：複数のAIエージェントで回す個人プロダクト

Timさんは、コンピュータビジョンの仕事とフィルム写真の趣味を組み合わせ、写真の色調や階調を分析して89種のフィルム風スタイルを提案するFilmAnalysisをProduct Huntに公開しました。注目は開発体制で、開発担当と独立QA担当のエージェントを分け、自動回帰テスト、定期監視、バージョン凍結とロールバックまで運用しているといいます。分析エンジンは自社ホストのモデルで、商用API依存を抑えてコストを管理しています。

**日本の現場で使うなら：** 「AIにコードを書かせる」から「AIに役割分担させて検証させる」へ。レビューとテストを別エージェントに分ける考え方は、少人数の開発チームでもすぐ試せそうです。
