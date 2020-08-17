# BagdedIconConfiguration

Badge icon configuration model.

``` swift
@objcMembers public class BagdedIconConfiguration:​ NSObject
```

## Inheritance

`NSObject`

## Initializers

### `init(originalIcon:​badgeText:​)`

Badge icon configuration initialiser.

``` swift
public init(originalIcon:​ UIImage, badgeText:​ String)
```

#### Parameters

  - originalIcon:​ - originalIcon:​ The original icon image on which a badge must be added.
  - badgeText:​ - badgeText:​ The badge text string.

## Properties

### `originalIcon`

The source icon image.

``` swift
let originalIcon:​ UIImage
```

### `badgeText`

The badge text that should be rendered inside the badge.

``` swift
let badgeText:​ String
```

### `badgeTextColor`

Set the badge text color.

``` swift
var badgeTextColor:​ UIColor
```

### `badgePadding`

Set the padding between the badge text and the edge of the badge. Default is 2 points.

``` swift
var badgePadding:​ CGFloat
```

### `badgeBackgroundColor`

Set the background color for the badge. Default is DarkGray.

``` swift
var badgeBackgroundColor:​ UIColor
```

### `badgeFont`

Set the font that should be used when rendering the badge text. Default is system font with size 16.

``` swift
var badgeFont:​ UIFont
```

### `bagdePosition`

Set the position of the badge. Default is top right.

``` swift
var bagdePosition:​ BagdePosition
```
