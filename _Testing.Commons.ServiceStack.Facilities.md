* [[Up to parent|_Testing.Commons.ServiceStack]]

## Changing the behavior of a test through dependencies
The single biggest advantage of _Testing.Commons.ServiceStack_ comes from the fact that one can inject functionality in your tests in a very easy way.

Just pass a test double (or substitute or mock or mock or whatever is fashionable these days) using the `.Replace()` method and we are good to go.
<br>Let's imagine we have the following service:

```csharp
public class SampleService : Service, IGet<UsingDependency>
{
    private readonly IObserver<int> _observer;

    public SampleService(IObserver<int> observer)
    {
        _observer = observer;
    }

    public object Get(UsingDependency request)
    {
        _observer.OnNext(request.I);

        return new UsingDependencyResponse();
    }
}
```

In it, an observer dependency will be injected using whichever IoC container we happen to use in our services and called with the value coming from the request.
What if we want to test that is actually happening?
```csharp
public class HostTesterBaseTester : SingleHostPerFixture
{
    // ... implement members ...

    [Test]
    public void Replacing_ADependency_BehaviorOfReplacementInvoked()
    {
        // uses NSubstitute, but any other library will do
    var substitute = Substitute.For<IObserver<int>>();
    Replacing(substitute);

    // uses ServiceStack client, but any other library will do
    using (var client = new JsonServiceClient(BaseUrl.ToString()))
    {
      client.Get(new UsingDependency {I = 42});
    }
        substitute.Received(1).OnNext(42);
    }
}
```
> * _NOTE_: this is a bit of non-sensical example. More sense can be made with more complex services when the return of an operation that crosses application boundaries is used.

## Changing the test host port
By default, test services run hosted on the TCP port **49160**.

If for whichever reason, that TCP port is already used by some other process, it can be easily changed by overriding the `TestPort` in your tests:

```csharp
public class HostTesterBaseTester : SingleHostPerFixture
{
    // ... implement members ...

    protected override ushort TestPort { get { return 49160; } }

    // test at will using the port 49160
}
```

## What is the url of my services?
For libraries in which the base URL of the services can be used, that URL can be obtained accessing the `BaseUrl` property (returns an `Uri` object).

```csharp
using (var client = new JsonServiceClient(BaseUrl.ToString()))
{
    client.Get(new UsingDependency {I = 42});
}
```

For those libraries in which only the URL of the service (or resource) matters, the `.UriFor(string)` can be used to calculate the effective URL of a service.

```csharp
string text = "something";
using (var client = new JsonServiceClient())
{
    var serviceUri = UriFor("/echo?Text=" + text);

    var response = client.Get<EchoResponse>(serviceUri.ToString());
    Assert.That(response.Echoed, Is.EqualTo(text));
}
```

If routes are either default or generated via DTO decoration the `.UriFor(requestDto)` can be used to calculate the effective URL for that service.
```csharp
// decorated DTO
[Route("/decorated/{param}")]
public class RouteDecoratedWithParams : IReturnVoid
{
    public string Param { get; set; }
}

// test
[Test]
public void UriFor_RouteDecoratedWithParamsDto_AbsoluteUri()
{
    IReturn request = new RouteDecoratedWithParams(){ Param = "asd"};
    Uri u = UriFor(request, Http.Get);
    Assert.That(u.LocalPath, Is.EqualTo("/decorated/asd"));
```