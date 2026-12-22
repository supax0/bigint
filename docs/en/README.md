<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# bigint

**Integers of any size**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Signed integers that grow as needed, with the usual operators. They behave like the built-in integers wherever the two overlap: division truncates toward zero, and the bitwise operations follow two's complement.

## Features

- Addition, subtraction, multiplication, division, remainder and powers
- Greatest common divisor, integer square root, shifts and bitwise operations
- Parsing and printing in any base from 2 to 36
- Conversion to and from bytes and every built-in integer type
- Karatsuba multiplication for large numbers

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add bigint
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `bigint.big_integer` | `أعداد_كبيرة.أعداد_صحيحة_كبيرة` | The integer type and its operations |
| `bigint.limbs` | `أعداد_كبيرة.أطراف` | The low-level arithmetic on 32-bit limbs, shared with other packages |

## Notes

- Running time depends on the values. Do not use this package for secret keys; use `crypto`.
- Division by zero stops the program, as it does for the built-in integers.

## License

[MIT](../../LICENSE)
