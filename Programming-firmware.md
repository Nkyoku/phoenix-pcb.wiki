# Programming SLG46826G
<img src="https://github.com/Nkyoku/phoenix-pcb/wiki/images/programming_slg46826g.jpg" width="640px"><br>

1. [GreenPAK Designer](https://www.dialog-semiconductor.com/greenpak-designer-software)をインストールする。
2. 写真のようにGreenPAK Universal Development Boardと基板を接続する。  
電源等は何も接続してはいけない。
3. GreenPAK Designerを起動し「PhoenixGP.gp6」を開く。
4. ツールバーの「Debug」ボタンを押すと画面右に「Debugging Controls」ペインが開く。  
ツールの選択画面が出たら「GreenPAK Advanced Development Platform」を選択する。
5. デバイスには「External: 0001」を選択する。  
これは基板上のSLG46826GのI2Cアドレスの一部である。
6. 「Program」ボタンを押しNVMをプログラムする。

<img src="https://github.com/Nkyoku/phoenix-pcb/wiki/images/usage_of_greenpak_designer.png" width="640px"><br>

本来のプログラムとは別にテスト用のプログラムが用意されている。  
* PhoenixGP_Test.gp6  
電源用のテストプログラムである。  
このプログラムは電源供給されたら無条件で各種DC/DCコンバータをオンする。  
なお、48V昇圧コンバータは電源スイッチがオンになっているときだけオンする。
* PhoenixGP_without_Jetson.gp6  
Jetson無しで電源を入れるためのプログラムである。  
FPGAのテストに便利かもしれない。

# Programming CYPD5125-40LQXIT
<img src="https://github.com/Nkyoku/phoenix-pcb/wiki/images/programming_cypd5125.jpg" width="640px"><br>
もしMiniProg3を所持しているならPSoC Programmerから「noboot.hex」を書き込めばよい。  
しかし比較的高価なMiniProg3をこのためだけに用意したくないためCMSIS-DAP互換デバッガーから書き込む手段を用意した。  
Atmel-ICEおよびLPC Link2で動作確認済みである。
1. Python2.7をインストールする。
2. [pyDAPLink](https://github.com/geky/pyDAPLink)をインストールする。  
  pipでインストールできなかった場合、リポジトリをクローンしてsetup.pyを使ってインストールする。
3. [VCForPython27](https://www.microsoft.com/en-us/download/details.aspx?id=44266)をダウンロードしてインストールする。
4. [cython-hidapi](https://github.com/trezor/cython-hidapi)をインストールする。  
  pipではインストールできないのでリンク先を参考にソースからビルドする。
5. `pip2 install intelhex`で[IntelHex](https://pypi.org/project/IntelHex/)をインストールする。
6. 「flash.py」中の以下の行のVID(`0x03EB`の箇所)とPID(`0x2141`の箇所)を手持ちのCMSIS-DAPに合わせて変更する。  
`interfaces = HidApiUSB.getConnectedInterfaces(0x03EB, 0x2141)`
7. 上の写真のようにCMSIS-DAPと基板を接続し、USB Type-C ポート2にUSBケーブルを挿し5Vを供給する。 (20VでもOKだが)  
8. 「flash.py」を実行する。  
フラッシュの消去、書き込みの後、長い時間を掛けてベリファイが行われ  
「Programming complete」と表示されたら成功である。
9. USB Type-C ポート2に挿されたUSBケーブルを抜いて一旦電源を落とす。  
USB-PD対応ACアダプタに接続し、基板裏面のテストパッドでVBUSに電源が供給されていることを確認する。

# Programming FPGA (10CL025YU256C8G)
<img src="https://github.com/Nkyoku/phoenix-pcb/wiki/images/programming_fpga.jpg" width="640px"><br>
1. 上の写真のようにUSB BlasterとJTAG端子を接続する。  
なお写真中では正規品ではなく自作した[USB Blasterもどき](http://sa89a.net/mp.cgi/ele/ub.htm)を使用している。
2. バッテリー端子あるいはUSB Type-C ポート2から給電し、電源スイッチをオンする。
3. [Quartus® はじめてガイド - デバイス・プログラミングの方法](https://www.macnica.co.jp/business/semiconductor/articles/intel/95605/)を参考に  
FPGAのコンフィギュレーションやフラッシュメモリの書き換えを行う。  
なお基板上に搭載されているフラッシュメモリはEPCQ16互換である。

コンフィギュレーションをする際に特にモーターやJetsonが止まっている必要は無い。