整数に関する拡張演算を提供します。

# Sign

符号に関するメソッドを提供します。

## Sign.IsNegativeExclusive メソッド

値が `0` より小さい時 `true` を、それ以外の時 `false` を返します。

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
