FilePath

More doc later...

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

```csharp
testFile.ChangeFileName("Hallo.xxx");
testFile.ChangeExtension(".json");
testFile.ChangeFileNameWithoutExtension("Test");
testFile.RemoveExtension();
```
