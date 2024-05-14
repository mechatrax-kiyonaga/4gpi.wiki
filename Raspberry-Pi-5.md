このページでは、Raspberry Pi 5 上での 4GPi の動作状況や確認済みの内容についてまとめています。  

## 概要
本製品については、社内で継続的に動作検証を行っており、これまでの状況から長期稼働においても大きな問題が発生する可能性は低いと考えています。  
なお、Raspberry Pi 5 と組み合わせてご利用いただけますが、一部ご使用にあたっての注意点があります。詳細は以下をご覧ください。  

## ハードウェア

### 電源投入時の挙動
4GPi に同梱されている [DC ジャック変換ハーネス](https://store.mechatrax.com/product.php?id=40&_gl=1*c6kliv*_gcl_au*NjI5NTY1MTQuMTc0MTkwNTQ1MA..)と AC アダプタの DC プラグを挿抜して電源投入した際、Raspberry Pi 5 が自動的に起動しない場合があります。  
これは、DC ジャックとプラグの接触時に、Raspberry Pi 5 に搭載された PMIC の保護機能が作動することがあるためと考えられます。  

このような場合は、Raspberry Pi 5 の電源ボタン（PSW）を押して起動してください。  
![Raspberry Pi 5 の電源ボタン](https://mechatrax.com/uploads/IMG_6624-1.jpg)

また、起動時に電源ボタンの押下を待つ設定に変更することも可能です。設定方法については、[Raspberry Pi 公式ドキュメント](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#WAIT_FOR_POWER_BUTTON)をご覧ください。　　
### 使用時の注意点
定格出力は 5V / 3A となります。  

## ソフトウェア

### 動作確認済み環境

**Raspberry Pi OS Lite**  

```
Release date: May 13th 2025  
System: 32-bit / 64-bit  
Kernel version: 6.12  
Debian version: 12 (bookworm)  
```

ソフトウェアに起因する問題は確認されていません。  

## 他製品の動作確認状況

slee-Pi 3 は[こちら](https://github.com/mechatrax/slee-pi3/wiki/Raspberry-Pi-5)  

ADPi Pro は[こちら](https://github.com/mechatrax/adpipro/wiki/Raspberry-Pi-5)  
