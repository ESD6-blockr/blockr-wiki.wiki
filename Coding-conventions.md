# Styling Rules

*NOTE: All examples follow the `C#` styling rules and do not reflect the project.*

### General rules

- We use 4 Spaces instead of Tabs.
- Max "width" of each line should be at most 120 characters. If the statement is too long to fit into 120 characters, it must be split into additional rows.

<details><summary>Example</summary>
<p>

```csharp
// Constructor parameters
public ConstructorWithLongName(
    IDependencyServiceWithLongName dependencyServiceWithLongName,
    IDependencyServiceWithLongerName dependencyServiceWithLongerName
) // Note: parenthesis needs to be aligned with curly braces
{
   ...
}
 
//Method parameters
public Task<object> HandleSomething(
    VeryLongParameterName veryLongParam,
    CancellationToken cancellationToken
) // Note: parenthesis needs to be aligned with curly braces
{
    ...
}
 
//Method call
Lock @lock = _lockUpdateService.ChangeLockedState(
    command.Lock.Id,
    _userContext.GetCurrentUsersSiteAccessor(command.SiteId).AccessorId,
    command.TenantId,
    command.OTP,
    command.LockedState
); // Note: method's closing parenthesis is in the next row and aligned
 
//Methods chaining
IEnumerable<Guid> addAccessorIds = siteAccessors
    .Where(sa => command.AddIds.Contains(sa.UserId))
    .Select(sa => sa.AccessorId)
    .ToList();
```
</p>
</details>

### Class rules
Class members are in the following order: fields, constructors, properties, methods (public -> protected -> private)

<details><summary>Example</summary>
<p>

```csharp
class Foo
{
    private readonly object _bar;
     
    public Foo(object bar)
    {
        _bar = bar;
    }
     
    public object Baz { get; set; }
     
    public void DoBaz()
    {
        DoBar();
    }
 
    private void DoBar()
    {
    }
}
```
</p>
</details>