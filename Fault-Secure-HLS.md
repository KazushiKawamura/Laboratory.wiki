## 2016-07-06
### やったこと
* 従来の高位合成手法のプログラムを見直し
 - スケジューリング/バインディング（足りない演算器を追加→再計算CDFGをスケジューリング/バインディング→比較器を追加→演算器を追加→比較ノードをスケジューリング/バインディング→エッジを切断）
 - 再計算CDFGのスケジューリング/バインディングにおいてもバランス化を導入
 - メモリユニットの配置を調整
* 通常の高位合成を実行するperlスクリプトを作成
 - 入力：(FILE_NAME)_placement.xml
 - 出力：(FILE_NAME)_output.xml, log.txt（実行時間を記録）, cont.txt（コントローラ情報を記録）
 - 標準出力：合成結果

### 実験
* 以下の3アプリケーションを対象とした
* **copyはうまく合成できなかったため，プログラムの修正が必要**

|アプリケーション|島数|島サイズ|クロック周期制約|演算器制約|
|---|---|---|---|---|
|dct|4×3|90um×90um (satisfied)|3.0ns|ADDx4,MULx4|
|ewf3|3×3|90um×90um (violated)|3.0ns|ADDx4,MULx2|
|fir|4×3|90um×90um (violated)|3.0ns|ADDx4,MULx4,MEMx1|

## 2016-06-30
### やったこと
* 通常の高位合成手法のプログラムを見直し
 - スケジューリング/バインディング
 - レジスタバインディング
 - ポート割り当て
 - コントローラ合成
* 通常の高位合成を実行するperlスクリプトを作成
 - 入力：(FILE_NAME)_placement.xml
 - 出力：(FILE_NAME)_output.xml, log.txt（実行時間を記録）, cont.txt（コントローラ情報を記録）
 - 標準出力：合成結果
* 初期バインディングにて演算器が足りなくなる可能性あり
 - 足りない場合，警告メッセージを出力

### 実験
* 以下の4アプリケーションを対象とした

|アプリケーション|島数|島サイズ|クロック周期制約|演算器制約|
|---|---|---|---|---|
|dct|3×2|90um×90um|3.0ns|ADDx4,MULx4|
|ewf3|2×2|90um×90um|3.0ns|ADDx4,MULx2|
|fir|3×2|90um×90um|3.0ns|ADDx4,MULx4,MEMx1|
|copy|5×3|140um×140um|4.0ns|ADDx4,SUBx1,CMPx1,SFTx2,ANDx1,MULx4,MEMx1|

* 実験をする上での注意
 - 入力ファイル中で用意するレジスタやコントローラは，最低でも島数以上とする

## 2016-06-28
### やったこと
* フォールトセキュア高位合成に関するwikiを作成
* rdr_ced_finalを作成
* 初期演算器配置を出力するperlスクリプトを作成
 - 入力：(FILE_NAME).xml
 - 出力：(FILE_NAME)_placement.xml, log.txt（実行時間を記録）
* 初期スケジューリングプログラムを見直し，修正
 - ASAP, ALAPを演算器制約付きで実行するのはおかしいのでは？（slack=(ALAPでのステップ数)-(ASAPでのステップ数)が負数になる可能性がある）
 - Force-directed schedulingの確認：self forceの計算（[参考](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=31522)）
* 初期演算器配置プログラムを修正
 - 初期スケジューリングの場合と同様，演算器制約付きASAP, ALAPはおかしい

### Perlでのつまづき
```perl
my(@comma_splited) = split(/,/, $string);
my(@dot_splited) = split(/\./, $string);
```
* Perlで"."は連結を表すため，"."でsplitしたい場合は"\\."とする
