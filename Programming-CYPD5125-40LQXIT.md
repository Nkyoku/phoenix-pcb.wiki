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