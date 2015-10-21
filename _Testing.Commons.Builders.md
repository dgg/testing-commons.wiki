* [[Up to parent|_Testing.Commons]]

Builders are a great way to encapsulate complex object creation and setup because sometimes the objects needed in a test do not have a suitable (or expressive) interface for re-creating the cases needed in a test. There are other great ways (object mothers, properties inside a fixture, complex libraries,...) but most of the time I end up creating small (or not) builders because of their expressiveness.

One can create builders in many different ways and styles: non-fluent, fluent, property-driven, progressive,... But, in the end, a builder has some sort of finalization member that returns the instance built.

Which bring the question on location of those builders. How do I know there is a builder (written by me in the past or someone else) for a type that I need in my test? Searching usages is always an option. Naming conventions are another good one (but only if that convention is enforced via some sort of analysis). And a simple, low ceremony one is provided by _Testing.Commons_

## IBuilder<>

`Testing.Commons.Builders.IBuilder<T>` is a simple interface your builders may (or may not) implement.

It contains a single `.Build()` method that returns the type being built.

> *Note*: Implementation of `IBuilder<>` is not needed for builders usage in the discovery/extension model.
> A sample implementation of such interface can be like this:

``` csharp
internal class ArgumentExceptionBuilder : IBuilder<ArgumentException>
{
    private string _message = string.Empty;
    private Exception _inner;
    private string _paramName;

    public ArgumentExceptionBuilder With(string message)
    {
        _message = message;
        return this;
    }
    public ArgumentExceptionBuilder With(Exception inner)
    {
        _inner = inner;
        return this;
    }
    public ArgumentExceptionBuilder WithArgument(string paramName)
    {
        _paramName = paramName;
        return this;
    }
    public ArgumentException Build()
    {
        var e = new ArgumentException(_message, _paramName, _inner);
        return e;
    }
}
```

## Discovery / Extension Model

`Testing.Commons.Builders.Builder` offers a couple of extension points: `.Of` and `.For` from which extension methods can be added to name the type of objects being built by a given builder. From then on, it is up to the builder to expose an API for creation.

If we want to use the extension model:

1. Have a builder implementation. Any style of builder is supported. Thre previous implementation sample of `IBuilder<>` exemplifies one type of such builder.

1. Extend either the `ForEntryPoint`or the `OfEntryPoint` to return an instance of your builder
``` csharp
internal static class BuilderExtensions
{
    public static ArgumentExceptionBuilder ArgumentExceptions(this Builder.ForEntryPoint entry)
    {
        return new ArgumentExceptionBuilder();
    }
}
```

1. Use the builder in your tests
``` csharp
[Test, Category("Example")]
public void For_NamedArgumentsStyle()
{
    ArgumentException exception = Builder.For.ArgumentExceptions()
        .With(message: "message")
        .With(inner: new ArrayTypeMismatchException())
        .WithArgument("param")
        .Build();
}
```

### What are the benefits of `Builder`?

* _Consistency_: all builders are accessed the same way: `Builder.Of.Somethings...` or `Builder.Of.Something...`.

* _Discoverability_: all existing builders can be traced back from the usages of `OfEntryPoint` and `ForEntryPoint`.

> Additionally, if you chose to implement `IBuilder<>` in your builders, finding the implementations of the interface is a very quick way to see the catalog of already implemented builders.