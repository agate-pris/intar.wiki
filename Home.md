# 概要

Intar はいくつかの数学系関数とユーティリティクラス群を提供するライブラリです。

整数演算のみで実装することで結果の再現性と再実装の容易性を担保しています。

C# で実装されており、主に Unity での利用を念頭に置いて設計されていますが、Unity 以外の .NET 環境でも動作します。

# ライセンス

ライセンスは CC0 1.0 です。どなたでも気軽にご利用いただけます。

ライセンスに関する個別の質問にはお答え致しかねます。

# 使い方

## セットアップ

[Unity Package Manager](https://docs.unity3d.com/ja/2021.3/Manual/upm-ui.html) からこのリポジトリを参照するだけでセットアップが完了します。

![intar_add](https://github.com/agate-pris/Intar/assets/12880631/9b278916-985f-4bf9-be75-3e4e0ae8f271)

他のアセンブリから使う場合は、アセンブリディフィニションに参照を追加してください。

![inatr_set](https://github.com/agate-pris/Intar/assets/12880631/ca3c68fb-f05b-49e4-ac5f-8777870e748f)

> [!NOTE]
> [NuGet パッケージ マネージャー](https://www.nuget.org/) には対応**していません**。

# ライブラリ

## [Integer](https://github.com/agate-pris/Intar/wiki/Integer)

整数に関する拡張演算を提供します。

## Math

> [!CAUTION]
> 廃止予定

## [Mathematics](https://github.com/agate-pris/Intar/wiki/Mathematics)

> [!IMPORTANT]
> **未実装**

Unity.Mathematics に類似したいくつかの行列などのライブラリを提供します。

## [Rand](https://github.com/agate-pris/Intar/wiki/Rand)

乱数生成機を提供します。

## [Splines](https://github.com/agate-pris/Intar/wiki/Splines)

スプライン曲線を提供します。

> [!WARNING]
> 未実装。
