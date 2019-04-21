## WaitValue


```csharp
var v = new WaitValue<int>();
_ = Task.Run(async () =>
    {
        await Task.Delay(TimeSpan.FromMilliseconds(100));
        v.Value = 1;
    });
var result = await v.WaitValueAsync(1);
```

## WaitEnumValue