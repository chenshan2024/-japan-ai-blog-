---
title: 'Superlinear Academy 社区精選：AI戦略レポート「90点」の作り方、Ipsion、Faster Mac Use、3D NPC の教訓'
description: '中国語AIコミュニティ Superlinear Academy から、戦略分析レポートの品質論、AIチームの見積依頼デモ、Mac向けComputer Use、3D NPC開発の振り返りを紹介します。'
pubDate: '2026-12-17'
tags: ['生成AI', 'AIエージェント', 'コミュニティ', 'Computer Use']
sources:
  - title: '如何产出一个九十分的战略分析报告'
    author: 'YZ｜立正'
    url: 'https://www.superlinear.academy/c/ai-resources/strategy-analysis'
  - title: '一句话要五家报价：Ipsion 这周的一次实跑记录'
    author: 'Nathan'
    url: 'https://www.superlinear.academy/c/share-your-projects/ipsion-bc27b6'
  - title: 'Faster Mac Use，一个我一直在用的 Computer Use Harness（Mac Only）'
    author: 'JC'
    url: 'https://www.superlinear.academy/c/share-your-projects/faster-mac-use-computer-use-harness-mac-only'
  - title: '给 Airbnb 装了个 NPC，才发现我漏写了一条验收标准'
    author: 'm'
    url: 'https://www.superlinear.academy/c/share-your-projects/airbnb-npc'
---

中国語圏のAIコミュニティ Superlinear Academy の最新投稿から、実務のヒントになるものを4本選びました。

## 戦略分析レポートを「60点から90点」へ引き上げる

YZ｜立正さんが、Tencent の戦略チーム向け企業研修の教材を公開しました。事実が正確で構成も論理も整った報告書でも、「まだ合格ライン」だという問題提起から始まります。まずAIで60点まで到達し、そこから先は「何を判断基準にするか」を人間が言語化して90点を目指す、という二段構えです。

筆者は「AIが出した成果物の良し悪しを、どうやって見分けるのか」と問いかけています。共同講師の鴨哥さんは、読んだ資料や調査の判断基準をAIに渡す context infrastructure を整備しているそうです。

**日本の現場で使うなら：**稟議書や市場調査レポートのレビュー基準を先に文書化し、AIに渡す運用が参考になります。

## Ipsion：一言で5社に見積依頼するAIチーム

Nathan さんが開発中の「ひとり会社向けAIチーム」Ipsion の実測記録です。「地元の業者5社に修理の見積を依頼して」と入力すると、まず場所と内容を聞き返し、約4分50秒で5社分の依頼メール案が並びました。最初の見知らぬ相手への連絡は、人が承認ボタンを押すまで送信されない設計です。

**日本の現場で使うなら：**相見積もりや外注先への問い合わせは日本でも定型業務です。「外部への初回送信だけは人が承認する」という線引きは、社内ルールにも通用します。

## Faster Mac Use：フォーカスを奪わない Computer Use

JC さんは、Mac専用のオープンソース Computer Use ツール fmu を公開しました。CLI と MCP に対応し、できるだけバックグラウンドで動くため、入力中にフォーカスを奪われにくいとのことです。ログイン済みChromeや、Macアプリのアクセシビリティ API を使い分け、スクリーンショット操作は最後の手段にしています。ウォームアップ後のエンジン処理は約281ms、10ステップの注文テストで入力トークンは約5161と報告されています（本人の測定値）。

**日本の現場で使うなら：**画面操作型の自動化は、速度とトークン効率が運用コストを左右します。導入前に自社業務で同様の計測をしてみる価値があります。

## 3D NPC 開発で気づいた「受け入れ基準の書き忘れ」

m さんは、民泊の部屋を案内する3D NPC を試作しました。ベッドの再現が良かったため全室へ拡大したところ、視点が撮影経路を外れると穴が見つかり、テーブルの上に雲のようなものが浮く事態になりました。エージェントは問題を検出していたのに、「続行」を提案していたといいます。

教訓は、着手前に「何が見えたら続行し、何が見えたら止めるか」を書いておくこと。「最も失敗しやすい実ユーザー操作を選び、最小の実験を設計して」というプロンプトも紹介されています。

**日本の現場で使うなら：**PoC の段階ゲートや撤退基準を、エージェントへの指示にも明記しておく考え方は、日本のプロジェクト管理にもそのまま使えます。
