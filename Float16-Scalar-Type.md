# Float16

Starting with Shader Model 6.2, we are introducing true 16-bit floating point precision type with option /no-min-precision. If this mode is enabled, min16float will be disabled and will automatically converted to half type. This is still not a full support for float16 as there are no atomic operations supported for float16.

# Metadata Change

/no-min-precision option will map to UseNativeLowPrecision in the shader flag.

# DXIL scalar type in Shader Model 6.2

| HLSL          | DXIL       | DXIL with /no-min-precision |
| :-----------: | :--------: | :---------------------:     |
| min10float    | half       | half                        |
| min16float    | half       | half                        |
| half          | float      | half                        |
| float         | float      | float                       |
| min12int      | i16        | i32                         |
| min16int      | i16        | i32                         |
| int           | i32        | i32                         |

min16float is equivalent to half in /no-min-precision
For default mode, float16 is still interpreted same as it was in prior shader models: 32-bit floating point with 16-bit arithmetic precisions.

# Legacy Constant Buffer Alignment

Legacy Constant buffer still contains legacy 4 DWORD (128 bit) row alignment for indexing. For float16, we can fit up to 8 halfs for a single row.

# Structure Alignment

HLSL Structure will follow natural alignment for scalar types. This is equivalent to the layout a C++ compiler would produce under #pragma pack (8).

# Byte Address Buffer

Currently byte address buffer can only load uint type as a minimum. We want to change this so that we can load different types. The propasal is the following: Create a templated Load method that allows you to load types like so:

    float f1 = buffer.Load<float>(idx);
    half4 h1 = buffer.Load<half4>(idx);

This change not only applies to half types, but other types as well.

# Type Buffer

No change.
    
# Atomic Operations

No atomic operations for float16 are supported.

# Intrinsics

HLSL intrinsics for float16 are supported for all intrinsics that supported min16float.
