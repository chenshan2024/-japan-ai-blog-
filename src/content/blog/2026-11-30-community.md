---
title: 'Superlinear Academy 社区精選：浸水警報アプリ Flooded と iPhone 用 Mac リモコン'
description: '中国語AIコミュニティ Superlinear Academy の個人開発2本を紹介。駐車中の車の浸水を予測する Flooded と、iPhone から Mac を操作する Baguette Remote。'
pubDate: '2026-11-30'
tags: ['個人開発', 'AI', 'iOS']
sources:
  - title: 'Flooded - 停车场淹车预警'
    author: 'Winston'
    url: 'https://www.superlinear.academy/c/share-your-projects/flooded'
  - title: '做了一个适配 iPhone 的 Mac 遥控器（远程桌面），基于苹果自己的屏幕共享协议：一些心得'
    author: 'itshan'
    url: 'https://www.superlinear.academy/c/share-your-projects/iphone-mac'
---

今回は Superlinear Academy の「Share」に投稿された個人開発プロジェクトを2本取り上げます。

## Flooded：駐車中の車の浸水を事前に警告

Winston さんが公開した Flooded は、駐車位置が冠水しそうになると知らせて車の移動を促すアプリです。駐車位置を自動で記録し、高精度の地形データ、地域の降雨予報、一部都市の下水詰まり報告、過去の冠水記録で補正したモデルを組み合わせて、15〜30分先の浸水リスクを予測するとのこと。現在は無料・広告なしで、対応は米国とカナダのみです。

**日本の現場で使うなら：** 日本でもゲリラ豪雨でアンダーパスや地下駐車場が冠水する被害があります。公開データ（雨量・地形）と予測を組み合わせる設計は、保険や社用車管理のサービスにも応用できそうです。

## Baguette Remote：iPhone から Mac を操作

itshan さんは、Apple 標準の画面共有プロトコルを使い、Mac 側にアプリ不要で iPhone / iPad から操作できるアプリを作りました。画質設定を Light / Low にすると 8 / 4 Mbps で安定し、Tailscale 経由でも約60fpsを保てるそうです。オープンソースの baguette を使えば、iOS・Android のシミュレーターや実機の遠隔操作もできます。

**日本の現場で使うなら：** 外出先から自宅や社内の Mac mini で AI コーディングツールを動かしたい開発者に便利です。ただし社内機の遠隔操作は、セキュリティポリシーの確認が必要です。
