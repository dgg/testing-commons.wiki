* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

> **NOTE**:
> Serialization / deserialization support for binary, Json Contract, Json flavors have been **DEPRECATED in 3.0**

> Some serialization-related constraints have been removed in the _netstandard_ version of the library.

## Serialization constraints

In order to check that instances of types can be successfully serialized and de-serialized and that object state is maintained, the `SerializationConstraint` can be used to apply constraints to an instance that has been de-serialized from a previous serialization.

All the insfrastructure code to support the serialization and de-serialization process is hidden behind an implementation of `IRoundtripSerializer`.
<br>Common instances of that interface are provided for the following creation extensions:

```csharp
Assert.That(Serializable.DataContractString("s", 3m),
    Iz.DataContractDeserializable<Serializable>(
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```
```csharp
Assert.That(Serializable.DataContractString("s", 3m),
    Iz.XmlSerializable<Serializable>(
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```


Extensibility can be achieved by passing your own implementation of the interface to the creation extension:

```csharp
var serializer = MockRepository.GenerateStub<IRoundtripSerializer<Serializable>>();
serializer.Stub(s => s.Deserialize()).Return(serializable);
Assert.That(serializable,
    Iz.Serializable(serializer, 
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```