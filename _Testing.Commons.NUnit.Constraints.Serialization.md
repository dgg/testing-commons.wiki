* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

> **NOTE**:
> Serialization-related constraints have been removed in the _netstandard_ version of the library.

## Serialization constraints

In order to check that instances of types can be successfully serialized and de-serialized and that object state is maintained, the `SerializationConstraint` can be used to apply constraints to an instance that has been de-serialized from a previous serialization.

All the insfrastructure code to support the serialization and de-serialization process is hidden behind an implementation of `IRoundtripSerializer`.
<br>Common instances of that interface are provided for the following creation extensions:

```csharp
Assert.That(new Serializable { D = 3m, S = "s" },
    Must.Be.BinarySerializable<Serializable>(
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```
```csharp
Assert.That(Serializable.DataContractString("s", 3m),
    Must.Be.DataContractDeserializable<Serializable>(
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```
```csharp
Assert.That(Serializable.DataContractString("s", 3m),
    Must.Be.XmlSerializable<Serializable>(
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```
```csharp
Assert.That(Serializable.DataContractString("s", 3m),
    Must.Be.JsonSerializable<Serializable>(
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```

Extensibility can be achieved by passing your own implementation of the interface to the creation extension:

```csharp
var serializer = MockRepository.GenerateStub<IRoundtripSerializer<Serializable>>();
serializer.Stub(s => s.Deserialize()).Return(serializable);
Assert.That(serializable,
    Must.Be.Serializable(serializer, 
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```