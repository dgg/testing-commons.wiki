* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

## JsonEqualConstraint

Sometimes, in our tests, we need to write JSON strings, such as `{"prop": "value"}`.

Unfortunately for us C# developers, the double quote needs to be escaped in order for the string to be a valid C# string.
<br>
That creates a lot of noise in our tests.
<br>
Wouldn't it be nice not having to escape all those quotes?

Compact JSON notation uses single quotes (perfectly embeddable in C# strings without escaping) so instead of writing `"{\"property\"=\"value\"}"` we can write `"{'property'='value'}"`.

### Asserting compact JSON

In order not having to wrote those escape sequences, `JsonEqualConstraint` can be used to assert string equality when the expected string comes encoded as compact JSON.

'JsonEqualConstraint' instances can be used for the assertion:

```csharp
Assert.That(someProperJson, new JsonEqualConstraint("{'prop'='value'}"));
```

It can also be used via the Json extension:

```csharp
Assert.That(someProperJson, Must.Be.Json("{'prop'='value'}"));
```

### Modifying `.Equal()`

Another way to assert compact JSON would be using a normal `EqualConstraint` with the `.AsJson()` extension method.

```csharp
Assert.That(somePropertJson, Is.EqualTo("{'prop'='value'}").AsJson());
```