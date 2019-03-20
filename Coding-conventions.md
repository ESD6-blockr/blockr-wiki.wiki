# Styling Rules

- We use 4 Spaces instead of Tabs.
- Max "width" of each line should be at most 120 characters. If the statement is too long to fit into 120 characters, it must be split into additional rows.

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