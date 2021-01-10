# マジョカアイリス - ハードウェア解析まとめ


<br>


# ロット番号によるハードウェアの差

|  ロット番号  | メイン基板  |  LCD  | SDカード | SoC |
| ---- | ---- | ---- | ---- | ---- |
|  J1018B  |  Rev.2 |  緑  | 2GB | SNC73121 |
|  J2018B  |  Rev.2 |  緑、金  | 2GB, 4GB | SNC73121 |
|  J2418B  |  Rev.2 |  金  | 2GB, 4GB | SNC73121 |
|  J3118C  |  REV:01 |  金  | なし | SNC73127 |

参考
 - https://twitter.com/AjiNekomemo/status/1347855655500013570
 - https://twitter.com/zins_work_shop/status/1346990344617922561
 - https://twitter.com/komikoni/status/1346836944173469696
 - https://twitter.com/twi_kingyo/status/1346796038070308864
 - https://twitter.com/degochi/status/1347806633661906944
 - https://twitter.com/itatyoko/status/1347464568549740544
 - https://twitter.com/sgch07/status/1347810917883338752
 - https://twitter.com/Natsu_umidigi/status/1347111999788863488
 - https://twitter.com/Natsu_umidigi/status/1346788792779227139
 - https://twitter.com/keshinomi_88pro/status/1347892414380273664

<br>

## メイン基板

 2種類あり

 - Magic Wand Main Rev.2 ([Cepia LLCの製品](https://ofdragonsfairiesandwizards.com/wizard-wand/)を流用？)
 - Iris Wand Main PCB REV:01

 REV:01の方が後期型だと思われる。<br>
 Rev.2基板に比べてコストダウンが進んでいることや、REV:01のシルク印字に「Iris」と固有名詞が入っていることが理由。

 参考
 - https://twitter.com/keshinomi_88pro/status/1345996472727212032
 - https://twitter.com/takumidevices/status/1345744849052389382
 - https://twitter.com/devemin/status/1346297632176570368

## LCD

 2種類あり

 - 緑色(リジッド)
   - https://twitter.com/devemin/status/1346276698887651329
 - 金色(フレキ)
   - https://twitter.com/Kin_iro_MK/status/1346784098073755648

<br>

# 基板外見


## 基板単体写真

 - https://github.com/kingyoPiyo/TFT_Test_48x640/tree/main/doc/PWB



<br>

# 640x48 LCD パーツ詳細

| | |
----|----
| 型番 |  |
| 解像度 | 640 x 48 （内部では 320 x 96）→ [詳細](https://twitter.com/lovyan03/status/1346736246144393216) |




<br>

## ピン配置

| LCDピン番号 | ピン名 | I/O | 概要 |
|----|----|----|----|
| 1 | GND | - | |
| 2 | RST | I | Low Active |
| 3 | GND | - | |
| 4 | D0 | I | |
| 5 | D1 | I | |
| 6 | D2 | I | |
| 7 | D3 | I | |
| 8 | D4 | I | |
| 9 | D5 | I | |
|10 | D6 | I | |
|11 | D7 | I | |
|12 | GND | - |  |
|13 | RD | I | |
|14 | WR | I | |
|15 | CS | I | |
|16 | DC | I | |
|17 | TE | O | 未接続 |
|18 | VDD | - | +3.3V |
|19 | VDDIO | - | +3.3V |
|20 | LED+ | - | |
|21 | LED- | - | |
|22 | GND | - | |

似たLCDパネルを元にした推測値です。


<br>

## 動作テスト用コード

 - [GitHub - htlabnet/inside_magimajopures](https://github.com/htlabnet/inside_magimajopures)　（[@pcjpnet](https://twitter.com/pcjpnet) による ESP32 のテストスケッチ）
 - [GitHub - kingyoPiyo/TFT_Test_48x640](https://github.com/kingyoPiyo/TFT_Test_48x640) 　（[@twi_kingyo](https://twitter.com/twi_kingyo) による Arduino Nano のテストスケッチ）
 - [GitHub - keshikan/Iris_LCD_sample](https://github.com/keshikan/Iris_LCD_sample) 　（[@keshinomi_88pro](https://twitter.com/keshinomi_88pro) による STM32 のテストスケッチ）


<br>

## SoC(CPU)

マジョカアイリスのメインチップ<br>

SNC73121<br>
http://www.sonix.com.tw/article-en-3758-22804<br>
http://www.crossic.com/documents/SNC73122.pdf

<br>
製品の特徴<br>
• Power supply: 2.7~3.6V<br> 
• 32-bit CortexM0 <br>
• Built-in a 16-bit DSP <br>
• Built-in a PPU unit <br>
• Built-in AES unit for network security<br>
• Built-in ICE for debugging <br>
• 12MHz crystal or IHRC (internal high RC) type for system clock <br>
• 96 MIPS CPU <br>
• Deep power down mode (800nA) <br>
• Timer(32-bit/16-bit) and RTC <br>
• Sampling Rate: 8 / 12 / 16 / 22.05 / 24 / 32 / 44.1 /48 KHz <br>
• Low Voltage Reset <br>
• Low Voltage Detect <br>
• TFT: 8/16-bit RGB, 8/16-bit 8080 <br>
• Multi-peripheral: SPI, I2S, MSP, 8080 LCM,TFT, SDIO,CMOS, SD card, SPI NAND Flash, SPI Flash, USB Device, USB Host<br>
• Built-in OID Decoder unit <br>
• PWMIO*6<br>
• 6-CH SAR ADC<br>
• I/O Ports: 72 I/O pins <br>
<br>
製品の説明<br>
SNC7312チップは、マルチメディア・アプリケーション用の32ビットCortexTM M0プロセッサです。最大96MHzまで動作し、ARM CMSIS標準DSPライブラリを最適化しています。SNC7312は、他のM0プロセッサと比較して、オーディオ処理能力に優れており、ARM社が提供するCMSIS DSPライブラリと同等の性能を持っています。<br>
<br>
SNC7312はステレオMP3/WMA/AACの再生をサポートするだけでなく、いくつかの先進的なオーディオアルゴリズムを提供します：ボイスチャージャー、ビート検出など。ARMはKeilやCoocoxなどの開発環境を統合し、ユーザーは簡単にシステムを起動することができます。<br>
<br>
画像処理では、cmosセンサーインターフェースとPPUにSNC7312を搭載しています。PPUは、2D画像の動きやゲームデザインを支援します。また、SNC7312はSDRAMインターフェースをサポートしており、モーションJPEG記録にも対応しています。<br>
<br>
SNC7312には、TFT LCDインターフェース、SPIマスター/スレーブインターフェース、SD/MMCコントローラ、SDIOホスト、USB2.0高速デバイス/ホスト、オーディオADC、ステレオDAC、内蔵アンプ、6ch SAR ADCなどの周辺機器が内蔵されています。<br>
<br>

ブロック図<br>
http://www.sonix.com.tw/images/22804/3146D7A1853372CCE050007F01000741<br>


<br>

SNC73127<br>
http://www.sonix.com.tw/article-tw-3755-30022<br>

データシートはダウンロードできなくなってしまった？<br>

製品の特徴<br>
• Power supply: 2.7V~3.6V<br>
• 32-bit CortexM0<br>
• Built-in a 16-bit DSP<br>
• Built-in AES unit for network security<br>
• Built-in ICE for debugging<br>
• 12MHz crystal<br>
• 96 MIPS CPU<br>
• Deep power down mode (800nA)<br>
• Timer(32-bit/16-bit) and RTC<br>
• Low Voltage Reset<br>
• Low Voltage Detect<br>
• Multi-peripheral: SPI, MSP, SDIO,CMOS, SD card, SPI NAND Flash, SPI Flash, USB Host<br>
• PWMIO*4<br>
• 2-CH SAR ADC<br>
• 24-bit DAC<br>
• 16-bit ADC<br>
• DSP ICE IF<br>
• I/O Ports: 37 I/O pins<br>
<br>

ブロック図<br>
http://www.sonix.com.tw/images/30022/5361644C8E532B33E050007F01003515










