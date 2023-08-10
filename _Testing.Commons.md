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

## StringGenerator
When testing, sometimes strings of a given length are needed. It is pretty easy (and performant) to generate a string of a given length by repeating a single character, just use `new string(char, count)`.
<br>
But that standard feature might not be enough in certain cases.

### Repeat a Pattern

As mentioned, repeating a pattern a number of times is not included out-of-the-box in the BCL, but using `StringGenerator.RepeatPattern(pattern, length)` makes it equally easy:

``` csharp
var subject = new StringGenerator();
Assert.That(subject.RepeatPattern("abc", 5), Is.EqualTo("abcab"));
Assert.That(subject.RepeatPattern("abc", 2), Is.EqualTo("ab"));
```

### Numeric

A special case of a pattern is a very common one: natural numbers from less than 10.
<br>
That special pattern received a named method `StringGenerator.Numeric(count)` which is equivalent to `StringGenerator.RepeatPattern("0123456789", length)`:

``` csharp
var subject = new StringGenerator();
Assert.That(subject.Numeric(3), Is.EqualTo("012"));
Assert.That(subject.Numeric(23), Is.EqualTo("01234567890123456789012"));
```

## KeyValue
> **DEPRECATED in 3.0**
> <br/>Use `System.Collections.Generic.KeyValuePair.Create()`

`System.Collection.KeyValuePair` is a useful class.
<br>
In fact, it is so useful of a concept, that was used as an input for feeding expectation into `Testing.Commons.Web.ProfileTestProvider`.

It has one small drawback: being a generic class, generic arguments need to be specified every time it is instantiated.
<br>
That leads to a lot of syntactic noise.

A lot of that noise can be removed by using a non-generic builder that takes advantage of type inference, thus removing the need to specify generic parameters:

``` csharp
var pair = KeyValue.New(1, 3m);
```