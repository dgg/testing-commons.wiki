* [[Up to parent|_Testing.Commons.ServiceStack]]

Self-hosting services is not the cheapest (fastest) operation in the world. Hence we want to do it as few times as possible.

# Inheriting from `SingleHostPerTest`
_Testing.Commons.ServiceStack_ tests that do need heavy isolation and require a new host for each test in a fixture, should inherit from `SingleHostPerTest` (at the expense of performance).

A test like this would look like this:

```csharp
[TestFixture]
public class SingleHostPerTestTester : SingleHostPerTest, IDisposable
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