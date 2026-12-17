# UltraGrid ヘッダーの高さを変更するには

UltraGrid のヘッダー行の高さを変更するサンプルです。
ヘッダーのキャプションに改行が含まれると、既定の高さでは全体が表示されません。`ColHeaderLines` プロパティで、ヘッダーに表示する行数を指定して、キャプション全体が見えるようにしています。

## ポイント

- [Form1.cs](UltraGrid_HeaderCaption/Form1.cs): `ultraGrid1_InitializeLayout` で、`e.Layout.Bands[0].ColHeaderLines` に 2 を指定しています。

詳しい解説は、KB 記事「[UltraGrid ヘッダーの高さを変更するには](https://kb.jp.infragistics.com/?p=5269)」を参照してください。

## 実行方法

Visual Studio でソリューション `UltraGrid_HeaderCaption.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics Windows Forms の 20.1 (`Infragistics4.*.v20.1`) を参照します。Infragistics 製品のライセンスと、該当バージョンのアセンブリが必要です。
このサンプルは、作成時点の版のまま保存しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
