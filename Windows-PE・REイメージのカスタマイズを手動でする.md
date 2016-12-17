方法は2つあります。
## ファイルを追加する
"Base\x64"か"Base\x86"フォルダーにファイルをコピーします。
上記のフォルダーにあるファイルは、Windows PEで起動したときのXドライブに該当する場所にコピーされます。

## 機能を追加する
"Base\BuildPe.txt" で、@rem でコメントアウトしている行を編集するか記述を追加します。
* ドライバーの追加
* 64ビット版Windows向けでPXEブート対応にするためにUEFIのみにする
* USBメモリーに書き出すために "call Makewinpemedia /ufd "%PeDirectory%" E:"などを追加する
* 後でUSBメモリーに書き出すために "rd "%PeDirectory%\media" /s /q 
rd "%PeDirectory%\mount" /s /q 
rd "%PeDirectory%" /s /q " の記述を消す

https://github.com/morokoshi/Build-BootableWindowsPe/blob/master/Windows%20PE%20Builder/Windows%20PE%20Builder/Templates/Base/BuildPe.txt