こちらではJetBotを製作するのに必要なパーツを日本から購入する際に参考にしていただけるBOMリストを掲載しております。

いくつかのパーツは3Dプリンターでの製作が必要なのですがそのためのSTLファイルも提供しております。
3Dプリンターに関する詳細な情報はこちらをご覧ください [3d printing](3d-printing)。

### JetBot部品

JetBot1台につき下記の部品を使用しています。

|  **部品** | **数量** | **価格** | **URL** | **備考** |
| --- | --: | --: | --- | --- |
| Jetson Nano | 1 |　11,400円 | [菱洋エレクトロ](https://ryoyo-gpu.jp/products/jetson/nano-developerkit/),　[マクニカ](https://www.clv.macnica.co.jp/products/nvidia/products/Jetson.html)  |  |
| Micro SDカード | 1 | 1,456円 | [アマゾン](https://www.amazon.co.jp/Samsung-microSD-Class10-%E6%9C%80%E5%A4%A7%E8%BB%A2%E9%80%81%E9%80%9F%E5%BA%A6100MB-MB-MC64GA/dp/B07536W6GR) | 64GB |
| Power supply | 1 | $7.50 | [Adafruit](http://bit.ly/af1995) | Micro USB, 5V, 2.5A |
| Motor | 2 | 493円 | [スイッチサイエンス](https://www.switch-science.com/catalog/2793/)| [ホイールセットはアマゾンで取り扱いあり](https://www.amazon.co.jp/dp/B01HTC5C86/) |
| Motor Driver | 1 | 2,248円 | [RSオンライン](https://jp.rs-online.com/web/p/motor-control-development-kits/1245528/), [マルツ](https://www.marutsu.co.jp/pc/i/10560550/) |  |
| ボールキャスター | 1 | 352円 | [ロボショップ](https://www.robotshop.com/jp/ja/pololu-ball-caster-3-4-in-metal-ball.html) | 3/4”金属ボール入り |
| バッテリー | 1 | 1,799円 | [アマゾン](https://www.amazon.co.jp/dp/B07NY9N2S2/ref=cm_sw_em_r_mt_dp_U_thXMCbE710XHM) | 10000mAh 大容量 3A、USB Type-C 3ポート出力 |
| USB cable pack | 1 | $6.99 | [Amazon](http://amzn.com/B01N337FQF/) | Type A to Micro, right angle |
| *PiOLED*ディスプレイ | 1 | 2,419円 | [スイッチサイエンス](https://www.switch-science.com/catalog/3393/), [アマゾン](https://www.amazon.co.jp/Adafruit-PiOLED-128x32-%E3%83%A2%E3%83%8E%E3%82%AF%E3%83%AD-Raspberry/dp/B071FSZ56K) |  |
| *PiOLED* header | 1 | $5.95 | [Adafruit](http://adafru.it/1541), [Amazon](https://amzn.to/2taLSJf) | 2x(3+) right angle male |
| Chassis | 1 | -- | [STL file](../../jetbot/blob/master/assets/chassis.stl) | see [3D printing](3d-printing) | |
| Camera Mount | 1 | -- | [STL file](../../jetbot/blob/master/assets/camera_mount.stl) | see [3D printing](3d-printing) |

### カメラ

JetBot用には適切なセンサーで適切なイメージ入力データを得るために以下のカメラを使用しています。


#### RPi カメラ V2 + Lens Attachment

|  **部品** | **数量** | **価格** | **URL** | **備考** |
| --- | --: | --: | --- | --- |
| カメラ | 1 | 3,800円 | [アマゾン](https://www.amazon.co.jp/Raspberry-V2%E3%82%AB%E3%83%A1%E3%83%A9%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB-Pi%E3%82%AB%E3%83%A1%E3%83%A9V2%E5%AF%BE%E5%BF%9C-%E9%9D%99%E6%AD%A2%E7%94%BB%E3%81%A8%E9%8C%B2%E7%94%BB%E3%83%93%E3%83%87%E3%82%AA%E3%81%AE%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88-219%E7%94%A8%E3%82%BB%E3%83%B3%E3%82%B5%E3%83%BC%E3%83%81%E3%83%83%E3%83%97/dp/B07JKXSBL7), [Adafruit](http://adafru.it/3099) | Raspberry Pi Camera V2 |
| カメラモジュール | 1 | 2,198円 | [アマゾン](https://www.amazon.co.jp/Raspberry-V2%E3%82%AB%E3%83%A1%E3%83%A9%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB-Pi%E3%82%AB%E3%83%A1%E3%83%A9V2%E5%AF%BE%E5%BF%9C-%E9%9D%99%E6%AD%A2%E7%94%BB%E3%81%A8%E9%8C%B2%E7%94%BB%E3%83%93%E3%83%87%E3%82%AA%E3%81%AE%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88-219%E7%94%A8%E3%82%BB%E3%83%B3%E3%82%B5%E3%83%BC%E3%83%81%E3%83%83%E3%83%97/dp/B07JKXSBL7/ref=sr_1_4?hvadid=335357773345&hvdev=c&jp-ad-ap=0&keywords=raspberry+pi+camera+v2&qid=1554710935&s=gateway&sr=8-4) | 160-degree FoV |

### WiFi

You need a WiFi solution for each JetBot.  Select an option and get the parts specified.

#### Option 1 (default) - M2 Card + Antennas

|  **Part** | **Quantity** | **Cost** | **URL** | **Notes** |
| --- | --: | --: | --- | --- |
| WiFi card | 1 | $18.95 | [Amazon](https://amzn.to/2WKEkum), [NewEgg](https://www.neweggbusiness.com/Product/Product.aspx?Item=9SIV21M85N2699) | M2, Intel Wireless-AC 8265 |
| WiFi antenna | 2 | $5.06 | [Arrow](https://www.arrow.com/en/products/2042811100/molex) | U.FL connectors |

#### Option 2 - USB Dongle

|  **Part** | **Quantity** | **Cost** | **URL** | **Notes** |
| --- | --: | --: | --- | --- |
| WiFi Dongle | 1 | $9.99 | [Amazon](https://amzn.com/B003MTTJOY/) | RTL8192U chipset |

### Wheels

You need wheels with a "TT" motor shaft connector for each JetBot.  Select an option and get the parts specified.

#### Option 1 (default) - 65mm

|  **Part** | **Quantity** | **Cost** | **URL** | **Notes** |
| --- | --: | --: | --- | --- |
| Wheel | 2 | $3.00 | [Adafruit](https://www.adafruit.com/product/3763) | 65mm diameter |
| Caster base | 1 | -- | [STL file](../../jetbot/blob/master/assets/caster_base_65mm.stl) | for 65mm wheel|
| Caster shroud | 1 | -- | [STL file](../../jetbot/blob/master/assets/caster_shroud_65mm.stl) | for 65mm wheel |

#### Option 2 - 60mm

|  **Part** | **Quantity** | **Cost** | **URL** | **Notes** |
| --- | --: | --: | --- | --- |
| Wheel | 2 | $5.00 | [Adafruit](http://adafru.it/3757) | 60mm diameter |
| Caster base | 1 | -- | [STL file](../../jetbot/blob/master/assets/caster_base_60mm.stl) | for 60mm wheel |
| Caster shroud | 1 | -- | [STL file](../../jetbot/blob/master/assets/caster_shroud_60mm.stl) | for 60mm wheel |

### Assembly Hardware

You need the following parts to build JetBot.  They come in packs, so order the quantity you need for the number of JetBots you are going to build.

|  **Part** | **Qty per JetBot** | **Qty per pack** | **Cost per JetBot** | **URL** | **Notes** |
| --- | --- | --: | --: | --: | --- |
|  Adhesive pads | 2 | 48 | $0.14 | [Amazon](http://amzn.com/B01FIK56Q4) | |
|  M2 screw | 20 | 100 | $1.29 | [Amazon](http://amzn.com/B00YBMRAH4) | 8mm long, self tapping |
|  M3 screw | 4 | 60 | $0.47 | [Amazon](https://amzn.to/2tcdluk) | 25mm long|
|  M3 nut | 4 | 100 | $0.24 | [Amazon](https://amzn.to/2tb8PMo) |  |
|  Jumper wires | 4 | 40 | $0.13 | [Amazon](https://amzn.to/2tacYQD) | Female-female, ~20cm |

## Next

Follow the [hardware setup](hardware-setup).