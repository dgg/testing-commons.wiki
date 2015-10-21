* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

## DelegatingConstraint

This base class allows composing constraints that delegate matching and message formatting to other instances of Constraint. For example,in order to create a custom constraint that checks that the actual string contains more than 4 characters and that it starts with an uppercase character:

```csharp
class LongerThanFourCharactersWithStartingCapital : DelegatingConstraint
{
    public LongerThanFourCharactersWithStartingCapital()
    {
        // we have to resolve the constraint as we are using the fluent builder
        Delegate = ((IResolveConstraint)Has.Length.GreaterThan(4)).Resolve();
    }
    protected override bool matches(string current)
    {
        // check length first
        bool result = Delegate.Matches(current);
        if (result)
        {
            // if long enough, check uppercase of first character
            Delegate = new UppercaseConstraint();
            result = Delegate.Matches(current[0]);
        }
        return result;
    }
}
```