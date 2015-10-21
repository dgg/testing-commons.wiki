* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

## ConjunctionConstraint

This base class allows composing constraints while providing specific feedback about the constraint that actually failed.

```csharp
Assert.That(4, Must.Satisfy.Conjunction(Is.GreaterThan(1), Is.GreaterThan(3)));
```

Which, when failing, provides the following output:

```console
  Expected: greater than 1 and greater than 3
    Specifically: greater than 3
  But was:  2
```