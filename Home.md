Welcome to the EifelMono.Fluent wiki!

Write fluent code.

See project sample EifelMono.Fluent.ConsoleTestApp

EifelMono.Fluent FilePath, DirectoryPath, ....
```csharp
// var testFile = new FilePath(@"C:\temp\src", "test.txt")
var testFile = new FilePath(@"C:\temp\src\test.txt")
    .EnsureDirectoryExist()
    .DeleteIfExist(); // if file exist
testFile.WriteLine("Line 1");
testFile.WriteLine("Line 2");
testFile.Copy("test.bak");
```

```csharp
Console.WriteLine(@"**\*.txt,*.bak");
foreach (var file in testFile.Directory.GetFiles(@"**\*.txt,*.bak"))
    Console.WriteLine(file);
```

```csharp
var newDir = testFile.Directory.Clone("Hello", "World").EnsureExist();
Console.WriteLine("**");
foreach (var directory in testFile.Directory.GetDirectories("**"))
    Console.WriteLine(directory);
Console.WriteLine(@"**\Hello\**");
foreach (var directory in testFile.Directory.GetDirectories(@"**\Hello\**"))
    Console.WriteLine(directory);
Console.WriteLine(@"**\Hello\*");
foreach (var directory in testFile.Directory.GetDirectories(@"**\Hello\*"))
    Console.WriteLine(directory);
testFile.Copy(newDir);
Console.WriteLine(@"**\*.txt,*.bak");
foreach (var file in testFile.Directory.GetFiles(@"**\*.txt,*.bak"))
    Console.WriteLine(file);

Console.WriteLine(@"**\Hello\**\*.txt,*.bak");
foreach (var file in testFile.Directory.GetFiles(@"**\Hello\**\*.txt,*.bak"))
    Console.WriteLine(file);
```

```csharp
var jsonFile = new FilePath(testFile.Directory, "test.json")
    .DeleteIfExist();

var spezialFolders = fluent.Enum.Values<Environment.SpecialFolder>()
    .Select(f=> DirectoryPath.OS.SpecialFolderPath(f)).ToList();
```

```csharp
jsonFile.WriteAllText(spezialFolders.ToJson());
var spezialFoldersFromFile = jsonFile.ReadAllText().FromJson<List<FilePath>>();
```

Console.WriteLine($"About App, Lib, OS");
```csharp
Console.WriteLine(fluent.OS.ToJson());
Console.WriteLine(fluent.FluentLib.ToJson());
Console.WriteLine(fluent.FluentLib.CustomAttributesAsJson());

Console.WriteLine($"fluent.App info about this app");
Console.WriteLine(fluent.App.ToJson());
Console.WriteLine(fluent.App.BuildTimeStampUtc.ToLocalTime());
Console.WriteLine(fluent.App.BuildMachineName);

```
