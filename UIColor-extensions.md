UIColor extensions:
----

###UIColor (Equal):

  * Missing UIColor equality check

        - (BOOL)isEqualToColor:(UIColor *)otherColor;

###UIColor (Hex)

Adds methods for creating UIColor object from a hexadecimal string. Supported string variants are: RGB, RGBA, ARGB, #RGB, #RGBA, #ARGB.

  * Creates UIColor object from a hexadecimal string (RGB, #RGB)

        + (UIColor *)colorWithRGBHexString:(NSString *)rgbColorString;

  * Creates UIColor object from a hexadecimal string (RGBA, #RGBA)

        + (UIColor *)colorWithRGBAHexString:(NSString *)rgbaColorString;

  * Creates UIColor object from a hexadecimal string (ARGB, #ARGB)

        + (UIColor *)colorWithARGBHexString:(NSString *)argbColorString;