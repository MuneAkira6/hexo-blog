---
title: Macでブルーレイをメニューごと再生する無料アプリ「Enban」：Blu-ray Player Proの代わりに作りました
date: 2026-12-28 23:55:00
alternate:
  ja: /enban.html
  en: /enban_en.html
description: "Enbanは、ディスクのメニューがそのまま使えるMac用の無料ブルーレイ再生アプリ。メンテナンスが終わったMacgo Blu-ray Player Proの代わりに作ったオープンソースです。MakeMKVで暗号化ディスクを再生する手順と、VLCとの違いも書きました。"
keywords: Mac, Blu-ray, ブルーレイ, 再生, 無料, BDMV, メニュー, Blu-ray Player Pro, 代替, MakeMKV, 暗号化, Apple Silicon, VLC, オープンソース
tags:
  - Mac
  - Blu-ray
  - Swift
categories:
  - Tech
---

**Enban** は、ディスクのメニューがそのまま使える Mac 用のブルーレイ再生アプリです。無料のオープンソース（GPL）で、Apple シリコンの Mac でネイティブに動きます。名前は「円盤」から。

これまで Macgo の Blu-ray Player Pro を使っていましたが、もうメンテナンスされていません。なので、オープンソースの代替を作りました。

- ダウンロード: https://github.com/MuneAkira6/enban/releases/latest
- ソースコードと説明: https://github.com/MuneAkira6/enban/blob/main/README.ja.md
- English: [Macgo Blu-ray Player Pro Alternative for Apple Silicon Macs](/enban_en.html)

![Mac用ブルーレイ再生アプリEnbanで映像を再生している画面。下に再生バーと操作ボタンが並んでいる](/images/enban/player.webp)

（画面は *Big Buck Bunny* で作ったテスト用ディスク。© 2008 Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)）

## Blu-ray Player Pro はもう使えないのか

今ある Mac でならまだ動きますが、先は長くありません。2026年12月に確認した時点で公式サイトは消えていて、App Store からもなくなっていました。Homebrew でも、入手できなくなったという理由で[2026年11月2日から無効](https://github.com/Homebrew/homebrew-cask/blob/main/Casks/b/blu-ray-player-pro.rb)になっています。アプリは Intel 版だけで、Intel アプリ全般を動かす Rosetta は [macOS 27 まで](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment)と Apple が書いています。

Enban は画面の配置もショートカットも Blu-ray Player Pro に合わせてあります。コードや画像は使っていません。

## できること

- ディスクを入れるか、BDMV フォルダを開くと、家のプレーヤーと同じ順番で始まる。注意書き、オープニング、メニュー、本編。ISO は先に Finder でマウントする。
- メニューはマウスでも矢印キーでも選べる。再生中のポップアップメニューも出る。
- 途中で閉じても、次に開いたときに続きから見られる。
- 色は QuickTime Player とほぼ同じ。テスト用の色で比べて、差は255段階のうち1まで。
- 表示は日本語・英語・簡体字中国語。

洋画に多い BD-J（Java）のメニューには対応していません。その場合はメニューなしで、いちばん長いタイトルが始まります。4K Ultra HD も対象外です。

## インストール

Apple シリコンの Mac と macOS 14 以降が必要です。動作を確認したのは macOS 27 だけです。

macOS にはブルーレイを再生する機能がなく、ブルーレイドライブを内蔵した Mac もないので、ディスクから再生するなら外付けドライブも必要です。BDMV フォルダなら、ドライブなしで再生できます。

1. [Releases](https://github.com/MuneAkira6/enban/releases/latest) から dmg をダウンロードして、「アプリケーション」に入れる。
2. 一度開く。Apple の公証を受けていないので、macOS に止められます。
3. 「システム設定」→「プライバシーとセキュリティ」で「このまま開く」を押す（[Apple の説明](https://support.apple.com/ja-jp/guide/mac-help/mh40616/mac)）。

## 暗号化されたブルーレイを Mac で再生するには

市販の BD はほとんど暗号化されています。Enban には復号の機能も鍵も入っていないので、[MakeMKV](https://www.makemkv.com/) に付属しているライブラリに任せます。

1. MakeMKV を「アプリケーション」フォルダに入れる。ほかの場所だと見つけられません。
2. MakeMKV を一度開いて、30日間の試用を始めるか、登録キーを入力する。
3. Enban を開いて、ディスクを入れる。設定なしで、10秒ほどで始まります。

「保護バックエンドがこのディスクを開けませんでした。」と出たら、たいていは試用期間か登録キーの期限切れです。

この使い方が認められるかどうかは、住んでいる国や地域の法律によります。

## VLC と何が違うのか

再生の中身は VLC のライブラリ（libVLC）です。VLC 本体でも BD のメニューは出せます。違うのは次の3つで、どれも作っていて引っかかったところです。

**色。** VLC でそのまま再生すると、QuickTime より赤や緑がかなり派手になります。映像を描いているレイヤーに BT.709 の原色とガンマ 1.961 を指定して、あとは macOS に変換させたら揃いました。

**シーク直後の乱れ。** 飛んだ先で画面が一瞬グレーになったり、ブロックノイズが出たりする問題です。VLC は飛ぶたびに TS の解析をやり直していて、PAT と PMT（どのパケットが映像かを書いた表）が来るまでのデータを捨てます。捨てた中に最初のキーフレームが入っていました。この2つの表を先頭に回すプラグインを書いて、19枚のディスクで7回ずつ飛ばして壊れたフレームは0。飛んだ後に1秒止まる癖も一緒に直りました。

**インターレース解除。** 手元の BD は50枚中37枚がインターレース（1080i）ですが、調べると本編の映像は実際にはプログレッシブでした。全部にインターレース解除をかけていた最初の版では、再生にかかる電力の86%がそこに消えていました。櫛状の縞が見えたときだけ解除するようにして、6.4W が 0.65W に。VLC 本体は同じ映像で 1.8W でした（M6 の Mac mini、アイドル分を引いた値）。

細かい測定結果は[リポジトリのメモ](https://github.com/MuneAkira6/enban/blob/main/docs/%E4%BA%8B%E5%AE%9E.md)にあります（中国語）。

## 不具合を見つけたら

テストに使ったのは、ほぼ日本のライブと舞台の BD 50枚です。それ以外のディスクは何が起きるかわかりません。うまく動かないものがあれば [GitHub の Issues](https://github.com/MuneAkira6/enban/issues) に書いてください。日本語で大丈夫です。
