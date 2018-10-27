_Welcome to the Code Formatting App's Developer Documentation page!_

### How to setup the project first time for development?
Here's step by step instruction,
1. Create console app,
```
New-Item D:\Code\CodeFormatter -Type Directory
pushd D:\Code\CodeFormatter
dotnet new console -n CodeFormatter
```

2. Rename to something relevant,
```
Set-Location CodeFormatter
Move-Item Program.cs CodeFmt.cs
```
3. Add `CommandLineParser` Library,
```
dotnet add package CommandLineParser
  Writing C:\Users\Atiq\AppData\Local\Temp\tmp980F.tmp
info : Adding PackageReference for package 'CommandLineParser' into project 'D:\git_ws\CodeFormatter\CodeFormatter\CodeFormatter.csproj'.
log  : Restoring packages for D:\git_ws\CodeFormatter\CodeFormatter\CodeFormatter.csproj...
info :   CACHE https://api.nuget.org/v3-flatcontainer/commandlineparser/index.json
info : Package 'CommandLineParser' is compatible with all the specified frameworks in project 'D:\git_ws\CodeFormatter\CodeFormatter\CodeFormatter.csproj'.
info : PackageReference for package 'CommandLineParser' version '2.3.65' added to file 'D:\git_ws\CodeFormatter\CodeFormatter\CodeFormatter.csproj'.
```

4. I add some code to `CodeFmt.cs`. I modify the namespace name to `ConsoleApp` and class name to `CodeFormatter`.

5. I build and run the app,
```
$ dotnet run -- --replaceTabs
Replacing tabs..
```
That's the start!

### How to open using VS/run?
Change dir,

    pushd D:\git_ws\CodeFormatter\CodeFormatter

Open using VS,

    .\CodeFormatter.csproj

If we open using vs using following command,

    start devenv .

It gives us when I try to run the project,

    An unhandled exception of type 'System.IO.FileNotFoundException' occurred in Unknown Module.
    Could not load file or assembly 'System.Runtime, Version=4.2.1.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a' or one of its dependencies. The system cannot find the file specified. occurred

Hence, opening using project file or an msbuild command work better!

We run dotnet commands.