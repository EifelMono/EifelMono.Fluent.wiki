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

```csharp
foreach (var name in fluent.Enum.Names<Environment.SpecialFolder>())
{
  var value = fluent.Enum.TryParse<Environment.SpecialFolder>(name);
  WriteLine($"{name}{" ".Repeat(2)} => [{value}\\{(int)value}]{Environment.NewLine}  {DirectoryPath.OS.SpecialFolderPath(value)}");
}
```