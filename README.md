# ニュースと天気（Fire TV用）

時計・天気・ニュースをテレビに大きく表示するアプリです。開きっぱなしの全画面表示と、スクリーンセーバー（Fire OS 5〜7）に対応しています。

**目次**：[1. 準備](#1-準備)｜[2. アプリを入れる](#2-アプリを入れる)｜[3. 天気の場所を決める](#3-天気の場所を決める)｜[4. スクリーンセーバーにする](#4-スクリーンセーバーにする)｜[困ったとき](#困ったとき)｜[更新・削除](#更新削除)

> このページをスマホで開き、見ながらFire TVを操作するのがおすすめです。
> メニューの名前は、機種やバージョンで少し違うことがあります。

## 1. 準備

**Downloaderを入れる**

1. Fire TVのホーム画面の検索で「Downloader」を探す
2. AFTVnewsの、オレンジ色のアイコンのものを入れる

**「開発者オプション」を出す**

1. 「設定 → My Fire TV」を開く
2. 「開発者オプション」があれば、次へ進む
3. なければ「バージョン情報」を開き、いちばん上の機種名を決定ボタンで7回押してから戻る

**Downloaderにインストールを許可する**

1. 「開発者オプション → 不明なアプリのインストール」を開く
2. 「Downloader」をオンにする

## 2. アプリを入れる

1. Downloaderを開く（ファイルへのアクセスを聞かれたら許可する）
2. URL欄に次を入力して「Go」を選ぶ

   ```
   github.com/myumik0927/tv-dashboard/raw/main/tv.apk
   ```

3. ダウンロードが終わったら「インストール」を選ぶ
4. 終わったら、Downloader側に残ったファイルは「Delete」で消してよい
5. 「不明なアプリのインストール」のDownloaderをオフに戻す

## 3. 天気の場所を決める

1. アプリ一覧から「ニュースと天気」を開く
2. 郵便番号7桁を入力する
3. 地名を確認して「この場所にする」を選ぶ

これで表示が始まります。**開いている間は画面が消えないので、このまま常時表示として使えます。**

郵便番号は外部に送信しません（天気の取得には、おおよその緯度・経度を使います）。

## 4. スクリーンセーバーにする

放置したときに自動で表示したい場合だけ行います。バージョンは「設定 → My Fire TV → バージョン情報」で確認できます。

| Fire OSのバージョン | スクリーンセーバー | 開きっぱなしの全画面表示 |
|---|---|---|
| 5・6・7で始まる（例：6.7.1.1、7.7.1.8） | ○ | ○ |
| 8以上で始まる | ×（システムの制限） | ○ |


登録は**同じWi-FiにつないだPC**から1回だけ行います。Fire TVの更新で、アプリの中の「スクリーンセーバーに登録」ボタンは使えないことが多くなりました（「ADB接続が切断されました」と出ます）。

**準備**

1. Fire TVの「設定 → My Fire TV → 開発者オプション」で「ADBデバッグ」をオンにする
2. 「設定 → My Fire TV → バージョン情報 → ネットワーク」でIPアドレスを確認する（例：192.168.1.23）
3. PCにadbを入れる。Windowsは次を実行し、終わったら画面を開き直す

   ```
   winget install Google.PlatformTools
   ```

   Macは `brew install --cask android-platform-tools`、またはどちらも[公式サイト](https://developer.android.com/tools/releases/platform-tools)から入手できます。

**登録**（PCで1つずつ実行。IPアドレスは自分のものに変える）

1. つなぐ。テレビに許可画面が出たら「OK」を選ぶ

   ```
   adb connect 192.168.1.23:5555
   ```

2. 今の設定を表示し、**出た文字をメモする**（元に戻すときに使う）

   ```
   adb shell settings get secure screensaver_components
   ```

3. 登録する

   ```
   adb shell settings put secure screensaver_components local.tvdashboard/local.tvdashboard.DashboardDream
   ```

4. 有効にする

   ```
   adb shell settings put secure screensaver_enabled 1
   ```

5. アプリのメニューボタン（≡）→「今すぐ試す」で確認し、「ADBデバッグ」をオフに戻す（登録は残ります）

始まるまでの時間は、Fire TVの設定にあるスクリーンセーバーの開始時間で変えます。「なし」だと始まりません。
設定画面にはAmazonのスクリーンセーバーが表示されたままですが、正常です。

## 困ったとき

| 症状 | 対処 |
|---|---|
| ダウンロードできない | URLの打ち間違いを確認する。`myumik0927` の `0` は数字のゼロ |
| インストールできない | 「不明なアプリのインストール」でDownloaderがオンか確認する |
| 郵便番号が見つからない | 近くの郵便番号を入れる |
| 天気の場所を変えたい | メニューボタン（≡）→「天気の場所を変える」 |
| 「ADB接続が切断されました」「ADBに接続できません」と出る | Fire TV側の制限です。「4. スクリーンセーバーにする」のPCでの手順を使う |
| 「今すぐ試す」で始まらない | リモコンに触らず、設定した開始時間まで待つ |
| しばらくすると本体がスリープして画面が消える | PCから `adb shell settings get secure sleep_timeout` の結果をメモし、`adb shell settings put secure sleep_timeout -1` を実行する。テレビ側の無操作オフ機能も確認する |
| Amazonのスクリーンセーバーに戻った | 「4. スクリーンセーバーにする」をもう一度行う |

## 更新・削除

**更新**：「2. アプリを入れる」をもう一度行うと上書きされます。設定は残ります。

**削除**：スクリーンセーバー登録やスリープの設定をした場合は、**先に元へ戻してください**。

1. 「ADBデバッグ」をオンにし、PCから `adb connect` でつなぐ
2. メモした文字を入れて戻す（メモが `null` なら `adb shell settings delete secure screensaver_components`）

   ```
   adb shell settings put secure screensaver_components メモした文字
   ```

3. `sleep_timeout` を変えた場合は、同じようにメモした値へ戻す
4. 「ADBデバッグ」をオフにし、Fire TVの設定のアプリ一覧からアンインストールする

## データ

- 天気：[Open-Meteo](https://open-meteo.com/)
- 場所：日本郵便 郵便番号データ、[Geolonia 住所データ](https://github.com/geolonia/japanese-addresses)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)）を加工して使用
