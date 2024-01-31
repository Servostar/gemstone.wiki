# Programming language specification

## Primitive data types
The most fundamental types of data. They provide the base upon everything else is built. A primitive type has 2 properties: size in bytes and arithmetic model (additionally specifies representation on bit level). There are exactly two primitive data types:

| Type name | size in bytes | arithmetic model |
| - | - | - |
| `int` | 4 | signed integer stored as two's complement with the MSB representing the sign bit |
| `float` | 4 | signed single precision floating point as specified by IEEE-754 |

### Automatic type coercion
Primitive types `int` and `float` are automatically converted into each other upon need. This is a lossy conversion. A float may not have the precision to store every digit of a given integer. Likewise the fraction of any float will be truncated.

## Composite data types
Primitive data types provide the foundation upon which direct derivations can be built. The derivations of primitive types we call composite types. A composite type modifies or extends the definition of a primitive or another composite type.
Extensions or modifications can mean adding or removing a sign bit, exchanging the arithmetic model, etc.
The declaration of a composite data type is made with the following syntax:

`<sign> <scale> <base> = $name`

### Sign
The `<sign>` is a keyword specifying whether to implement a sign bit or not. Possible values are:
- `signed`: for a single sign bit
- `unsigned`: for no sign bit

### Scale
`<scale>` describes the scaling factor to use. This is a rational factor used alongside the byte size of the base. To calculate the final size of the composite type multiply all factors with the base types size in bytes.

#### Possible values
| Name | Factor |
| - | - |
| short | $2^{-1}$ |
| long | $2$ |
| half | $2^{-1}$ |
| double | $2$ |

#### Examples:
IEEE-754 double precision floating point: `long float` with size: `4 bytes * 2 = 8 bytes` <br>
32-Bit integer: `half long int` with size: `4 bytes * 2 * 2^(-1) = 4 bytes` <br>
A single byte: `half short int` with size: `4 bytes * 2^(-1) * 2^(-1) = 1 byte` <br>

#### Limitations:
The size of composite type cannot exceed 32 and be lower than 1 nor be a non integral value.
A notable exception is the primitive type `float`. Its size is constrained to 2, 4, 8, 10, 16 and 32 in order to remain compliant with the IEEE-754 standard. A platform may choose to only provide implementations for only a few of the previously named sizes. On x86 and x64 and ARM the most common composite floats are of the sizes: 4 (float) and 8 (double).

### Base
The base of a composite type specifies on which primitive or composite type a derivation is to be built.

## Example types
```cpp
long float = double_precision
short short int = ascii
double int = long_int
```
## Storage qualifier
Variables may have storage qualifier. These keywords describe how a variable is to be stored upon its creation. Available options are:
- `local`: store variable on function-local stack
- `global`: store variable on dynamically process-level heap
- `static`: store variable in process-level data segment with static allocation
