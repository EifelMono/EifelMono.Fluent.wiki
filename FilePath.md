FilePath

More doc later...

```csharp
var filePath = new FilePath(DirectoryPath.OS.Temp, "Test.txt");

Assert.Equal("Test.txt", filePath.FileName);
Assert.Equal("Test", filePath.FileNameWithoutExtension);
Assert.Equal(".txt", filePath.Extension);
Assert.Equal(DirectoryPath.OS.Temp.IfEndsWithPathThenRemove(), filePath.DirectoryName);

filePath.ChangeFileName("Hallo.xxx");
filePath.ChangeExtension(".json");
filePath.ChangeFileNameWithoutExtension("Test");
filePath.RemoveExtension();
```csharp