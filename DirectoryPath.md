More doc later...

```csharp
// var testFile = new FilePath(@"C:\temp\src", "test.txt")
var testFile = new FilePath(@"C:\temp\src\test.txt")
    .EnsureDirectoryExist()
    .DeleteIfExist(); // if file exist
```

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