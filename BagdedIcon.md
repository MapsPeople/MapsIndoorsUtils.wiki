# BagdedIcon

Image helper class that can render a badge on top of another image.

``` swift
@objcMembers public class BagdedIcon:​ NSObject
```

## Inheritance

`NSObject`

## Methods

### `bagdedIcon(config:​)`

Renders a new image with a circular or pill shaped text badge on top of it with given configuration.

``` swift
public static func bagdedIcon(config:​ BagdedIconConfiguration) -> UIImage?
```

#### Parameters

  - config:​ - config:​ The configuration to use for the badge.

#### Returns

The rendered image with a badge.
