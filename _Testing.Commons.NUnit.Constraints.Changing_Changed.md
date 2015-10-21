* [[Up to parent|_Testing.Commons.NUnit.Constraints]]

## PropertyChangingConstraint and PropertyChangedConstraint

Interfaces `INotifyPropertyChanged` and `INotifyPropertyChanging` are important for certain popular frameworks.
<br>
And asserting on events and their properties usually leads to obscure tests.

`PropertyChangingConstraint` and `PropertyChangedConstraint` allow easy assertion of the events and their arguments raised when properties are set in an easy to read manner:

```csharp
var raising = new RaisingSubject();
            
Assert.That(() => raising.I = 3, Must.Raise.PropertyChanged(raising, r => r.I));
Assert.That(() => raising.I = 3, Must.Raise.PropertyChanging(raising, Is.Not.Empty));
```

And of course give detailed feedback when assertions fail:

```console
Expected: raise event 'PropertyChanged' and property PropertyName equal to "I"
  But was:  event 'PropertyChanged' not raised
Expected: raise event 'PropertyChanging' and property PropertyName equal to "I"
  But was:  "wrongValue"
```

Likewise, it can be asserted that an event was not raised:

```csharp
Assert.That(() => notRaising.I = 3, Must.Not.Raise.PropertyChanged(notRaising));
```