### How to add a new Attribute to your project, assembly

**BuildTimeStampUtcAttribute**

* Add nutget EifelMono.Fluent to your project

* Add the following snippet to the csproj

```xml
  <ItemGroup>
    <AssemblyAttribute Include="EifelMono.Fluent.Attributes.BuildTimeStampUtcAttribute">
      <_Parameter1>$([System.DateTime]::UtcNow.ToString("yyyyMMddHHmmss"))</_Parameter1>
    </AssemblyAttribute>
  </ItemGroup>
```

* Request the BuildTimeStampUTC DateTime from your assembly

```csharp
  YourAssembly?.GetCustomAttribute<BuildTimeStampUtcAttribute>()?.DateTime?? DateTime.MinValue
```

* Involved code files in EifelMono.Fluent
  * BuildTimeStampUtcAttribute.cs
  * EifelMono.csproj


