## 2016-07-11
### 概算二乗器（Approximate Squarer）
* 乗算器の概算化ではなく，二乗器を概算化してみたらどうだろう？
* 簡易実験
 - 16bit multiplier/16bit squarer
 - クロック周期制約：3.0ns
 - Synopsys Design Compiler (STARC90nm)

|演算器|Slack (ns)|Area (um2)|Dynamic Power (mW)|Leakage Power (mW)|
|---|---|---|---|---|
|Multiplier|0.15|6053.3|0.9412|0.0562|
|Squarer|0.16|2745.5|0.2631|0.0199|

* 乗算器と比較すると二乗器はかなり小さい

* 文献調査：（2014年，多分一番新しい）http://ac.els-cdn.com/S0026269214000068/1-s2.0-S0026269214000068-main.pdf?_tid=a012bbd6-4718-11e6-bbd4-00000aacb35e&acdnat=1468208357_e270a42910c43f5c362438d342f7db05

### ToDo
* 概算二乗器について文献調査
* 二乗器の概算化を考察
