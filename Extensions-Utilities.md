# Extensions

`designsystem-utilities` provides various extensions and utilities functions as helpers. Usually the utilities functions are attached to the `Companion` object of a certain type.

## Color 

### fromHex

ℹ️ This an utility method in `Color.Companion`

Convert a hex value string to a `Color`
- If the conversion fails, `fallbackColor` will be returned
- If `hexValue` is null, `fallbackColor` will be returned
- If `fallbackColor` is not provided, `Color.White` will be returned


```kotlin
// valid values
val white = Color.fromHex("#ffffff")
val anotherWhite = Color.fromHex("#FFFFFFFF")

// exception
val exception = Color.fromHex("ffffff")
```

### ifUnspecified

Chain colors values until a color != `Color.Unspecified` is found.

```kotlin
val color = someColor.ifUnspecified(anotherColor).ifUnspecified(someOthercolor)
```

## Dp 

### toRoundedShape

Creates a `RoundedCornerShape` from a `Dp` value.

```kotlin
val shape = 8.dp.toRoundedShape()
```
