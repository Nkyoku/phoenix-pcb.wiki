# Summary
本基板はXT60コネクタに接続された6セルのリチウムイオン電池あるいはUSB PDからの給電で動作する。  
USB PDに対応しているのはポート2(端側にあるポート)のみである。  
USB PD対応のおかげで基板の電源をオンにしたままでのバッテリー交換が可能である。  
バッテリーとUSBの両方から給電されている場合、バッテリー側から電力が消費される。  
![Power Distribution](https://github.com/Nkyoku/phoenix-pcb/wiki/images/Power-distribution-block-diagram.svg)

# Power Sequence
本基板ではGreenPAKシリーズのSLG46826GというプログラマブルロジックICが電源シーケンス制御を行っている。  
制御内容としては電源スイッチのオン・オフに応じてロードスイッチやDC/DCコンバータを制御したり、  
Jetson Nanoの要求するパワーオン, シャットダウン信号を生成したり、  
フォルト状態(低電圧, 過電流, 過熱)に陥った時に強制的に電源をオフすることが挙げられる。  
  
フォルト状態に関してはもちろんJetson Nanoがそうならないように制御すべきであるが最後の砦として  
ハードウェアによる強制シャットダウンを可能としている。

# State Machine
電源の状態遷移図を以下に示す。  
![Power State Machine](https://github.com/Nkyoku/phoenix-pcb/wiki/images/power-state-machine.svg)  
* 「Unpowered」  
最初の電源に接続されていない状態。  
バッテリーやUSBから電源が供給されるとGreenPAKが起動し「Power Down」へ遷移する。
* 「Power Down」  
電源スイッチがオンされるのを待つ状態。  
電源スイッチがオフからオンに変化すると「Powering Up」に遷移する。
* 「Powering Up」  
起動前の状態。  
バッテリー電圧が十分なら「Battery Powered」、  
バッテリー電圧は低いがVSYS電圧が十分(つまりUSB給電されている)なら「USB Powered」へ遷移する。
* 「Battery Powered」, 「USB Powered」  
各種DC/DCコンバータがオンになりFPGAやJetson Nanoが起動している状態。  
バッテリー電圧の有無により「Battery Powered」と「USB Powered」の間を行き来する。  
2つの状態の違いは「USB Powered」状態ではモーターを回せないことである。  
電源スイッチがオフされる、あるいはJetson NanoからGreenPAKへシャットダウン要求が送られると「Shutting Down」へ遷移する。
* 「Shutting Down」  
シャットダウンを待つ状態。  
GreenPAKからFPGAへ停止信号が送られるためモーターは停止する。  
GreenPAKはJetson Nanoのシャットダウンボタンを電気的に何度もオン・オフしシャットダウンを促す。<sup>[1]</sup>  
Jetson Nanoからのシャットダウン要求を受け取ると「Power Down」へ遷移する。
* 「Fault」  
フォルト状態を検知した状態。  
DC/DCコンバータは強制停止する。  
バッテリー, USBの両方の電源が取り除かれるまで「Fault」から脱することは無い。

[1] : 電源スイッチをオンしてからオフするまでの時間が早すぎるとシャットダウンボタンがうまく働かないかもしれないので  
一度バッテリーやUSBを抜かないと電源がオフできなくなる可能性がある。