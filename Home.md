Welcome to the EifelMono.Fluent wiki!

Write fluent code.

```csharp
var src= new FilePath(@"C:\temp", "test.txt");
src.WriteLine("Hello World");
```

```csharp
foreach(var file in src.Directory().GetAllFiles(@"**\*.cs,*.txt"))
{
}
```