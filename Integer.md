整数に関する拡張演算を提供します。

# BitOperations

> [!NOTE]
> あとで書く

## BitOperations.LeadingZeroCount メソッド

> [!NOTE]
> あとで書く

> [!NOTE]
> このメソッドは .NET 7 以上の場合、内部で [System.BitOperations.LeadingZeroCount](https://learn.microsoft.com/ja-jp/dotnet/api/system.numerics.bitoperations.leadingzerocount?view=net-7.0) を呼び出します。

## BitOperations.PopCount メソッド

> [!NOTE]
> あとで書く

## BitOperations.RotateLeft メソッド

> [!NOTE]
> あとで書く

## BitOperations.RotateRight メソッド

> [!NOTE]
> あとで書く

# Sign

符号に関するメソッドを提供します。

> [!TIP]
> すべてのメソッドは拡張メソッドの形式で提供されます。

```cs
using AgatePris.Intar.Integer;
```

上記のように `using AgatePris.Intar.Integer` ディレクティブを使用してスコープに含めることで、以下のように呼び出すことができます。

```cs
Assert.IsTrue(0.IsNegativeInclusive());
Assert.IsTrue(0L.IsNegativeInclusive())
Assert.IsFalse(0.IsPositiveExclusive());
Assert.IsFalse(0L.IsPositiveExclusive());
```

> [!NOTE]
> 負数の場合メンバー アクセス式 `.` が単項 `-` 演算子に優先されるため、カッコで括る必要があります。

```cs
// エラー
// _ =-1.IsZero();
_ = (-1).IsZero();
```

## Sign.IsNegativeExclusive メソッド

値が `0` より小さい時 `true` を、それ以外の時 `false` を返します。

> [!NOTE]
> このメソッドは .NET 7 以上の場合、内部でそれぞれ [Int32.IsNegative](https://learn.microsoft.com/ja-jp/dotnet/api/system.int32.isnegative?view=net-7.0) および [Int64.IsNegative](https://learn.microsoft.com/ja-jp/dotnet/api/system.int64.isnegative?view=net-7.0) を呼び出します。

```cs
public static bool IsNegativeExclusive(this int x);
```

```cs
public static bool IsNegativeExclusive(this long x);
```

## Sign.IsNegativeInclusive メソッド

値が `0` 以下の時 `true` を、それ以外の時 `false` を返します。

```cs
public static bool IsNegativeInclusive(this int x);
```

```cs
public static bool IsNegativeInclusive(this long x);
```

## Sign.IsPositiveExclusive メソッド

値が `0` より大きい時 `true` を、それ以外の時 `false` を返します。

```cs
public static bool IsPositiveExclusive(this int x);
```

```cs
public static bool IsPositiveExclusive(this long x);
```

## Sign.IsPositiveInclusive メソッド

値が `0` 以上の時 `true` を、それ以外の時 `false` を返します。

> [!NOTE]
> このメソッドは .NET 7 以上の場合、内部でそれぞれ [Int32.IsPositive](https://learn.microsoft.com/ja-jp/dotnet/api/system.int32.ispositive?view=net-7.0) および [Int64.IsPositive](https://learn.microsoft.com/ja-jp/dotnet/api/system.int64.ispositive?view=net-7.0) を呼び出します。

```cs
public static bool IsPositiveInclusive(this int x);
```

```cs
public static bool IsPositiveInclusive(this long x);
```

## Sign.IsZero メソッド

値が `0` の時 `true` を、それ以外の時 `false` を返します。

```cs
public static bool IsZero(this int x);
```

```cs
public static bool IsZero(this long x);
```

# Wrapping

> [!NOTE]
> あとで書く
