* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

## `ConstrainedEnumerable`

Allows applying a different constraint to each member of a enumerable.

It is very usual to assert on collections of objects.
<br>
In many cases "manually" iterating on the items makes the test less legible. It is just "noise" added to the test when one could communicate in a simple way "this element has these properties and these other element has some other properties".

The `ConstrainedEnumerable` constraint enables composing constraints that are applied to each of the elements of an enumerable.

The number of elements of the object being asserted needs to be equal to the number of custom constraints passed, otherwise a descriptive error message will let the developer know that there was a mismatch.

The constraint can be used simply by newing it up and passing it as an argument to the `Assert.That()` method or a more fluent construct can be used:

```csharp
[Test]
public void CanBeCreatedWithExtension()
{
    Assert.That(new[] { 1, 2 }, new ConstrainedEnumerable(Is.EqualTo(1), Is.LessThan(3)));
    Assert.That(new[] {1, 2}, Must.Be.Constrained(Is.EqualTo(1), Is.LessThan(3)));
}
```

In a any case, the first constraint passed will be applied to the first element of the enumerable, the second constraint to the second element and so on and so forth.
<br>
If any constraint is not satisfied, the feedback of the failure includes the index of the offending item as well as the values that made the assertion fail.
```console
Element # 1 from < 1, 2 > failed to satisfy constraint.
Expected: less than -3
But was:  2
```

