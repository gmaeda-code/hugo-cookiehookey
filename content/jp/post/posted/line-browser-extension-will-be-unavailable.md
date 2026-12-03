---
title: "LINEがブラウザで使えなくなる"
date: 2026-11-25
categories: [Tech]
tags: [Error]
description: ""
draft: false
---

# 導入
ブラウザの拡張機能でメッセージアプリのLINEを使っていたが､最近ログインしたら､ブラウザで使えなくなる旨が表示された｡

以下､対応方法についてのメモである｡


# Linux環境での移行先
公式のヘルプセンターでは､スマホ､デスクトップ､タブレットのアプリが選択肢として挙げられている([【終了】Chrome版およびWhale版LINE](https://help.line.me/line/smartphone?contentId=200001456))｡
つまり､今後はブラウザではなく､ネイティブアプリを使ってねということになる｡

私の場合､LinuxのPCで引き続き利用したいので､Windowsのデスクトップ用アプリをインストールして利用する｡


# Linux環境でWindowsソフトを使う
一般に､WindowsのソフトをLinux環境で使う場合､VMwareなどのVMやWineが有名である｡

私は､Wineの別フロントエンドのbottlesを使っている[(bottlesの使い方を説明したサイト)](https://tanoike.com/how-to-install-windows-soft-on-linux-using-bottles)｡


# 署名関連のエラーで起動できない
デスクトップアプリを使うために､LINE公式サイトからexeファイルをダウンロードして､bottlesからインストールした｡
しかし､起動段階になると､下図のような署名関連のエラーが出た｡
![line-signature-error](/img/line-signature-error.webp)

このエラー自体は､LINEのヴァージョンが26.xになってから発生したらしく､私がLINEのデスクトップ版を利用しようとした11月よりも前､2026年4月ごろにはWineHQのbugzillaには報告されていた([LINE v26.x](https://appdb.winehq.org/objectManager.php?sClass=version&iId=43225&iTestingId=117250))([Recent LINE messenger don't start with "NO SIGNATURE".](https://bugs.winehq.org/show_bug.cgi?id=59813))｡


# エラーの原因
ヴァージョンが26.xになってからLINEは､システムファイルの署名､上記の画像ではCRYPT32.dllの署名を確認するようになった｡
一方で､WineのDLLは､Microsoftの署名がされているわけではないので､このようなエラーが出たというわけだ｡

このエラーは､LINEに限定されるわけではなく､同じように署名を確認するソフトであれば､発生する([GrandMA3というソフトでも](https://bugs.winehq.org/show_bug.cgi?id=54836))｡


# エラーの対応
発生から半年しても､エラーは起きているので､LINE側で｢署名の確認をしない｣､という仕様変更は行わないだろう｡
かといって､Wine側で署名を用意できるわけでもないようなので､`osslsigncode`を使って自分で署名するしかなさそうだ｡

手順は下記サイトを参照｡
- [RE: 【Inclusion】Linux is out of the column!! 23: Own notes, new version of LINE lazy installation Dafa](https://forum.gamer.com.tw/Co.php?bsn=60030&sn=2550747)

見つけたスクリプトは以下
- [Install_LINE_on_WINE](https://github.com/joei007/Install_LINE_on_WINE)
- [fix_line_wine-JP.sh](https://github.com/maker181/LineMessenger_Wine/blob/main/日本語/fix_line_wine-JP.sh)


---
【追記】
- 2026-12-03: エラーの内容･原因に関する詳細､対応方法の手順･スクリプトを加えた｡
