## 標準の設定
Windows PE Builder\Base\ にあるフォルダーがコピーされます。

* x86とx64フォルダーがありますが、"稼働させるPCのプラットフォーム" に対応します。
![image](https://cloud.githubusercontent.com/assets/760251/14582149/42ce3964-0438-11e6-87a8-0712a106e453.png)

* 2行目の"コピーされるファイル"のフォルダーがコピーされます。(これはプログラム内にあるフォルダーです)
![image](https://cloud.githubusercontent.com/assets/760251/14582142/f49e0ac6-0437-11e6-9a92-4772436ecd04.png)

### 標準で用意されているファイル
* **Windows PE Builder\Base\x64\sources\recovery\tools\WinREConfig.xml** 
Windows RE用の構成ファイルです。詳しくは https://msdn.microsoft.com/ja-jp/library/jj126994.aspx をご覧ください。
![image](https://cloud.githubusercontent.com/assets/760251/14582090/5e75e75e-0436-11e6-8066-dc3ebce053d1.png)

* **Windows PE Builder\Base\x64\Windows\System32\startnet.cmd** 
Windows PE起動時に読み込まれるバッチファイルです。詳しくは https://msdn.microsoft.com/ja-jp/library/windows/hardware/dn938394.aspx をご覧ください。
![image](https://cloud.githubusercontent.com/assets/760251/14582094/68c550a0-0436-11e6-8150-d74b19eafaa4.png)

### バッチファイルのベースとなるテキストファイル
Windows PEのイメージ作成はバッチファイルを通して行われます。そのベースとなるファイルをカスタマイズできます。
* **Windows PE Builder\Base\BuildPe.txt** 
Build-Pe.bat
![image](https://cloud.githubusercontent.com/assets/760251/14582080/11ca5746-0436-11e6-81d8-4f525c191c08.png)

* **Windows PE Builder\Base\BuildPe_RequestCancel.txt** 
CleanUp-BuildedPe.bat

* **Windows PE Builder\Base\ExportReFromWim.txt** 
Export-WindowsRe.bat

### Windows PEのイメージに追加するパッケージを選択できます。この選択結果は Build-Pe.bat に反映されます。
![image](https://cloud.githubusercontent.com/assets/760251/14582378/2f066176-043e-11e6-89aa-c689f2978637.png)
