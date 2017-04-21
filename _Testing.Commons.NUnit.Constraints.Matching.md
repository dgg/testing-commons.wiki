* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

> **NOTE**:
>`MatchingConstraint` has been removed in the _netstandard_ version of the library due to _ExpectedObjects_ not supporting other than _net_ runtimes.

## MatchingConstraint

Complex objects can be problematic to assert. Some of the problems include: huge arranage section, complex building logic, repetition of production logic or even imposibility of recreating object.
<br>
One can use NUnit feature of passing a custom implementation of `IEqualityComparer` but the feedback when failing is not great.

`MatchingConstraint` allows matching actual objects against an expected objects of a different type but with the shame shape and values, for example an anonymous object.

```csharp
[Test]
public void Matches_WithCollectionMemberWithSameShapeAndValues_True()
{
    var complex = new CustomerWithCollection
    {
        Name = "name",
        PhoneNumber = "number",
        Addresses = new[]
        {
            new Address { AddressLineOne = "1_1", AddressLineTwo = "1_2", City = "city_1", State = "state_1", Zipcode = "zip_1"},
            new Address { AddressLineOne = "2_1", AddressLineTwo = "2_2", City = "city_2", State = "state_2", Zipcode = "zip_2"}
        }
    };

    var expected = new
    {
        Name = "name",
        Addresses = new object[]
        {
            new { State = "state_1"},
            new { Zipcode = "zip_2"}
        }
    };

    var subject = new MatchingConstraint(expected);
    Assert.That(subject.Matches(complex), Is.True);


    // equivalent to
    Assert.That(subject, Must.Match.Expected(expected));
}
```

Only those values in the expected object will be matched, ignoring the rest, which give the test writer a change to write specific tests obviating those values that are not important to the test and all this giving away meaningful information when expectations are not met (including offending properties and elements).

```console
CustomerWithCollection.Addresses[1].Zipcode
  Expected: "notSameValue"
  But was:  "zip_2"
```