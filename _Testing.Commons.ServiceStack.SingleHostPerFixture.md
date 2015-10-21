* [[Up to parent|_Testing.Commons.ServiceStack]]

Self-hosting services is not the cheapest (fastest) operation in the world. Hence we want to do it as few times as possible.

## Inheriting from `SingleHostPerFixture`
_Testing.Commons.ServiceStack_ tests that do not need heavy isolation and prefer reusing the host for all tests in a fixture, should inherit from `SingleHostPerTest`.

A test like this would look like this:

```csharp
[TestFixture]
public class SingleHostPerFixtureTester : SingleHostPerFixture, IDisposable
{
    protected override string ServiceName { get { return shared_name_of_the_service; } }

    protected override IEnumerable<Assembly> AssembliesWithServices { get { return share_service_containers; } }

    protected override void Boootstrap(IAppHost arg)
    {
        // invoke the shared application bootstrapping logic
    }

    protected override void OnHostDispose(bool disposing)
    {
        // optionally, do some cleanup after the host is disposed
    }

    [Test]
    public void ATest()
  {
    // invoke services through HTTP
  }
}
```