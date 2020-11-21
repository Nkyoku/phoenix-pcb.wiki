<img src="https://github.com/Nkyoku/phoenix-pcb/wiki/images/programming_cypd5125.jpg" width="640px"><br>

# CMSIS-DAPを使う方法
__この方法で書き込む前にJ-Linkを使って工場出荷時のファームウェアを消去する必要があることが判明した。__  
  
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

# J-Linkを使う方法
J-Linkを使って書き込むOpenOCDスクリプトも作成した。  
1. 上の写真のようにJ-Linkと基板を接続し、USB Type-C ポート2にUSBケーブルを挿し5Vを供給する。
2. J-Flash Liteを使って工場出荷時のファームウェアを消去する。  
CYPD5125は非サポートなので代わりにCYPD312XXを選択する。  
![J-Flash Lite Dialog1](https://github.com/Nkyoku/phoenix-pcb/wiki/images/jflash_dialog1.png)  
![J-Flash Lite Dialog2](https://github.com/Nkyoku/phoenix-pcb/wiki/images/jflash_dialog2.png)  
なおCYPD312XXはフラッシュのページサイズが違うのでこのソフトで書き込めないのだ。  
3. Zadigを使ってJ-LinkのドライバをWinUSBに置き換える。  
[Zadig](https://zadig.akeo.ie/)はWinUSBのドライバなど簡単に導入することができるソフトウェアである。  
`Options`→`List All Devices`にチェックを入れ、下図のようにJ-LinkのドライバをWinUSBに置き換える。  
![Replace Driver](https://github.com/Nkyoku/phoenix-pcb/wiki/images/replace_jlink_driver.png)
4. OpenOCDを用意する。  
OpenOCDの最新のバイナリは有志により以下の場所で公開されている。  
[ねむいさんのぶろぐ](http://nemuisan.blog.bai.ne.jp/?eid=192848)  
`OpenOCD Binary Download Here`というリンクの先にある。
5. ファームウェアの書き込みスクリプトを用意する。  
[phoenix-firmware](https://github.com/Nkyoku/phoenix-firmware)の`CYPD5125-40LQXI`の下にある`firmware.tcl`と`phoenix-cypd5125.tcl`をopenocd.exeと同じディレクトリにコピーする。
6. スクリプトを実行する。  
openocd.exeのあるディレクトリをコマンドプロンプトやPowerShellで開き以下のコマンドを実行する。  
`.\openocd.exe -f .\phoenix-cypd5125.tcl`  
成功すると最後に`Verifying flash... OK`と出てくる。  
![OpenOCD](https://github.com/Nkyoku/phoenix-pcb/wiki/images/openocd-script.png)
7. J-Linkのドライバを戻す。  
デバイスマネージャを開き`ユニバーサル シリアル デバイス バス`の下にあるJ-Linkを右クリックし`ドライバーの更新`を選択する。  
`コンピュータを参照してドライバー ソフトウェアを検索`を選択する。  
`コンピュータ上の利用可能な利用可能なドライバーの一覧から選択します`を選択する。  
下図のように元のドライバを選択してOKを押す。  
![Restore Driver](https://github.com/Nkyoku/phoenix-pcb/wiki/images/restore_jlink_driver.png)
