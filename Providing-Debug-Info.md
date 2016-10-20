When Clang assembles programs in LLVM, the -g flag adds debug location metadata to functions and instructions, so portions of code can be traced back to a file and line number. WhyR metadata can also be made to correspond to specific parts of a file.

Take this example program:

```
define i32 @function() !whyr.ensures !{!{!"eq", !{!"result"}, !{!"add", i32 2, i32 2}}} {
    %a = add i32 2, 2
    ret i32 %a
}
```

Let's say that this WhyR annotation was generated automatically from a source file. If the annotation, written in another language, occurred in the file "./test.file", on line 10, between columns 48 and 60, one could specify this like so:

```
define i32 @function() !whyr.ensures !{!{!{!"eq", !{!"./test.file", !"10", !"48", !"60"}}, !{!"result"}, !{!"add", i32 2, i32 2}}} {
    %a = add i32 2, 2
    ret i32 %a
}
```

There are some cases where something may have multiple sources. For example, in C, an expression can be on a certain line, but was constructed from a macro on a different line. Since LLVM debug info supports the inclusion of multiple location info descriptions, so do we:

```
define i32 @function() !whyr.ensures !{!{!{!"eq", !{!"./test.file", !"10", !"48", !"60"}, !{!"./macro.file", !"2"}}, !{!"result"}, !{!"add", i32 2, i32 2}}} {
    %a = add i32 2, 2
    ret i32 %a
}

```

Note that the line and/or column fields can be omitted.

In addition to file sources, you can also specify an expression label. This allows Why3 generation to give better names for goals:

```
define i32 @function() !whyr.ensures !{!{!{!"eq", !"label", !{!"./test.file", !"10", !"48", !"60"}}, !{!"result"}, !{!"add", i32 2, i32 2}}} {
    %a = add i32 2, 2
    ret i32 %a
}
```

In [WAR](The WhyR Annotation Language (WAR)), this is equivalent to:

```
label: result == (i32)(2+2)
```