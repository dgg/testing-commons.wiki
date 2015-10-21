* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

## EnumerableCountConstraint

Even though _NUnit_ provides ways of asserting the number of elements of arrays and collections through `Has.Length.` and `Has.Count.`, support falls short when "pure" enumerables are asserted, such as the ones returned from LINQ queries.

For that purpose one can use `EnumerableCountConstraint`:

```csharp
IEnumerable e = new[] { 1, 2, 3 }.Where(i => i <= 2);
Assert.That(e, Must.Have.Count(Is.LessThan(3)));
```

That provides complete failing feedback:

```console
 Expected: number of elements less than 1
  But was:  2 -> < 1, 2 >
```