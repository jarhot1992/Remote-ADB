# adb toolbox ヘルプ

初めて使う方は、[接続するデバイスに合ったガイド](FAQ.md#faq-connection-methods)から始めてください。ペアリングに失敗したり、接続が切れたり、権限に関するメッセージが出たりした場合は、エラーを検索するか、以下の質問を確認してください。

[README](../../../README.md) · [よくある質問](FAQ.md) · [ガイド](tutorials.md) · [Languages](../README.md)

## よくある質問

- [よくある質問](FAQ.md)
  - [接続とペアリング](FAQ.md#faq-group-connection-and-pairing)
  - [接続の問題](FAQ.md#faq-group-connection-troubleshooting)
  - [アプリとツールの問題](FAQ.md#faq-group-app-and-tool-troubleshooting)
  - [コマンドと権限](FAQ.md#faq-group-commands-and-permissions)
  - [データの復元](FAQ.md#faq-group-data-recovery)
  - [機能の使い方と学習](FAQ.md#faq-group-features-and-learning)
  - [プライバシーとセキュリティ](FAQ.md#faq-group-privacy-and-security)

## 手順付きガイド

- [このスマートフォンに接続する](local-connection.md)

  ワイヤレス デバッグに対応した Android 11 以降なら、このスマートフォンで直接ペアリングできます。通知にペアリングコードを入力し、デバイスに接続して選択する手順と、切断後の再接続方法を説明します。

- [別のスマートフォンやタブレットに接続する](remote-connection.md)

  adb toolbox から別の Android スマートフォンやタブレットに Wi-Fi で接続します。初回は接続先でペアリングコードとポートを確認します。以前のペアリングが有効なら、そのまま再接続できます。

- [Android TV に接続する](android-tv.md)

  ADB のネットワークデバッグに対応した Android TV や TV ボックスでデバッグを有効にし、スマートフォンにテレビのペアリングコード、またはアドレスとポートを入力します。接続後はスマートフォンをリモコンとして使えます。

- [車載 Android デバイスに接続する](automotive.md)

  ネットワーク経由の ADB 接続に対応した車載 Android デバイスをスマートフォンのテザリングに接続します。adb toolbox に IP アドレスとポートを入力し、車載デバイスを選択してからターミナルで接続を確認します。

- [Android で USB デバッグを有効にする](usb-debugging.md)

  Android スマートフォンでビルド番号と開発者向けオプションを探し、USB デバッグを有効にしてパソコンからの接続を許可します。画面全体のスクリーンショットと、未承認・パソコンに認識されない場合の対処手順を掲載しています。

- [パソコンでワイヤレスデバッグを有効にする（Android 5.0 以降）](open-wireless-debugging.md)

  ADB に対応した Android 5.0 以降のスマートフォンを USB データケーブルでパソコンに接続します。Open Wireless Debugging で固定ポート 5555 を開き、adb toolbox から接続する手順です。

- [デバイスごとのデバッグ制限](device-debugging-restrictions.md)

  Android の機種や表示されたメッセージから、デバッグの問題への対処手順を探せます。USB デバッグやワイヤレス デバッグが見つからない、ペアリング後に接続できない、接続が切れる、権限が足りないといった場合を扱います。

## 動画ガイド

[動画ガイド](tutorials.md#tutorial-videos)

[日本語 — nextaix.com](https://nextaix.com/ja/adb-help)
