WAR is a higher-level language you can use instead of entering raw metadata. For example, the `(eq (result) (add 2 2))` program found [here](WhyR Metadata) can be represented instead as:

```
define i32 @function() !whyr.ensures !{!{!"war", !"result == (i32)2 + (i32)2"}} {
    %a = add i32 2, 2
    ret i32 %a
}
```

WAR uses C/C++ style operators wherever possible. It has a few conventions of its own, however:
* The operators `==>` for implication and `<==>` for bidirectional implication
* For LLVM integer types, one uses `sdiv` or `udiv` instead of `/`
* Instead of `%` for modulus, one uses `mod` for logical integers, or `smod` or `umod` for LLVM integers
* `rem`, `urem`, and `srem` for remainder
* `shl`, `lshr`, and `ashr` instead of `<<` and `>>` for shifts
* `<`, `<=`, etc. are comparison operators for logical ints and reals, `ugt`, `sle`, etc. are for comparison of LLVM ints (as in LLVM's icmp operand), and `foeq`, `fueq`, `fogt`, etc. are for floats (as in the fcmp instruction).
* Quantifiers and let statements:
```
define void @function() !whyr.ensures !{!{!"war", !"exists int $x, int $y; let int $sum = $x + $y; $sum == 0"}} {
    ret void
}
```
* Casts that cause extension of LLVM ints must be qualified with whether it is zero or sign extension:
```
(i32 zext) (i16) 5326
(int sext) (i32) 42
```

The list above is not exhaustive. See [this page](Annotation Syntax) for a list of things you can do in WAR. See `src/war.y` for the exact grammar specification for WAR.