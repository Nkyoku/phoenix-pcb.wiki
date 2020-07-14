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