UIColor extensions:
----

###UIColor (Equal):
  * **isEqualToColor** - missing UIColor equality check

###UIColor (Hex)

Adds methods for creating UIColor object from a hexadecimal string. Supported string variants are: RGB, RGBA, ARGB, #RGB, #RGBA, #ARGB.

  * **colorWithRGBHexString** - creates UIColor object from a hexadecimal string (RGB, #RGB)
  * **colorWithRGBAHexString** - creates UIColor object from a hexadecimal string (RGBA, #RGBA)
  * **colorWithARGBHexString** - creates UIColor object from a hexadecimal string (ARGB, #ARGB)