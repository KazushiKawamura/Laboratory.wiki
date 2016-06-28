## 2016-06-28
### やったこと
* フォールトセキュア高位合成に関するwikiを作成
* rdr_ced_finalを作成
* 初期演算器配置を出力するperlスクリプトを作成
 - 入力：(FILE_NAME).xml
 - 出力：(FILE_NAME)_init_placement.xml, log.txt（実行時間を記録）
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
