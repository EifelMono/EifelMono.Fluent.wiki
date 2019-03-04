Welcome to the EifelMono.Fluent wiki!

Write fluent code.

See project sample [EifelMono.Fluent.ConsoleTestApp](https://github.com/EifelMono/EifelMono.Fluent/tree/master/src/EifelMono.Fluent.ConsoleTestApp)

**FilePath**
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
Console.WriteLine(testFile.FullPath);
Console.WriteLine(testFile.FileName);
Console.WriteLine(testFile.FileNameWithoutExtension);
Console.WriteLine(testFile.Extension);
Console.WriteLine(testFile.DirectoryName);
Console.WriteLine(testFile.CreationTime);
Console.WriteLine(testFile.CreationTimeUtc);
Console.WriteLine(testFile.LastAccessTime);
Console.WriteLine(testFile.LastWriteTime);
```
**DirectoryPath**
```csharp
foreach (var file in testFile.Directory.GetFiles(@"**\*.txt,*.bak"))
    Console.WriteLine(file);
```
**FilePath, DirectoryPath**
```csharp
var newDir = testFile.Directory.Clone("Hello", "World").EnsureExist();
foreach (var directory in testFile.Directory.GetDirectories("**"))
    Console.WriteLine(directory);
foreach (var directory in testFile.Directory.GetDirectories(@"**\Hello\**"))
    Console.WriteLine(directory);
foreach (var directory in testFile.Directory.GetDirectories(@"**\Hello\*"))
    Console.WriteLine(directory);
testFile.Copy(newDir);
foreach (var file in testFile.Directory.GetFiles(@"**\*.txt,*.bak"))
    Console.WriteLine(file);
foreach (var file in testFile.Directory.GetFiles(@"**\Hello\**\*.txt,*.bak"))
    Console.WriteLine(file);
```
**FilePath, JsonExtension, ...**
```csharp
var jsonFile = new FilePath(testFile.Directory, "test.json")
    .DeleteIfExist();
var spezialFolders = fluent.Enum.Values<Environment.SpecialFolder>()
    .Select(f=> DirectoryPath.OS.SpecialFolderPath(f)).ToList();
jsonFile.WriteAllText(spezialFolders.ToJson());
var spezialFoldersFromFile = jsonFile.ReadAllText().FromJson<List<FilePath>>();
```

**fluent App, Lib, OS, ...**
```csharp
Console.WriteLine(fluent.OS.ToJson());
Console.WriteLine(fluent.FluentLib.ToJson());
Console.WriteLine(fluent.FluentLib.CustomAttributesAsJson());

Console.WriteLine($"fluent.App info about this app");
Console.WriteLine(fluent.App.ToJson());
Console.WriteLine(fluent.App.BuildTimeStampUtc.ToLocalTime());
Console.WriteLine(fluent.App.BuildMachineName);
```
