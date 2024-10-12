# 概要

この Wiki では開発に関する情報を取り扱います。

使い方については以下のドキュメントを参照してください。

- https://agate-pris.github.io/intar/index.html

# ライブラリ

## Extensions

## Rand

## BitOperations

[`System.Numerics.BitOperations`](https://learn.microsoft.com/ja-jp/dotnet/api/system.numerics.bitoperations) が .NET Core 3.0 ､ .NET 5 からの提供であるため Unity では利用できないので､ 他の主機能の実装に必要なメソッドを優先として実装する。

## Mathi

正数演算を用いた特殊関数の近似などを提供する。

## Overflowing

オーバーフローを取り扱う。

## Numerics

固定小数点数と Unity.Mathematics に類似したいくつかのベクトル、行列などのライブラリを提供する。

> [!IMPORTANT]
> 行列については未実装。

## [Splines](https://github.com/agate-pris/Intar/wiki/Splines)

スプライン曲線を提供する。

> [!WARNING]
> 未実装。
