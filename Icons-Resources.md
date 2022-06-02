🔴 Everli Icons/Resources

All resources are provided as vector drawables based (_.xml_ based on _.svg_)
We use three different classes of _resources_:

## 1. Icons

<img width="410" alt="Screenshot 2022-06-02 at 15 28 30" src="https://user-images.githubusercontent.com/20892597/171629292-026c91b8-8bd3-4a5a-a910-672e12bcd0e6.png">


## 2. Logos

<img width="563" alt="Screenshot 2022-06-02 at 15 28 35" src="https://user-images.githubusercontent.com/20892597/171629337-b13590d3-cc31-4ce6-bc3d-6e3ca2cf4888.png">


## 3. Images

<img width="853" alt="Screenshot 2022-06-02 at 15 28 39" src="https://user-images.githubusercontent.com/20892597/171629357-83f696e6-5bd7-4922-a79b-c2c3cf48acaf.png">


## Differences

  | Icons | Logos | Images 
-- | -- | -- | --
Size | 24x24 | Variable | Variable
Color | Single color -> `Black100` | Some single colorSome multicolor | Multicolor
Scope | Designed to be reused with different sizes and colors | Specific logos, can be reused | Specific illustrations

## Compose

All icons are `Painter` type, accessible via `EverliResources`

```kotlin
@Composable
fun CoolIcon() {
  Icon(
    painter = EverliResources.Icons.AddCircle,
    contentDescription = "action more",
    tint = EverliColors.Red100, // change color
    modifier = Modifier // change size
      .width(64.dp)
      .height(64.dp),
  )
}
```

To avoid hardcoded sizes, you can use the values provided by `EverliTheme`:
```kotlin
@Composable
fun CoolIcon() {
  Icon(
    painter = EverliResources.Icons.AddCircle,
    contentDescription = "action more",
    tint = EverliColors.Red100, // change color
    modifier = Modifier // change size
      .width(EverliTheme.icon.size.medium) // from theme
      .height(EverliTheme.icon.size.medium),
  )
}
```

## XML

Icons are used normally from `/drawable` inside XML or `R.drawable` in code.

```xml
<TextView
    style="@style/EverliTypography.Body.Regular"
    android:layout_width="18dp"
    android:layout_height="18dp"
    android:text="Hello"
    android:textColor="@color/black_100" />
```

You can also avoid hardcoded sizes by using the **attributes** from the theme:

```xml
<TextView
    style="@style/EverliTypography.Body.Regular"
    android:layout_width="?attr/iconSizeSmall"
    android:layout_height="?attr/iconSizeSmall"
    android:text="Hello"
    android:textColor="@color/black_100" />
```

## EverliResource Enum

`EverliResource` is a utility class supposed to be used in your data layer if needed. It can be helpful when your backend provides it in data objects

### 🔧 Utilities

`EverliResource.fromString()` -> used to handle deserialization.

`EverliResource.toPainter()` -> used to convert to Compose Painter.

`EverliResource.toResourceId()` -> used to convert to XML resource id.

## ➕ Adding a new resource

It mainly involves following the usages mentioned above:
1. First is importing the `svg` as vector drawable
2. Then a new resource in `EverliResources`
3. Then a new resource in `colors.xml`
3. Then a new enum value in `EverliResource`
4. Finally make sure you also converted `EverliResource.toPainter()` and `EverliResource.toResourceId()` and unit tests.

