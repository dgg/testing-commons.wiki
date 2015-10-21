* ## [[Builders|_Testing.Commons.Builders]]

* ## [[Async|_Testing.Commons.Async]]

* ## [[Time|_Testing.Commons.Time]]

* ## [[Serialization|_Testing.Commons.Serialization]]

* ## [[Globalization|_Testing.Commons.Globalization]]

* ## [[Configuration|_Testing.Commons.Configuration]]

* ## [[Web|_Testing.Commons.Web]]


## GuidBuilder
Not that one should be afraid of running out of GUIDs (I am, by the way); but, when testing, control over the values of the different players is needed.

Fact is there are not so many things over which less control is had than pseudo-random values, such as GUIDs.
<br>
The always handy `new Guid(string)` can be used but a valid GUID representation is still needed.
<br>
We can use a tool that generates those for us, but isn't that a waste in itself?

Besides, there are not a lot of unique values we need for a given test scenario, so why bother with uniqueness?
<br>
After all, GUIDs are not more than a collection of hexadecimal figures (from zero to fifteen).

Use `GuidBuilder.Build()` to generate those controlled-GUIDs in which all figures are the same:

### From characters
We can use a char representing any hexadecimal figure: `'0'` to `'9'` or from `'a'` to `'f'`.
<br>
Casing is not important.

``` csharp
Assert.That(GuidBuilder.Build('7'), Is.EqualTo(new Guid("77777777-7777-7777-7777-777777777777")));
Assert.That(GuidBuilder.Build('a'), Is.EqualTo(new Guid("aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa")));
Assert.That(GuidBuilder.Build('B'), Is.EqualTo(new Guid("bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb")));
```

### From numbers

We can use a byte representing any hexadecimal figure: `0` to `15`.
<br>
Hexadecimal constants (`0x0` to `0xf`) are also valid.

``` csharp
Assert.That(GuidBuilder.Build(1), Is.EqualTo(new Guid("11111111-1111-1111-1111-111111111111")));
Assert.That(GuidBuilder.Build(11), Is.EqualTo(new Guid("bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb")));
Assert.That(GuidBuilder.Build(0x3), Is.EqualTo(new Guid("33333333-3333-3333-3333-333333333333")));
Assert.That(GuidBuilder.Build(0xd), Is.EqualTo(new Guid("dddddddd-dddd-dddd-dddd-dddddddddddd")));
```