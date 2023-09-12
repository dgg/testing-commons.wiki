## Arrange-Act-Assert
Or triple-A is a common pattern used when testing.
<br>
Each test has three different phases in which very different tasks are performed:

1. during the *arrange* phase, the _system-under-test_ (SUT) is initialized (as well as its dependencies, ig any) and all the supporting actors and pre-conditions that make the test up are created and configured
1. during the *act* phase, the SUT is exercised
1. during the *assert* phase all post-conditions are verified

It is very common to encapsulate some of the set up of the SUT to be re-used for the tests in the fixture.
<br>
`ArrangingTest` serves as a base class for such tests which follow that pattern by forcing the implementation of a method that initializes the SUT to be used for each one of the tests.
``` csharp
public class UsefulWhenDealingWithSubjectsWithMockableDependencies : ArrangingTest<ISubjectWithDependencies>
{
    // dependencies go into fields for test to access them
    private IDependencyOne _one;
    private IDependencyTwo _two;

    protected override ISubjectWithDependencies initSubject()
    {
        // dependencies are initialized inside the arrange method
        _one = MockRepository.GenerateStub<IDependencyOne>();
        _two = MockRepository.GenerateStub<IDependencyTwo>();
        return new SubjectWithDependencies(_one, _two);
    }

    [Test]
    public void DoSomethingWithOne_InvokesDependencyOne()
    {
        // Act
        Subject.DoSomethingWithOne();
        // Assert
        _one.AssertWasCalled(o => o.DoSomething());
    }

    [Test]
    public void DoSomethingWithOne_InvokesDependencyTwo()
    {
        // Act
        // "Subject" is already initialized and reset
        Subject.DoSomethingWithTwo();
        // Assert
        _two.AssertWasCalled(o => o.DoSomethingElse());
    }
}
```

## Asserting Dates
A set of `Must` extensions has been provided in order to have nicer syntax when asserting instances of `DateTime`:
```csharp
Assert.That(Tomorrow, Iz.After(Today));
Assert.That(Yesterday, Iz.Before(Today));
Assert.That(Tomorrow, Iz.OnOrAfter(Today));
Assert.That(Yesterday, Iz.OnOrBefore(Today));
```

Besides, there is a concept of "closeness" between two `DateTime` instances, which is a variable span of time defaulted to 20 milliseconds, but configurable in the assertion:
```csharp
Assert.That(Today, Iz.CloseTo(nearbyPastTime));
Assert.That(Today, Iz.CloseTo(nearbyFutureTime));
Assert.That(Today, Iz.CloseTo(nearbyPastTime, ms: 35));
Assert.That(Today, Iz.CloseTo(nearbyFutureTime, within: 35.Milliseconds()));
```

On top of that, specific properies of the `DateTime` instance can be asserted:
```csharp
Assert.That(11.March(1977), Haz.Year(1977));
Assert.That(11.March(1977), Haz.Month(3));
Assert.That(11.March(1977), Haz.Day(11));
Assert.That(11.March(1977), Haz.Hour(0));
Assert.That(11.March(1977), Haz.Minute(0));
Assert.That(11.March(1977), Haz.Second(0));
Assert.That(11.March(1977), Haz.Millisecond(0));
```

To finish off, all of those assertion shortcuts have their counterpart as negative assertions:
```csharp
Assert.That(Yesterday, Is.Not.After(Today));
Assert.That(Today, Is.Not.CloseTo(nearbyFutureTime));
Assert.That(11.March(1977), Has.No.Year(1978));
```

## [[Constraints|_Testing.Commons.NUnit.Constraints]]

One of the benefits of using _NUnit_ is that provides a very flexible constraint model to create custom assertions.

The objective of such assertions is improve both readability of tests as well as provide detailed and focused feedback when a test fails, which, although often overlooked, is one of the principal features of well-written tests.