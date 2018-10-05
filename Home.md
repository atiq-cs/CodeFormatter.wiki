`Welcome to the Code Formatting App's Documentation page!`

### How is the project setup first time?
Here's step by step instruction,

    dotnet new console -n CodeFormatter

    Move-Item Program.cs CodeFmt.cs

Add `CommandLineParser` Library,

    dotnet add package CommandLineParser
      Writing C:\Users\Atiq\AppData\Local\Temp\tmp980F.tmp
    info : Adding PackageReference for package 'CommandLineParser' into project 'D:\git_ws\CodeFormatter\CodeFormatter\CodeFormatter.csproj'.
    log  : Restoring packages for D:\git_ws\CodeFormatter\CodeFormatter\CodeFormatter.csproj...
    info :   CACHE https://api.nuget.org/v3-flatcontainer/commandlineparser/index.json
    info : Package 'CommandLineParser' is compatible with all the specified frameworks in project 'D:\git_ws\CodeFormatter\CodeFormatter\CodeFormatter.csproj'.
    info : PackageReference for package 'CommandLineParser' version '2.3.65' added to file 'D:\git_ws\CodeFormatter\CodeFormatter\CodeFormatter.csproj'.

I add some code to `CodeFmt.cs`. I modify the namespace name to `ConsoleApp` and class name to `CodeFormatter`.
I add `Util.cs`

I build and run the app,

    dotnet run -- --verbose
    Verbose output enabled. Current Arguments: -v True
    Quick Start Example! App is in Verbose mode!

That's the start!

### How to run?
Change dir,

    pushd D:\git_ws\CodeFormatter\CodeFormatter

Open using VS,

    .\CodeFormatter.csproj

If we open using vs using following command,

    start devenv .

It gives us,

    An unhandled exception of type 'System.IO.FileNotFoundException' occurred in Unknown Module.
    Could not load file or assembly 'System.Runtime, Version=4.2.1.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a' or one of its dependencies. The system cannot find the file specified. occurred

We run dotnet commands.