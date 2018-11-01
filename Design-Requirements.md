# Introduction
It is a Code Formatting Application with limited features. One of the major goals of the application is to help automation.

When application is launch it runs with default settings. More on default settings below.

It does following,
 - Checks if tab exists in current source file. If it does then Tab replacement is performed.
 - If indentation found in the source does not match with indentation settings provided (both inside/outside comment) then it fixes indentation.
 - Apply comment style fix if it's required

It supports simulation or `noop`.

`no op` example,

    $ dotnet run -- --path D:\Code\MyApp --simulate
    Selected Action: replacing tabs (simulated)
    Processing Directory: D:\Code\MyApp, File list:
     [Ignored] .git
     algo\kadane_demo.cpp
     algo\longest_common_substring.cpp
     algo\Graph\01_BFS.cpp
     Basics\basic_sort.cpp
     Basics\initializer_demo.cpp
     Basics\next_permutation_implementation.cpp
     Basics\cpp_lang_etc_features\p05_my_for_each_test.cpp
     coding-template\cpp\Template.cpp
     coding-template\cpp\Template_without_class.cpp
     ds\linked-list\reverse-demo.cpp
     ds\linked-list\reverse.cs
     general-solving\coding-tests\find_balance_index.cpp
     general-solving\hackerrank\algo\implementation\029_find-digits.cpp
     general-solving\hackerrank\algo\warmup\006_plus-minus.cs
     general-solving\leetcode\0006_ZigZagConversion.cpp
     general-solving\leetcode\0053_maximum-subarray.cs
     ... ...
     [Ignored] Workspace
    Number of files modified: 197
    Following source files covered:
     .cpp, .cs, .java, .c

We can skip tab replacement or indentation fix when we are running it on large number of files and we know for sure that they don't have tabs or a different indentation settings.

If we want to run it without tab replacement, command line would look like,

    $ CodeFormatter --NoTabReplace --path D:\Code\MyCoolApp

Similarly if we want to omit indentation fix,

    $ CodeFormatter --NoIndent --path D:\Code\MyCoolApp

In summary, we want to perform mentioned steps above, by default. However, we support specifying no tab replace and no indent for performance reasons.

## More details on actions
### Indentation
Key points to note,

- if indentation's tab replace with 2 spaces
- know indentation settings (outside of comment/comment blocks**)
 if more than 2 spaces is indentation replace those with 2 spaces

In addition to above, following should be supported,

- backup files when specified in CLA

## Simulation
Simulation might not show situations where file is in use or an IO exception for write access.

## Default Settings
### Tab Replace
Replaces tabs with by default with 2 spaces.
### Indent Fix
Replaces indentation (of n spaces) by default with 2 spaces.