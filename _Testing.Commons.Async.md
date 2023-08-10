* [[Up to parent|_Testing.Commons]]

## PseudoTask
> **DEPRECATED in 3.0**
> <br/>Use async tests 

Sometimes, when testing classes that make use of asynchronous APIs (returning instances of `Task<>`), we need to substitute that return promise by a real value to continue testing the system under test.
<br>
One can certainly return an instance and execute right away, but that would create some overhead related to the task execution that, in the test case, is not needed at all. 

A more straightforward way could be using `PseudoTask`, that returns a `Task<>` which value can be used straight away with no overhead at all:

``` csharp
string stuff = "echo";
var provider = Substitute.For<IProviderOfStuff>();

var subject = new AsyncConsumer(provider);
provider.LongRunningStuff().Returns(PseudoTask.Create(stuff));
```