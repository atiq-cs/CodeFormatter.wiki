# Introduction
It is a Code Formatting Application with limited features.

Following actions should be supported,

 - Indentation Fix (both inside/outside comment)
 - Comment style fixing

Before running "Indentation Fix", tab replacement should be run.

Following is currently supported,

 - Tab replacement (supports simulation or `noop`as well)

`no op` example,

    $ dotnet run -- --replaceTabs --path D:\Code\MyApp --simulate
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

Tab replace example,

    $ CodeFormatter --replaceTabs --path D:\Code\MyCoolApp

Next tasks right now,

    $ CodeFormatter --replaceTabs --path D:\Code\MyCoolApp

Then priority task is to, **implement comment style correction/consistency**.
Run this after running tab replacement and indentation fix.

Indentation,
- if indentation's tab replace with 2 spaces
- know indentation settings (outside of comment/comment blocks**)
 if more than 2 spaces is indentation replace those with 2 spaces

In addition to above, following should be supported,

- backup files when specified in CLA

Simulation might not show situations where file is in use or an IO exception for write access.