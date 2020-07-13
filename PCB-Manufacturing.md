# 見積
試作基板はJLCPCBで製造した。  
見積時の設定は以下の通り。  
レジスト色に関しては緑色を推奨するが他の色でもいけるだろう。
![PCB Quote](https://github.com/Nkyoku/phoenix-pcb/wiki/images/pcb-quote.png)

# PCB Stackup
JLCPCBの6層板のスタックアップは以下の表のようになっている。  
なんと3層目と4層目はそれぞれ2層目、5層目から離れている。  
そのため2層目と5層目をベタGNDにして1, 3, 4, 6層を信号と電源するという設計はできない。  
仕方が無いので1⇔2層, 3⇔4層, 6⇔5層のペアを作り、2, 4, 5層をほぼベタGNDにして設計している。  
また、1⇔2層と6⇔5層は0.1mm間隔だが、3⇔4層は0.127mm間隔でありさらに板材も異なるという点も注意が必要である。  
この基板には差動伝送線路が多く存在するが層によってペア間隔を変えることで対応している。

| Layer         | Material Type | Thickness |                           |
|---------------|---------------|-----------|---------------------------|
| Top Layer1    | Copper        | 0.035 mm  |                           |
| Prepreg       | 2313          | 0.1 mm    |                           |
| Inner Layer2  | Copper        | 0.0175 mm | 0.6 mm (with copper core) |
| Core          | Core          | 0.565 mm  |                           |
| Inner Layer3  | Copper        | 0.0175 mm |                           |
| Prepreg       | 2116          | 0.127 mm  |                           |
| Bottom Layer4 | Copper        | 0.0175 mm | 0.6 mm (with copper core) |
| Core          | Core          | 0.565 mm  |                           |
| Inner Layer5  | Copper        | 0.0175 mm |                           |
| Prepreg       | 2313          | 0.1 mm    |                           |
| Bottom Layer6 | Copper        | 0.035 mm  |                           |
