Welcome to the EifelMono.Fluent wiki!

Write fluent code.

```csharp
var src= new FilePath(@"C:\temp", "test.txt");
src.WriteLine("Hello World");
```
* search for all files below source with the extensions .cs or .txt
```csharp
foreach(var file in src.Directory().GetAllFiles(@"**\*.cs,*.txt"))
{
}
```

* Create a new directory below the src "src/Hello/World"
```csharp
var newDir= src.Directory().Clone("Hello", "World").EnsureDirectoryExist();

```