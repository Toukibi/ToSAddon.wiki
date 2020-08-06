Ver1.02からアイテムドロップ率の表示が可能になりました。
そのためには次のステップを踏む必要があります。
# Ver1.08以降の場合(dropdata.tsvを読み込ませます)
Ver1.07以前のdropdata.xmlを読み込ませる方法は[こちら](#ver107以前の場合dropdataxmlを読み込ませます)から

## **1. dropdata.xmlをダウンロードする**

**[ToolTip Helperのページ](https://github.com/Toukibi/ToSAddon/tree/master/tooltiphelper_toukibi)**に保管している**dropdata.tsv**をダウンロードします。

方法がわからない人や、手っ取り早くダウンロードしたい人は  
　　**[dropdata.tsvをダウンロード](https://github.com/Toukibi/ToSAddon/raw/master/tooltiphelper_toukibi/dropdata.tsv)**  
を右クリックして「対象をファイルに保存」などでダウンロードしてください。

## **2. dropdata.tsvを所定フォルダーに配置する**

1.でダウンロードしたdropdata.tsvを、下に書いている配置先フォルダーに入れてください。
```
配置先フォルダー：[ToSのフォルダー]\addons\tooltiphelper_toukibi\
```

## **3. ToS内でコマンドを実行する**

ToS内で、次のコマンドを実行すると読み込みが行われます。
```
/tth import
```
このコマンドを実行した0.5秒後に読み込み処理が開始されます。  
読み込み完了の表示が出れば成功です。

## **コマンドの実行するタイミング**
このコマンドは一度実行すると、クライアントを終了するまでドロップ率の情報は保持されます。  
したがって、クライアントを起動した度に一度だけ実行すれば十分です。   
また、Ver1.08からは次のTipsに書いてある方法で起動時に自動的に読み込ませることもできます。
  
### **[Tips]**  
```
/tth
```
コマンドで設定画面を開き、その中にある[**外部ファイル(dropdata.tsv)の自動読み込みを行う**]オプションをONにすると、ToSの起動時に自動的にアイテムドロップ率データを読み込むようになります。

***
# Ver1.07以前の場合(dropdata.xmlを読み込ませます)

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