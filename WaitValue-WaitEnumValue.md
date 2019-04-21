## WaitValue


```csharp
var v = new WaitValue<int>(0);
_ = Task.Run(async () =>
{
    await Task.Delay(TimeSpan.FromMilliseconds(100));
    v.Value = 1;
});
if (await v.WaitValueAsync(1, TimeSpan.FromSeconds(1)) is var result && result)
    Debug.WriteLine("Value Changed to 1");
else
    Debug.WriteLine("TimeOut");
```

## WaitEnumValue

```csharp
var v = new WaitEnumValue<DayOfWeek>(DayOfWeek.Friday);
_ = Task.Run(async () =>
{
    await Task.Delay(TimeSpan.FromMilliseconds(100));
    v.Value = DayOfWeek.Sunday;
});
if (await v.WaitValueAsync(DayOfWeek.Sunday, TimeSpan.FromSeconds(1)) is var result && result)
    Debug.WriteLine("Value Changed to DayOfWeek.Sunday");
else
    Debug.WriteLine("TimeOut");
v.Next();
if (v== DayOfWeek.Monday)
    Debug.WriteLine("Next is Ok");
else
    Debug.WriteLine("Next error!");
v.Previous();
if (v == DayOfWeek.Sunday)
    Debug.WriteLine("Previous is Ok");
else
    Debug.WriteLine("Previous error!");
v.Last();
if (v == DayOfWeek.Saturday)
    Debug.WriteLine("Last is Ok");
else
    Debug.WriteLine("Last error!");
v.First();
if (v == DayOfWeek.Sunday)
    Debug.WriteLine("First is Ok");
else
    Debug.WriteLine("First error!");
```csharp
;
```