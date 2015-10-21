[ServiceStack](https://github.com/ServiceStack/ServiceStack/wiki) is a great library that allows the creation of performant HTTP-accessible services in an simple manner.

There are several ways one can test _ServiceStack_ services:

## Test the Service in isolation
Services are simply methods of a class that inherits from `Service`.
<br>Therefore, whatever their functionality is, it can be tested by invoking those methods in a test harness.

However, there is so much more to a service than just the implementation: authentication, validation, result formatting, HTTP concerns,... are orthogonal to (and should be factored away from) the implementation of the service *in question*. 
<br>
Of course, those orthogonal can (and should) be thoroughly tested in isolation.

But from a *__feature__* (or scenario) perspective, they are not enough, since the other concerns modulate the experience of a client of those service receives.

## Hardcore integration testing
Services can be hosted and exercised using an HTTP client, and their results asserted.
<br>No one will say is not a better practice.

However, as simple-old integration tests, certain scenarios might be difficult or impossible to test, because injecting behaviors to the test is only achieved only by changing the request values.
<br>
If the scenario to test does not rely on the input, but in the behavior of a certain dependency you are out of luck.

## A healthy middle-ground
Would it be possible to test scenarios in an end-to-end fashion but being able to affect the outcome of the test by injecting behaviors in a simple manner?
<br>Yes. And here is where _Testing.Commons.ServiceStack_ will help enormously.

The application that contains the tests will be hosted while the tests are running and behaviors can be easily injected in the test host.

*All* you need to do then is call the hosted services using your HTTP client of choice and examine the responses. <br>
The only requirement is that you are using _NUnit_ as your testing framework and that your tests inherit from a base class.

* ## [[Bootstrapping an App Host|ServiceStack/_Testing.Commons.ServiceStack.Bootstrapping]]

* ## [[SingleHostPerFixture|_Testing.Commons.ServiceStack.SingleHostPerFixture]]

* ## [[SingleHostPerTest|_Testing.Commons.ServiceStack.SingleHostPerTest]]

* ## [[Test facilities|ServiceStack/_Testing.Commons.ServiceStack.Facilities]]