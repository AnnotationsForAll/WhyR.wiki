WhyR takes in an LLVM program enhanced with WhyR annotations. These annotations are stored in the form of LLVM metadata nodes. [This page](http://llvm.org/docs/LangRef.html) contains the format of IR files used by LLVM.

Function definitions and instructions can be annotated with named metadata nodes. WhyR generates annotations for functions with metadata nodes named `whyr.requires` and `whyr.ensures`, and instructions pay attention to `whyr.assert` and `whyr.assume`. The contents of these nodes represent a clause in WhyR annotation format. The format accepts either LLVM constants or metadata subnodes, which are parsed in an s-expression like format.

For example, a function can have an ensures clause of the following s-expression:

```
(eq (result) (add 2 2))
```

By converting it into the following LLVM IR:

```
define i32 @function() !whyr.ensures !{!{!"eq", !{!"result"}, !{!"add", i32 2, i32 2}}} {
    %a = add i32 2, 2
    ret i32 %a
}
```

See `src/parser.cpp` for a list of s-expressions the WhyR parser currently can accept.

## Format Notes

Note that the first enclosing `!{}` around the argument to `!whyr.ensures` is necessary; it is a part of LLVM syntax that all named metadata has to be inside a node. For example, this program requires true:

```
define void @function() !whyr.requires !{!{!"true"}} {
    ret void
}
```

While this program is a WhyR syntax error, because WhyR is receiving just a string, and not an expression node:

```
define void @function() !whyr.requires !{!"true"} {
    ret void
}
```

## Asserts/Assumes

Here's a small example of how to add asserts and assumes to LLVM:

```
define void @function() {
    %a = add i32 2, 2
    ret void, !whyr.assert !{!{!"eq", !{!"var", !"a"}, i32 4}}
}
```