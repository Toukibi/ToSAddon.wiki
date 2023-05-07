# KoJaNameTranslater 翻訳エンジンをGoogleからPapagoに変更する
韓国語においてはGoogleよりもPapagoのほうがはるかに良い翻訳結果を得ることが可能です。  
KoJaSimpleTranslater翻訳アプリは翻訳エンジンをGoogleとPapagoの2種類から選ぶことが可能です。  
一例ですが、[마신]という紫の羽のマークのギルドがありますが、Google翻訳では[歌う]と翻訳されますが、Papagoでは本来の[魔神]と翻訳されます。  
ここでは、翻訳エンジンの切り替え方を説明します。しかし、下の注意事項をよく読んで自己責任で行ってください。  
**この変更によって起こったいかなる問題・不具合に対して私とうきびは一切の責任を持ちません**  
  
## 注意事項
Papago翻訳においては、**URLの直呼び出しによる翻訳及び機械的な連続翻訳を規約で禁止しております**。この翻訳アプリのPapago翻訳モードではこのいずれにも違反する形になります。  
あまりにたくさんの翻訳を一気に行うとNaver社から一時的または恒久的なアクセス制限を受ける可能性があります。  
このことを承知して、万が一制限を受けたなど問題が発生しても私とうきびに一切の苦情を入れないことを約束の上で以下の変更を行ってください。  
出来ない方はGoogleのままで翻訳し、定期的にMemoriseData.datの中身をPapagoのWeb翻訳に1個1個貼り付けして翻訳して中身を編集する方法で翻訳精度を上げるようにしてください。
こちらの方法ですと、正規の使い方のため問題にはなりません。  
  
## 翻訳エンジンの切り替え方法
1. KoJaSimpleTranslaterのフォルダーを開いてください。  
![KoJaSimpleTranslaterのファイル一覧の画像](https://github.com/Toukibi/ToSAddon/blob/ForImage/KoJaNameTranslater/img/FileList_Config.jpg)
1. 上図で青く選択されているファイル**KoJaSimpleTranselator.exe.config**を開いてください。
1. 次のような小難しそうな内容が表示されると思います。
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <configSections>
        <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >
            <section name="KoJaSimpleTranslator.My.MySettings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
        </sectionGroup>
    </configSections>
    <startup>
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.7.2" />
    </startup>
    <applicationSettings>
        <KoJaSimpleTranslator.My.MySettings>
            <setting name="TranslateTo" serializeAs="String">
                <value>ja</value>
            </setting>
            <setting name="WaitTime" serializeAs="String">
                <value>500</value>
            </setting>
            <setting name="Engine" serializeAs="String">
                <value>Google</value>
            </setting>
        </KoJaSimpleTranslator.My.MySettings>
    </applicationSettings>
</configuration>
```
上の方の内容は読み飛ばして、下の方を見ると  
```xml
            <setting name="Engine" serializeAs="String">
                <value>Google</value>
            </setting>
```
という記載があると思います。  
4. この[Google]を[Papago]に書き換えて上書き保存して、KoJaSimpleTranslater.exeを再起動すると適用が完了します。  
**くれぐれも自己責任の上で変更を行ってください。再三言いますが、私とうきびは起こった問題に対して一切の責任を持ちません。**