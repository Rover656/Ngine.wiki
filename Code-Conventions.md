## Naming Convention
All methods must be named in `UpperCamelCase`.

Private struct and class members must have an `_` prefix and be in `UpperCamelCase`.

Public struct and class members must be named in `UpperCamelCase`.

All enums must be prefixed with `E` and be in `UpperCamelCase`.

All structs must be prefixed with `T` and be in `UpperCamelCase`.

All local variables must be in `lowerCamelCase`.

All parameters must have an `_` suffix and be in `lowerCamelCase`.

All namespaces are based on paths and are under `NerdThings::Ngine`.

File names for code will **NOT** have any prefixes, so for example the struct TSound will be declared in the Sound.h file.

**NOTE: Prefixes and suffixes are subject to change**

# Commenting Styles
Single line comments must have a space following the `//`.

Multi-line comments must have an `*` followed by a space before each line of text. E.g
```
/*
 * This is a multi-line comment
 */
```