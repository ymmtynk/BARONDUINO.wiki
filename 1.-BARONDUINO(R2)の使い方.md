# １．デバイスドライバのインストール  
・WCH CH340（USBシリアル変換）用のデバイスドライバをダウンロードしてインストール。  
　Windows10の場合はインストール不要。  
　メーカーホームページの製品ページから使用環境にあったドライバをダウンロードしてインストール。  
　Windows：http://www.wch.cn/download/CH341SER_EXE.html  
　MacOS：http://www.wch.cn/download/CH341SER_MAC_ZIP.html  
  
# ２．BARONDUINOをパソコンとマイクロUSBケーブルで接続し、ArduinoIDEを立ち上げ。  
　ツール＞ボード　：　ArudinoUNO  
　ツール＞シリアルポート　：　COMxx　（xxは１でインストールしたドライバが認識して設定されたCH340のCOMポート番号）  
　に設定。  
  
あとは、通常のArduinoUnoと同じように使用可能。Arduino Uno用に書いたソースコードがそのままで利用可能。　  
  
出荷時は、テストプログラムを兼ねてシリアルターミナルへの表示(115.2kbps/8bit/non parity/stop bit 1bit)、A0～A5及びD2～D10によるLED点滅のデモプログラムが焼かれている状態のため、周辺回路との接続時（出力信号の衝突）に注意。  
　


# 注意  
　初期型BARONDUINOではマイコン本体部分とUSB/UART変換部とのVカットを挟んだ向かい合わせのピン8-27、9-28、10-29、11-30、12-31を電気的に接続する必用があります。 