# 魔法×戦士 マジマジョピュアーズ！ おもちゃ解析 まとめ

格安でLCDを備えたおもちゃが出回っているとの情報。

解析結果をまとめておきます。

（GitHubアカウントがあれば誰でも編集できるようにしたはず）

<br>


## 注意事項

現状、安価に放出されたことから技術者のオモチャになっていますが、作品のファンの方々にとってはネガティブな意見が多いようです。

分解するのは購入者の自由だとは思いますが、そのような意見もあるということを念頭に置いておいてください。

<br>



# 現在存在している情報まとめ・リポジトリ

## このWiki

 - [[マジョカアイリス - ハードウェア解析まとめ|MajokaIris-Hardware]]
 - [[マジョカアイリス - ソフトウェア解析まとめ|MajokaIris-Software]]
 - [[マジョカランタン - ハードウェア解析まとめ|MajokaLantern-Hardware]]
 - [[マジョカランタン - ソフトウェア解析まとめ|MajokaLantern-Software]]
 - [[（Lチカならぬ）寿司チカ|sushi_chika]]

<br>

## Twitter

 - [Twitter ハッシュタグ #マジョカアイリスハック](https://twitter.com/search?q=%23%E3%83%9E%E3%82%B8%E3%83%A7%E3%82%AB%E3%82%A2%E3%82%A4%E3%83%AA%E3%82%B9%E3%83%8F%E3%83%83%E3%82%AF)
 - [@bristlecorkscr1 - リスト - マジョカアイリスハック](https://twitter.com/i/lists/1346078602916290561)
 - [@Tokonamesen - モーメント - マジョカアイリス解析まとめ](https://twitter.com/i/events/1345895373022216193)


<br>

## @pcjpnet リポジトリ （今見ているWikiがあるリポジトリ）

 - [GitHub - htlabnet/inside_magimajopures](https://github.com/htlabnet/inside_magimajopures)

[@pcjpnet](https://twitter.com/pcjpnet) による ESP32 のテストスケッチ



<br>

## @twi_kingyo リポジトリ

 - [GitHub - kingyoPiyo/TFT_Test_48x640](https://github.com/kingyoPiyo/TFT_Test_48x640) 

[@twi_kingyo](https://twitter.com/twi_kingyo) による Arduino Nano のテストスケッチ

<br>

## @keshinomi_88pro リポジトリ

 - [GitHub - keshikan/Iris_LCD_sample](https://github.com/keshikan/Iris_LCD_sample)

[@keshinomi_88pro](https://twitter.com/keshinomi_88pro) による STM32 のテストスケッチ

<br>


## @kakocom ブログ記事

 - https://twitter.com/kakocom/status/1344324035295858688
 - http://kako.com/blog/?p=52390

事の発端と思われる。




<br>

# 時系列まとめ

# 2018年4月1日～2019年3月24日

テレビ放送されていた

その後、2020年前半より、1000円前後で投げ売りされていた

 - https://ameblo.jp/tsubasa-aesthetic/entry-12591331510.html


<br>

# 2020/12/31

kakoさんのTweet、ブログにて分解の情報

 - https://twitter.com/kakocom/status/1344324035295858688
 - http://kako.com/blog/?p=52390

事の発端と思われる。


<br>

# 2021/01/01～

入手する人がちらほら出てくる。

 - https://twitter.com/takumidevices/status/1344952308421935105
 - https://twitter.com/kamet93/status/1345289924388372480
 - https://twitter.com/Kin_iro_MK/status/1345630905402966017
 - https://twitter.com/toufist/status/1345720562585280521
 - https://twitter.com/devemin/status/1345717133322326017
 - https://twitter.com/Kin_iro_MK/status/1345630905402966017
 - https://twitter.com/pcjpnet/status/1346340419710246912
 - https://twitter.com/pcjpnet/status/1346327949444694017
 - https://twitter.com/JN1MOI/status/1346470317401624583
 - https://twitter.com/shikarunochi/status/1346449084157108224

<br>

様々な情報が集まってくる

 - https://twitter.com/takumidevices/status/1345359242304266242
 - https://twitter.com/takumidevices/status/1345744849052389382
 - https://twitter.com/takumidevices/status/1345303953253093378
 - https://twitter.com/Kin_iro_MK/status/1345637658958053379
 - https://twitter.com/devemin/status/1345720071193198593
 - https://twitter.com/devemin/status/1345899162999480320
 - https://twitter.com/devemin/status/1346631069957718017
 - https://twitter.com/keshinomi_88pro/status/1345996472727212032
 - https://twitter.com/keshinomi_88pro/status/1346067847005421568
 - https://twitter.com/k33kkkk/status/1346068917261717506
 - https://twitter.com/Natsu_umidigi/status/1346060607829598213
 - https://twitter.com/murayahk/status/1346385837626249216
 - https://twitter.com/oo4444/status/1346467043952922627
 - https://twitter.com/betaEncoder/status/1346846844064727044

<br>

# 2021/01/05

## 0:00

[@pcjpnet](https://twitter.com/pcjpnet) と [@twi_kingyo](https://twitter.com/twi_kingyo) でチャット会議

 - LCD側にドライバが乗ってると予想
 - SoC自体にLCDドライバは乗っているが2枚制御は辛そう？
 - SoCから制御できる解像度は 320x240 まで？
 - 片方のLCDを抜くと起動しないというのを見たので8080I/Fなどでレジスタ読んでいる？
 - ドライバが乗って無くても前に[共同で製作したフレームバッファ](https://htlab.net/products/4-3-inch-tft-display-controller-1/)ですぐに表示できるだろう
 - 正月休日の最終日を丸一日使ってLCD解析タイムにしよう


<br>

## 14:00

[@twi_kingyo](https://twitter.com/twi_kingyo) オシロであたってみた結果、予想通り8bitパラレルで通信している

 - https://twitter.com/twi_kingyo/status/1346321760765968386

[@twi_kingyo](https://twitter.com/twi_kingyo) ロジアナの接続を行う


<br>

## 15:00

[@twi_kingyo](https://twitter.com/twi_kingyo) ロジアナでのダンプ完了、ファイル共有

[@twi_kingyo](https://twitter.com/twi_kingyo) Arduino Nanoでそのまま信号出すテストスケッチ製作開始



<br>

## 15:30

[@pcjpnet](https://twitter.com/pcjpnet) と [@twi_kingyo](https://twitter.com/twi_kingyo) でLCD解析Discord通話開始

[@pokibon](https://twitter.com/pokibon) より似たLCDのピンアサイン情報

 - https://twitter.com/pokibon/status/1346372345942822912
 - https://japanese.alibaba.com/product-detail/1-44-inch-6-o-clock-128-128-resolution-tft-screen-panel-lcd-module-1600117115070.html

<br>

## 16:00

[@twi_kingyo](https://twitter.com/twi_kingyo) テストスケッチ完成

動作せず、デバッグタイム開始



<br>

## 17:30

ロジアナのダンプデータより、LCD側のドライバは ST7735 疑惑

[@twi_kingyo](https://twitter.com/twi_kingyo) うどんの解析中

 - https://twitter.com/pcjpnet/status/1346370416630140928

[@pcjpnet](https://twitter.com/pcjpnet) 変換コネクタを製作、ESP32でのテストスケッチ製作開始

 - https://twitter.com/pcjpnet/status/1346374824541601792



<br>

## 18:30

[@twi_kingyo](https://twitter.com/twi_kingyo) によって細長LCD動作（Arduino Nano使用）

 - https://twitter.com/twi_kingyo/status/1346392022496681984

初動作


<br>

## 19:40

[@twi_kingyo](https://twitter.com/twi_kingyo) によって細長LCD動作（Arduino Nano使用）

 - https://twitter.com/twi_kingyo/status/1346406379129475074

Happy new year表示


<br>

## 21:30

[@pcjpnet](https://twitter.com/pcjpnet) によって細長LCD動作（ESP32使用）

 - https://twitter.com/pcjpnet/status/1346431147312496643

ESP32のエラッタ？に遭遇していたのか、ESP-WROOM-32 では動作せず ESP-WROOM-32D に変更することでようやく動作

TFT_eSPI ライブラリを使用しているが、表示領域がおかしい


<br>

## 22:15

[@lovyan03](https://twitter.com/lovyan03) によってLCDドライバ判明

 - https://twitter.com/lovyan03/status/1346445427294363648

ILI9342シリーズ、M5Stackと同じコントローラー

<br>

## 22:30

[@twi_kingyo](https://twitter.com/twi_kingyo) 蕎麦の解析が始まる

[@twi_kingyo](https://twitter.com/twi_kingyo) ホットエアにて基板のリワーク開始

 - https://twitter.com/pcjpnet/status/1346448649178337282
 - https://twitter.com/pcjpnet/status/1346451567411531777

[@pcjpnet](https://twitter.com/pcjpnet) LovyanGFX ライブラリでのスケッチ実装を開始

不明点を [@lovyan03](https://twitter.com/lovyan03) と相談しつつ進めていく・・・


<br>

# 2021/01/06

## 0:00

[@lovyan03](https://twitter.com/lovyan03) と [@pcjpnet](https://twitter.com/pcjpnet) での話し合い中に、インターレースになっている説浮上

ドライバに流し込むデータは 320x96 で入れないとうまく描画されない？

<br>

## 0:30

[@pcjpnet](https://twitter.com/pcjpnet) ESP32 + LovyanGFX ライブラリでの動作成功

 - https://twitter.com/pcjpnet/status/1346481173392838658

ドライバ内部では 320x96 での扱いで、それが2ピクセル行ずつ、640x48 のパネルに展開することが判明。

 - https://twitter.com/lovyan03/status/1346736246144393216


[@twi_kingyo](https://twitter.com/twi_kingyo) 基板上の部品取り外しが完了、写真撮影

LCD解析Discord通話終了

<br>

## 1:00

[@twi_kingyo](https://twitter.com/twi_kingyo) リポジトリに基板画像追加

 - https://github.com/kingyoPiyo/TFT_Test_48x640/tree/main/doc/PWB



<br>

## 6:30

[@pcjpnet](https://twitter.com/pcjpnet) 一度 640x48 のバッファを内部で持ち、320x96 に展開することで完璧な表示に

 - https://twitter.com/pcjpnet/status/1346570053416677376
 - https://twitter.com/pcjpnet/status/1346580269206179840

動作スケッチ公開

 - https://github.com/htlabnet/inside_magimajopures




