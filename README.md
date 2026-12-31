# tv-dashboard

Fire TV用の「ニュースと天気」表示アプリです。全画面表示と、スクリーンセーバー（Fire OS 7以前）に対応しています。

## インストール

Fire TVの「Downloader」アプリで、次のURLを開きます。

```
https://github.com/myumik0927/tv-dashboard/raw/main/tv.apk
```

事前に「設定 → My Fire TV → 開発者オプション → 不明なアプリのインストール」でDownloaderを許可し、終わったらオフに戻してください。

## スクリーンセーバー登録（Fire OS 7以前）

1. 「設定 → My Fire TV → 開発者オプション」で「ADBデバッグ」をオンにする
2. 「ニュースと天気」を開き、リモコンのメニューボタン（≡）を押す
3. 「スクリーンセーバーに登録」を選び、許可画面で「OK」を選ぶ
4. 確認できたら「ADBデバッグ」をオフに戻す

アンインストールする前に、同じ画面の「すべて元に戻す」を実行してください（ADBデバッグをオンにしてから）。

## データ提供

天気：[Open-Meteo](https://open-meteo.com/)
