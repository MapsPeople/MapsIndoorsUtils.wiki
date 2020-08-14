# BagdedImageConfiguration

Badge image configuration model.

``` swift
@objcMembers public class BagdedImageConfiguration
```

## Initializers

### `init(sourceImage:​badgeText:​)`

Badge image configuration model.

``` swift
public init(sourceImage:​ UIImage, badgeText:​ String)
```

## Properties

### `sourceImage`

The source image.

``` swift
let sourceImage:​ UIImage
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
