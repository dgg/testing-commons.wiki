* [[Up to parent|_Testing.Commons.ServiceStack]]

## Bootstrapping an `AppHost`
A pillar of _ServiceStack_ services is that almost everything (configuration-wise) is done to what is called an "App Host", a single class per application that determines how the service hosted by it should behave.

When testing services with _Testing.Commons.ServiceStack_, an instance of the application is self-hosted in the test.
<br>It is, then, of the uttermost importance that services behave the same way when hosted in the real host and in the testing host.

A simple way of doing it is have some sort of bootstrapper object that handles the initialization to be made to the App Host independently of where the application is hosted.

The "real" host would look something like this:

```csharp
public class ApplicationsAppHost : AppHostBase
{
    private readonly AppHostBootstrapper _bootstrapper;

    public ApplicationsAppHost() : base(HostInfo.ServiceName, HostInfo.AssembliesWithServices)
    {
        _bootstrapper =  new AppHostBootstrapper();
    }

    public override void Configure(Container container)
    {
        _bootstrapper.Bootstrap(this);
    }

    public override void Dispose()
    {
        base.Dispose();
        _bootstrapper.Dispose();
    }
}
```

And the same configuration will be made to the hosted App Host by overriding the void Boootstrap(IAppHost arg) method in your tests:
```csharp
// ... inside a test

private IAppHostBootstrapper _bootstrapper;
protected override void Boootstrap(IAppHost arg)
{
    _bootstrapper = new AppHostBootstrapper();
    _bootstrapper.Bootstrap(arg);
}

// ... test functionality
```

Configuration is centralized inside an implementation `IAppHostBootstrapper` that might look like:
```csharp
public interface IAppHostBootstrapper : IDisposable
{
    void Bootstrap<T>(T host) where T : IAppHost;
}
```
... or by an `Action<IAppHost>` if we prefer use an even more abstract construct.