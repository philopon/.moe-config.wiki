かなりアルファ
==

設定
--
`.moe-config\dat\*.ajf`を設定ファイルとして読み込むので、デフォルトの`sample.ajf`を任意の名前(`MP2_6-31Gd.ajf`など)で同階層にコピーして複数の設定を使い分ける事が出来る。

テンプレートに対して、以下の操作を行なう。

* `&FRAGMENT`、`&XYZ` (保存時に`Use XYZ namelist instead of ReadGeom`にチェックを入れた場合)
* `&CNTRL`の先頭に`ReadGeom` (保存時に`Use XYZ namelist instead of ReadGeom`にチェックを入れなかった場合)、`Charge`を追加
* `&FMOCNTRL`の先頭に`NF`、`LigandCharge`を追加

そのため、テンプレートにはそれらを含めない。(重複のチェックをしていないため)