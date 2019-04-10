*NOTE: All examples are written in `C#` and do not reflect the styling rules of any project.*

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
- Class members are in the following order: fields, constructors, properties, methods (public -> protected -> private)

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

- General purpose or real generic class which is the basis for other classes should be an abstract class.
- Classes should be as small as possible following the SOLID principles. This is applicable to interfaces and methods as well.

### If/ Else statements

- if blocks always start and end with curly brackets (one-liners too).
- Nested if statements are forbidden. To circumvent the issue, use another method or early return from the method (if possible).
> By doing this, we have one less level of nested statement. This coding style is good especially when you have long if statement (imagine you need to scroll to the very bottom to know there is an else statement, not cool).
You can further reduce the nesting if, by inverting the conditions & return early

[Avoid Else, Return Early by Tim Oxley](http://blog.timoxley.com/post/47041269194/avoid-else-return-early)

[StackOverflow discussion on if/else coding style](https://softwareengineering.stackexchange.com/questions/18454/should-i-return-from-a-function-early-or-use-an-if-statement)

<details><summary>Example</summary>
<p>

```csharp
// Must be avoided
if (<condition>)
{
    if (<condition2>)
    {
        DoSomething(); 
    }
}
 
// Instead use additional method
if (<condition>)
{
    CheckAndDoSomething();
}
```
</p></details>

- Nested ternary statements are not forbidden, but rare and used only in specific situations (e.g.  LINQ Expression/ Streams).
- ELSE block should be avoided whenever possible, use logic inversion or early return instead.

<details><summary>Example</summary>
<p>

```csharp
// Should be avoided
if (<condition>)
{
    DoSomething();
}
else
{
    DoSomethingElse();
}
 
// Instead use early return
if (<condition>)
{
    DoSomething();
    return;
}
DoSomethingElse();
```
</p></summary>

### Unit Tests

- Both success and failed/exception cases must be tested.
- All method's execution paths must be covered and tested.
- Each unit test consists of three elements: Arrange, Act and Assert.
- Unit test names are composed of {Method name}_{condition}

<details><summary>Example</summary>
<p>

```csharp
[Test]
public void Return_true_should_return_true()
{
   // 1. Arrange
   // 2. Act
   // 3. Assert
}
```
</p></details>