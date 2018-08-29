# はじめに

貸与しているRaspberryPiはsshで接続できるようセットアップ済みなので  
電源をつないだのち付箋に記載してあるIPアドレスに対してssh接続して利用してください。  
ユーザー名/パスワードは別途お伝えします

# 電源を切りたい時は

```
sudo shutdown -h now
```
を打って緑のランプが消えるのを待ってから電源を抜きましょう  
(ハングしたときは仕方がないですが、何もせずに抜くとファイルシステムが破損する可能性があります)

# リンク&TIPS

* [電子工作キットの公式サイト　](https://physical-computing-lab.net/electronictools_entry)
* [RaspberryPIのGPIOピンの番号がわかりやすい画像が載っているページ](https://www.denshi.club/pc/raspi/raspberry-pi7led1led.html)
* [4桁7セグメント12ピンLEDのピンとセグメントの対応に関して詳しく載っているページ](https://raspberrylife.wordpress.com/2013/11/28/dynamic-led/)