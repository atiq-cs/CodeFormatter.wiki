previous in Main.cs,

    [Option('i', "indent", Required = false, HelpText = "Fix indentation to two spaces.")]
    public bool Indent { get; set; }

CodeFmt.cs,

CodeFmt.cs,

    public void IndentFix(string filePath, byte numChars = 2) {
      if (string.IsNullOrEmpty(Path))
        return;

      string[] lines = File.ReadAllLines(filePath);
      Util utilDemo = new Util();
      int numIndentSpaces = utilDemo.GetIndentAmount(lines);

      if (numIndentSpaces == 0) {
        Console.Write(" [Ignored] " + GetSimplifiedPath(filePath) + ": ");
        var color = Console.ForegroundColor;
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine("indent unrecognized!");
        Console.ForegroundColor = color;
      }
      else if (numIndentSpaces == numChars)
        Console.WriteLine(" [Ignored] " + GetSimplifiedPath(filePath) + ": already indented");

      if (numIndentSpaces == 0 || numIndentSpaces == numChars)
        return ;

      Console.WriteLine(" " + GetSimplifiedPath(filePath) + ": indent " + numIndentSpaces);
      ModifiedFileCount++;
      ExtList.Add(new DirectoryInfo(filePath).Extension);
      
      if (ShouldSimulate == false) {
        string spaceString = "  ";
        string sourceString = "";
        
        int n = numIndentSpaces / spaceString.Length;
        
        for (int i = 0; i < n; i++)
          sourceString += spaceString;
        string replaceString = "";
        n = numChars / spaceString.Length;
        for (int i = 0; i < n; i++)
          replaceString += spaceString;
        for (int i = 0; i < lines.Length; i++)
          lines[i] = lines[i].Replace(sourceString, replaceString);
        File.WriteAllLines(filePath, lines);
      }
      

thoughts,
- Write combined code in single class..
- add to docu
- Disable indentation fix to two spaces.
- by default, tabs: True indent: True
- to disable use following cla syntax,

XMLs docu summary
<c> - for single line code
<code> - for multiline code
<cref> to indicate a name as code (method, property etc..)
<example> - demos an example
<exception>
<paramref> - to refer to a param
<remarks> - supplementing information


outupt example,

    // 3 is unexpected! for my project
    if (numIndentSpaces == 0 || numIndentSpaces == 3) {
      Console.Write(" [Ignored] " + GetSimplifiedPath(FileInfo.Path) + ": ");
      var color = Console.ForegroundColor;
      Console.ForegroundColor = ConsoleColor.Red;
      Console.WriteLine("indent unrecognized!");
      Console.ForegroundColor = color;
    }
    else if (numIndentSpaces == numChars)
      Console.WriteLine(" [Ignored] " + GetSimplifiedPath(FileInfo.Path) + ": already indented");

SO - How to recursively list all the files in a directory in C#?, 
[stackoverflow.com](https://stackoverflow.com/questions/929276/how-to-recursively-list-all-the-files-in-a-directory-in-c)

XML documentation comments (C# programming guide), [docs.ms](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/xmldoc)

looking at following example, while writing the app, ref, source: `general-solving\leetcode\0031_next-permutation.cs`,

    /***************************************************************************
    * Problem Name: Next Permutation
    * Problem URL : https://leetcode.com/problems/next-permutation/
    * Date        : Oct 24 2015
    * Complexity  : O(n) Time
    * Author      : Atiq Rahman
    * Status      : Accepted (beat 93%)
    * Notes       : have to test the approach with 
    *   Tested with spoj: online-problem-solving/spoj/12150_JNEXT.cs
    *   Credits: https://github.com/animeshh
    *   Further improvement: http://codeforces.com/blog/entry/3980
    *   rel: UVA - 146
    *   ref: http://blog.csdn.net/m6830098/article/details/17291259
    * meta        : tag-next-permutation
    ***************************************************************************/
