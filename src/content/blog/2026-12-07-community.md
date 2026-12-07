---
title: 'Superlinear Academy 精選：Claudeと作った星空サイトと、Windowsから Mac を快適に操作する自作クライアント'
description: '中国語圏のAI学習コミュニティ Superlinear Academy から、Claude Codeで作った星空サイトの復旧談と、macOS画面共有を再現するWindowsクライアントの自作記を紹介します。'
pubDate: '2026-12-07'
tags: ['生成AI', 'Claude', '個人開発']
sources:
  - title: '受鸭哥银河帖启发，我和 Claude 做了一个真实星空网页'
    author: 'Ambrosia Zheng'
    url: 'https://www.superlinear.academy/c/share-your-projects/claude-d44607'
  - title: 'UU 远程收费了，于是我自己搓了个...'
    author: 'shenxianovo'
    url: 'https://www.superlinear.academy/c/share-your-projects/uu-9b3827'
---

中国語圏のAI学習コミュニティ「Superlinear Academy」の Share 欄から、今日は個人プロジェクトの共有を2件取り上げます。

## Claudeと作った「星空写真エクスプローラー」が5か月後に壊れていた話

Ambrosia Zheng さんは、コードを書かないまま Claude と共に、ドラッグとズームができる実在の星図サイトを7月に公開しました。欧州宇宙機関 Gaia の18億個の星を描いた別メンバーの投稿に触発され、最初は自力描画を目指したものの、必要なメモリが大きすぎて断念。そこで既存の全天星図ビューア Aladin Lite を埋め込み、解説や3D星座などを重ねる方式に切り替えたそうです。

印象的なのは後日談です。投稿用のスクリーンショットを撮ろうとした Claude が、星図が「読み込み中」のまま止まっていることを自分で発見。バージョン固定していた配布元のURLが廃止されていたことを突き止め、別のパッケージ配布先へ切り替え、ローカルで検証してから公開まで行ったといいます。回転速度を視野の大きさに比例させる調整も、「代数の問題」という一言で依頼しています。

**日本の現場で使うなら：** 外部CDNに固定バージョンで依存すると、数か月後に突然壊れるという教訓は社内ツールにも当てはまります。AIに「定期的に自分で動作確認させる」運用は、小さな業務サイトの保守に応用できそうです。

## UU リモートの有料化をきっかけに、Windows 用の Mac 画面共有クライアントを自作

shenxianovo さんは、NetEase の UU リモートが LAN 接続まで有料会員制にしたことを受け、Windows から Mac mini へ接続する WinUI 3 製クライアント「OrchardScreen」を自作しました。macOS 標準の高性能画面共有（独自認証、4:4:4 の HEVC 映像、AAC-ELD 音声）を再現し、Mac 側には何もインストールしなくてよい点が特徴です。

技術的な苦労も具体的です。Retina 相当の仮想ディスプレイ指定、音声のサンプリングレート不一致によるクラッシュ回避、パケットロス時に接続を切らず通常表示へ戻して再交渉する仕組みなどが紹介されています。FFmpeg を HEVC と AAC だけに絞り、配布物は27.6MBに収めたそうです。ソースは MIT ライセンスで公開されています。

**日本の現場で使うなら：** リモート開発用の Mac を Windows から使う現場では選択肢になり得ます。ただし Apple 非公開仕様の再現なので、業務利用はバージョン変更のリスクを踏まえて検証してからが安心です。
