* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

> **NOTE**:
> Deserialization-related constraints have been removed in the _netstandard_ version of the library.

## Deserialization constraints

In order to control the input for the deserialization process `DeserializationConstraint` can be used to apply constraints to an instance that has been de-serialized from the given serialization representation.

All the infrastructure code to support de-serialization process is hidden behind an implementation of `IDeserializer`.
<br>Common instances of that interface are provided for the following creation extensions:

```csharp
Assert.That(Serializable.XmlString("s", 3m),
            Must.Be.XmlDeserializable<Serializable>(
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
Assert.That(Serializable.JsonString("s", 3m),
    Must.Be.JsonDeserializable<Serializable>(
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```
Extensibility can be achieved by passing your own implementation of the interface to the creation extension:

```csharp
var deserialized = new Serializable { D = 3m, S = "s" };

var deserializer = MockRepository.GenerateStub<IDeserializer>();
deserializer.Stub(s => s.Deserialize<Serializable>(serializationRepresentation)).Return(deserialized);
Assert.That(serializationRepresentation,
    Must.Be.Deserializable<Serializable>(deserializer, 
        Has.Property("S").EqualTo("s")
        .And.Property("D").EqualTo(3m)));
```