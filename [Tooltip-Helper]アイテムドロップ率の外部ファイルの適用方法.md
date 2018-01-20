Ver1.02からアイテムドロップ率の表示が可能になりました。
そのためには次のステップを踏む必要があります。

## **1. dropdata.xmlをダウンロードする**

**[ToolTip Helperのページ](https://github.com/Toukibi/ToSAddon/tree/master/tooltiphelper_toukibi)**に保管している**dropdata.xml**をダウンロードします。

方法がわからない人や、手っ取り早くダウンロードしたい人は  
　　**[dropdata.xmlをダウンロード](https://github.com/Toukibi/ToSAddon/raw/master/tooltiphelper_toukibi/dropdata.xml)**  
を右クリックして「対象をファイルに保存」などでダウンロードしてください。

## **2. dropdata.xmlを所定フォルダーに配置する**

1.でダウンロードしたdropdata.xmlを、下に書いている配置先フォルダーに入れてください。
```
配置先フォルダー：[ToSのフォルダー]\addons\tooltiphelper_toukibi\
```

## **3. ToS内でコマンドを実行する**

ToS内で、次のコマンドを実行すると読み込みが行われます。
```
/tth import
```
このコマンドを実行すると**10秒弱画面が固まる**ので、実行時は注意してください。  
読み込み完了の表示が出れば成功です。

## **コマンドの実行するタイミング**
このコマンドは一度実行すると、クライアントを終了するまでドロップ率の情報は保持されます。  
したがって、クライアントを起動した度に一度だけ実行すれば十分です。