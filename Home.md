## 用途
Windowsが起動できなくなったときなどに、何かと役に立つかもしれない Windows PE や
Windows RE のISOイメージ作成支援ツールです。

## ダウンロード
https://github.com/morokoshi/Build-BootableWindowsPe/releases

## 自動でできること
* 手入力する手間が省けます
* Symantec Ghostを追加できます (動作保証はしません) https://github.com/morokoshi/Build-BootableWindowsPe/wiki/Symantec-Ghost-Solution-3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E7%92%B0%E5%A2%83%E3%81%A7Windows-PE%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E3%81%AE%E4%BD%9C%E6%88%90

## 使い方
1.MainScript.ps1を右クリックしてから"PowerShellで実行"をクリックします
![image](https://cloud.githubusercontent.com/assets/760251/14570027/2133e134-037d-11e6-95fb-06d50911c6af.png)

2."上記の内容に同意します"をクリックします
![image](https://cloud.githubusercontent.com/assets/760251/14570052/3a606006-037d-11e6-8076-8e88619f7f31.png)

3."稼働させるPCのプラットフォーム" "Windows PEプロジェクトの保存先 (作業フォルダー)"を選択します
![image](https://cloud.githubusercontent.com/assets/760251/14570103/645224c6-037d-11e6-914a-76d578ec5c00.png)

4.必要に応じてカスタマイズします。
* Windows REイメージを使用する
https://github.com/morokoshi/Build-BootableWindowsPe/wiki/Windows%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%87%E3%82%A3%E3%82%B9%E3%82%AF%E3%81%8B%E3%82%89Windows-RE%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E3%82%92%E5%8F%96%E3%82%8A%E5%87%BA%E3%81%99
* Windows PEイメージに日本語言語パックをインストールする
https://github.com/morokoshi/Build-BootableWindowsPe/wiki/Windows-PE%E3%81%AB%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%81%AE%E8%A8%80%E8%AA%9E%E3%83%91%E3%83%83%E3%82%AF%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B
* Windows PE・REイメージのカスタマイズを手動でする
https://github.com/morokoshi/Build-BootableWindowsPe/wiki/Windows-PE%E3%83%BBRE%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E3%81%AE%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%82%92%E6%89%8B%E5%8B%95%E3%81%A7%E3%81%99%E3%82%8B

5."作成の開始 (この画面は閉じます)"をクリックします
![image](https://cloud.githubusercontent.com/assets/760251/14570112/70e9b834-037d-11e6-82ab-27ae88714fc8.png)
