# Float16

Starting with Shader Model 6.2, we are introducing true 16-bit floating point precision type with option /true-float16. If this mode is enabled, min16float will be disabled and will automatically converted to half type. This is still not a full support for float16 as there are no atomic operations supported for float16. This is an optional feature, and not a required feature for shader model 6.2.

# Metadata Change

no-minfloat16 will map to shader flags.

# DXIL scalar type in Shader Model 6.2

| HLSL          | DXIL          | DXIL with /true-float16 |
| :-----------: | :-----------: | :---------------------: |
| min10float    | float16       | float16                 |
| min16float    | float16       | float16                 |
| half          | float32       | float16                 |
| float         | float32       | float32                 |

min16float is equivalent to half in /true-float16 mode.
For default mode, float16 is still interpreted same as it was in prior shader models: 32-bit floating point with 16-bit arithmetic precisions.

# C Buffer Alignment

Constant buffer still contains legacy 4 DWORD (128 bit) alignment. For float16, we can fit up to 8 halfs for a single pitch.
As before, all types will be naturally aligned and each scalar type only belongs to a single pitch.

# Structure Alignemnt

HLSL Structure will follow natural alignment for scalar types (#pragma pack(8)).

# Byte Address Buffer

Currently byte address buffer can only load uint type as a minimum. We want to change this so that we can load different types. I propose that we do the following: Create a templated Load method that allows you to load types like so:

    float f1 = buffer.Load<float>(idx);
    half4 h1 = buffer.Load<half4>(idx);
    half4x4 m1 = buffer.Load<half4x4>(idx);

This change not only applies to half types, but other types as well.

# Type Buffer

No change.
    
# Atomic Operations

No atomic operations for float16 are supported.

# Intrinsics

HLSL intrinsics for float16 are supported.
