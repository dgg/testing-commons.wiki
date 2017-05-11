## 4.1.0.0
2017/05/11 dgg/testing-commons@29ab777b714bd4e1e2a6c5a9fbfc9a3f67417e6a

Release 4.1.0 of Testing.Commons.NUnit including:
* Upgrade `ExpectedObjects` version
* Re-include `MatchingConstraint` from netstandard library due to newly developed support

## 2.0.0.0, 4.0.0.0
2017/04/21 fe18b68d8031ebb026f3363d7cbf067f2cc4b2a3
Release 2.0.0 of Testing.Commons:

* Include netstandard1.1 library
* Remove binary, datacontract json and Json serialization artifacts from netstandard library
* Remove configuration tester helpers from netstandard library
* Remove web tester helpers from netstandard library

Release 4.0.0 of Testing.Commons.NUnit including:
* Include netstandard1.6 library
* Remove binary, datacontract json and Json serialization constraints from netstandard library
* Remove `MatchingConstraint` from netstandard library due to non-existent support from `ExpectedObjects`

## 1.5.0.0, 2.1.0.0
2015/08/26 ac184f3
<p>Release 1.5.0 of Testing.Commons including:</p>
* Added `JsonString` class and `.Jsonify()` extension method to support compact JSON strings notations.
<p>Release 2.1.0 of Testing.Commons.NUnit including:</p>
* Added `JsonEqualConstraint` constraint, `Must.Be.Json()` constraint builder and `AsJson()` extension to support assertion on compact JSON strings


* Changed documentation structure for [NUnit Constraints](https://github.com/dgg/testing-commons/wiki/_Testing.Commons.NUnit.Constraints)

## 1.4.0.0, 2.0.0.0, 2.0.0.0
2015/07/21 be7d44aa92
<p>Release 1.4.0 of Testing.Commons including:</p>
* Added `IBuilder` and `Builder` extensibility model.
<p>Release 2.0.0 of Testing.Commons.NUnit including:</p>
* Updated `ExpectedObjects` dependency to v1.2.2
* Updated `NUnit` dependency to v2.6.4
* Updated `Testing.Commons` dependency to v1.4.0.0
<p>Release 2.0.0 of Testing.Commons.ServiceStack including:</p>
* Breaking change: Changed namespace to `Testing.Commons.Service_Stack` to avoid colisions.
* Added `UriFor()` overload for generating url of route decorated (or not decorated -calculated-) request DTOs.
* Updated `NUnit` dependency to v2.6.4
<p>General changes:</p>
* Build scripts refactoring to support remote AppVeyor builds
* Update _Nuget_ to 2.8.60318.667
* Update _NUnit.Runners.lite_ to 2.6.4.20150512
* Update _Psake_ to 4.4.2

## 1.9.0.0
2014/04/15 ecd75af32e
<p>Release 1.9.0 of Testing.Commons.NUnit including:</p>
* Updated `ExpectedObjects` dependency to v1.1.1

## 1.0.0.0
2014/01/17 f1fbdc77ce
<p>Release 1.0.0 of Testing.Commons.ServiceStack including:</p>
* Compatibility with ServiceStack 3.9.71

## 1.8.0.0
2013/10/19  99358cd0ec
<p>Release 1.8.0 of Testing.Commons.NUnit including:</p>
* Compatibility with NUnit v2.6.3

## 1.7.1.0
2013/03/12  0f0ef98cbd
<p>Patch release 1.7.1 of Testing.Commons.NUnit including:</p>
* Improved reporting for `ConjunctionConstraint`

## 1.7.0.0
2013/03/12  28512bb2b4
<p>Release 1.7 of Testing.Commons.NUnit including:</p>
* Added `ConjunctionConstraint`

## 1.6.0.0
2012/10/04 a27fa05f24 
<p>Release 1.6 of Testing.Commons.NUnit including:</p>
* Updated to NUnit 2.6.2

## 1.5.0.0
2012/08/29 ac3219a824 
<p>Release 1.5 of Testing.Commons.NUnit including:</p>
* Added extended assertion capabilities on `EventArg` properties when raising an event.
* Added `Must` extensions to assert an `INotifyPropertyChanging.PropertyChanging` or `INotifyPropertyChanged.PropertyChanged` events are not raised.

## 1.4.0.0
2012/08/26 5450f4aa4a 
<p>Release 1.4 of Testing.Commons.NUnit including:</p>
* Added `DelegatingConstraint` to create composite constraints that delegate assertion and message formatting to other constraints.
* Added `Must` extensions to assert on dates.

## 1.3.0.0
2012/06/05 1fc7f09f70 
<p>Release 1.3 of Testing.Commons including:</p>
* Added `KeyValue` generator. Helps defining expectations for `ProfileTestProvider`
* Added `PseudoTask` for async behavioral testing.
* tool update: Nuget to 1.8
* tool update: NUnit using packages for version 2.6.0.12051 
* tool update: using NUnit.Runners.lite package for running tests

## 1.2.0.0
2011/12/07 88605dd286
<p>Release 1.2 of Testing.Commons.NUnit including:</p>
* `ImplementsComparableConstraint` and `ImplementsComparisonConstraint` constraint to check the contract for the implementation of `IComparable<T>` and comparison operators  

## 1.2.0.0
2011/11/15 93c3e05ac0
<p>Release 1.2 of Testing.Commons including:</p>
* `.Before()` and `.After()` date building extensions  

## 1.1.0.0
2011/10/31 563137d521
<p>Release 1.1 of Testing.Commons including:</p>
* `Serialization.IRoundtripSerializer` and common implementations
* `Serialization.IRoundtripSerializer` and common implementations  
<p>Release 1.1 of Testing.Commons.NUnit including:</p>
* `Serialization.SerializationConstraint` and creation extensions
* `Serialization.DeserializationConstraint` and creation extensions  

## 0.1.0.0
2011/10/04 437342e79c
<p>First release of Testing.Commons.NUnit including:</p>
* `ArrangingTest`
* `ConstrainedEnumerable`  

## 1.0.0.0
2011/10/02 6756740876
<p>First complete release, including:</p>
*  `ControlLifecycle` to invoke protected method in custom web controls
*  `CultureReseter` to have fine control of the culture of the thread
*  `HttpContextBuilder` and `HttpContextRester` to create and set custom context instances in `HttpContext.Current`

## 0.4.0.0
2011/09/21 3ac7ffab75
<p>Added provider to test classes that use the ASP .NET profile system:</p>
*  `ProfileTestProvider`

## 0.3.0.0
2011/09/15 bbe8c3c025
<p>Added classes to test custom configuration sections:</p>
*  `ConfigurationAssemblyAttribute`
*  `ExternalConfiguration`
*  `ExceptionMessagePart`

## 0.2.0.0
2011/09/13 9b937b5ed8
* Added `GuidBuilder`
* Added `StringGenerator`
* cleaned unused files and added executable tools

## 0.1.0.0
2011/06/30 db5a6d51a7
* Baseline version
* Added classes to extend assertions: `Must`
* Added extensions to iterate enumerables `.Iterate()`
* Added classes to create `DateTime`, `DateTimeOffset` and `TimeSpan` fluently
* Added classes to generate random bounded dates