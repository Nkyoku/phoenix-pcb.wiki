# Programming FPGA (10CL025YU256C8G)
<img src="https://github.com/Nkyoku/phoenix-pcb/wiki/images/programming_fpga.jpg" width="640px"><br>
1. 上の写真のようにUSB BlasterとJTAG端子を接続する。  
なお写真中では正規品ではなく自作した[USB Blasterもどき](http://sa89a.net/mp.cgi/ele/ub.htm)を使用している。  
1.8V対応のUSB Blasterもどきの基板データは[ここ](https://1drv.ms/u/s!AOROIzx4dgpXom8)。
2. バッテリー端子あるいはUSB Type-C ポート2から給電し、電源スイッチをオンする。
3. [Quartus® はじめてガイド - デバイス・プログラミングの方法](https://www.macnica.co.jp/business/semiconductor/articles/intel/95605/)を参考に  
FPGAのコンフィギュレーションやフラッシュメモリの書き換えを行う。  
基板にはEPCQ16互換のフラッシュメモリが搭載されている。

なおロボットが動いている最中にコンフィギュレーションしても回路的には特に問題ない。