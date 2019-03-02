## Add nutget EifelMono.Fluent to your project

## Add the following snippet to the csproj

```xml
  <ItemGroup>
    <AssemblyAttribute Include="EifelMono.Fluent.Classes.BuildTimeStampUtcAttribute">
      <_Parameter1>$([System.DateTime]::UtcNow.ToString("yyyyMMddHHmmss"))</_Parameter1>
    </AssemblyAttribute>
  </ItemGroup>
```xml

## Request the BuildTimeStampUTC from your Assembly

```csharp
  YourAssembly?.GetCustomAttribute<BuildTimeStampUtcAttribute>()?.DateTime?? DateTime.MinValue
```xml