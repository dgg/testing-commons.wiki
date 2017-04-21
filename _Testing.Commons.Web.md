* [[Up to parent|_Testing.Commons]]

<blockquote><strong>NOTE</strong>:<br/>
Testing for web/related technologies has been dropped in the <i>netstandard</i> version of the library due to how different web development will be from now on.<br/>
Time to move on from <i>WebForms</i> and the provider model.
</blockquote>


## `ProfileTestProvider`. The ASP.NET Profile System
Since 2.0, ASP.NET provides a solid provider model to store user-specific information.
<br>
In reality, we can use this profile system outside web applications, but the functionality is still in the _System.Web_ namespace.

In broad strokes, the profile system serves the purpose of storing information (in the shape of property name-value pairs) related to a given user name by the means of using pluggable persistence providers.
The main usage I have given is storing information that a user in a web application can change about himself.

### Encapsulating the Information of a User
If the application being developed is some sort of web application (as opposed to a web site) there is no out-of-the box solution to create a strongly-typed representation of the information persisted for a given user name.

One simple way of overcoming this problem is create ours (or code-generate it).
<br>
For simplicity this sample will not include advanced features such as property groups or the ability to aggregate different sources into a single profile, so it only includes some properties which values are accessed/set via properties and the class itself uses (but not inherits from) `ProfileBase`:

``` csharp
public class ProfileSubject
{
    private readonly ProfileBase _profile;

    public ProfileSubject(string profileName) : this(ProfileBase.Create(profileName)) { }

    public ProfileSubject(ProfileBase profile)
    {
        _profile = profile;
    }

    internal static readonly string A_STRING = "AString";
    public string AString
    {
        get { return GetProperty<string>(A_STRING); }
        set { SetProperty(A_STRING, value); }
    }
    public virtual bool IsDirty { get { return _profile.IsDirty; } }

    public virtual void Save()
    {
        _profile.Save();
    }
    internal virtual T GetProperty<T>(string propertyName)
    {
        return (T)_profile.GetPropertyValue(propertyName);
    }
    internal virtual void SetProperty<T>(string propertyName, T value)
    {
        _profile.SetPropertyValue(propertyName, value);
    }
}
```
The usage of internal (or public) property names is geared towards facilitating testing, not at all mandatory.

### Testing concerns
What are the implications, from the testability point of view, of such a class and its consumers?
<br>
If nothing is done, that means we are going to hit the profile system whenever a property is used, which is bad news if the properties are persisted into durable storage in terms of test performance and test isolation.

If only there was a provider that could be used in tests that solved those problems.
<br>Actually there is: `Testing.Commons.Web.ProfileTestProvider`. 
<br>This provider is built 100% for the testing scenarios:
* it does not care about persistence of values (great for starting anew in each test), hence is performant
* it provides the features one need when testing: setting up values and assert expectations

#### Use `ProfileTestProvider`
The profile system is very configuration-oriented and offers little to no room to configuration at runtime.

There are several approachs on how to bring profile configuration to the testing project, but I feel the simplest I have found so far is as follows:
1. in the application (production code that actually runs the application) extract the profile section to its own external file, by pointing the `configSource=` attribute to another file (which will actually contain the profile section).
```xml
<system.web>
    <profile configSource="profile.config" />
</system.web>
```
1. in the profile section of the external file, add a provider entry to the testing provider.
<br>Obviously it does not have to be the default provider and when running the application is happily ignored, but it will ease testing as we'll see.
1. copy that external file to the testing project (the easiest way is to "Add existing as link" in Visual Studio)
1. change the app.config of the testing file to have a profile section pointing to the same external file as production code (the one added in the previous step).
<br>If you are using a database powered provider, the connection string entry must exist in the `connectionStrings` section. It does not have to be a valid connection string, but it needs to exist.
5. Use the method `ProfileTestProvider.SetAsDefault()` during the fixture setup in order to set the test provider as the default provider. For example:
```csharp
[SetUp]
public void Setup()
{
    ProfileTestProvider.SetAsDefault();
}
```
At this moment our testing project is making use of the `ProfileTestProvider` and production code has the least amount of baggage (just an extra provider). How to test?

#### Get the provider instance
In order to perform any of the extra features the provider enables, a reference to it is needed. Use this enippet within your tests to access the configured instance:
```csharp
ProfileTestProvider provider = (ProfileTestProvider)ProfileManager.Provider;
```

#### Setting up scenarios
Using one of the `.StubValues()` overloads will allow that whichever key-value pairs passed will be the ones the provider will return when the profile wrapper is exercised:
```csharp
provider.StubValues(new KeyValuePair<string, object>(ProfileSubject.A_STRING, "aString"));  
var subject = new ProfileSubject("anyName");
Assert.That(subject.AString, Is.EqualTo("aString"));
```

#### Asserting interactions
Just as we could fake which values the properties had we provide means of checking what the actual value was stored in the profile system once it has been saved:
```csharp
new ProfileSubject("anyName") { AString = aString }.Save();
ProfileTestProvider provider = (ProfileTestProvider)ProfileManager.Provider;
provider.AssertPropertyValue(
    ProfileSubject.A_STRING,
    value => Assert.That(value, Is.EqualTo(aString)));
```

## `ControlLifeCycle`. Custom Controls

Custom controls are often difficult to test. Sometimes custom logic is performed inside somehow buried protected methods that are called by the ASP.NET runtime and raise events.

One way to test that logic is create a test double that inherits the test subject and surfaces the protected methods somehow. With `ControlLifeCycle` those custom doubles can be spared.

* Use strongly typed event names to infer the name of the protected method:
```csharp
[Test]
public void Fake_Load_NoArguments_StepCalledWithNull()
{
    // ControlSpy is a custom class that allows inspection of what has been called
    var subject = new ControlSpy();

    ControlLifecycle.Fake(subject, s => s.Load += null);

    Assert.That(subject.LastStep.StepName, Is.EqualTo("OnLoad"));
    Assert.That(subject.LastStep.StepArguments, Is.EqualTo(new object[] {null}));
}
```

* Pass custom arguments to the invoked method
```csharp
[Test]
public void Fake_Load_CustomArguments_StepCalledWithCustomArguments()
{
    var subject = new ControlSpy();
    EventArgs custom = new EventArgs();
    ControlLifecycle.Fake(subject, s => s.Load += null, custom);

    Assert.That(subject.LastStep.StepName, Is.EqualTo("OnLoad"));
    Assert.That(subject.LastStep.StepArguments[0], Is.SameAs(custom));
}
```

* But what if there is no associated event that can be used to infer the name of the protected method? Use the name of the method, it is relatively "safe" as it is an override from the .NET Framework and I cannot imagine Microsoft changing the signature of one of those anytime soon ;-)
```csharp
[Test]
public void Call_BubbleEvent_CustomArguments_StepCalledWithCustomArguments()
{
    object sender = new object();
    EventArgs args = new EventArgs();

    var subject = new ControlSpy();
    ControlLifecycle.Call(subject, "OnBubbleEvent", sender, args);

    Assert.That(subject.LastStep.StepName, Is.EqualTo("OnBubbleEvent"));
    Assert.That(subject.LastStep.StepArguments[0], Is.SameAs(sender));
    Assert.That(subject.LastStep.StepArguments[1], Is.SameAs(args));
}
```

## `HttpContextBuilder`. Bringing big guns.
`HttpContext` is one of those classes that you do not want to use raw.
<br>It is extremely complex (or bloated) and most often than not, accessed via a static *getter*.

Sometimes you are lucky and developers used classes in the `System.Web.Abstrations` namespace, allowing "doubling" the classes for testing purposes using standard mocking frameworks.
<br>
But sometimes that is not even possible: thinking of those controls that use the `.Context` property directly or instances of `IHttpHandler` that take the class (not the abstraction) as an argument. 

There are workarounds for both cases, involving delegating to members that take the abstraction, but how about third party classes that were not that considered?
<br>
Wouldn't it be nice to have a way to build the mammoth in a simple elegant way?

* Have an empty, ready-to-go ´HttpContext´:
```csharp
HttpContext subject = new HttpContextBuilder().Context;`
```

* Set the static getter and reset it to back to *null*:
```csharp
[Test]
public void Set_MakesContextAvailableInsideScope()
{
    Assert.That(HttpContext.Current, Is.Null, "we are outside a web application");

    using (HttpContextReseter.Set(new HttpContextBuilder()))
    {
        Assert.That(HttpContext.Current, Is.Not.Null, "as if we were inside a limited web application");
    }

    Assert.That(HttpContext.Current, Is.Null, "outside again :-(");
}
```

* Change the properties of the <code>HttpContext</code> in a fluent manner before it is built:
```csharp
[Test]
public void Complex_Building()
{
    StringBuilder sb = new StringBuilder();
    Uri google = new Uri("http://www.google.com"),
        url = new Uri("http://dgondotnet.blogspot.com/2011/09/configure-reality.html");

    var complexContext = new HttpContextBuilder()
        .AddToSession("session", 1)
        .AddToItems(2, "item")
        .AddToApplication("application", 3)
        .OuputWrittenTo(sb)
        .Request
            .MakeSecure()
            .WithReferrer(google)
            .AddToQueryString("query", "4")
            .AddToForm("form", "5")
            .AddToHeaders("header", "6")
            .AddToCookies("cookie", "7")
            .WithUrl(url)
        .Context;

    Assert.That(complexContext.Session["session"], Is.EqualTo(1));
    Assert.That(complexContext.Items[2], Is.EqualTo("item"));
    Assert.That(complexContext.Application["application"], Is.EqualTo(3));
    Assert.That(complexContext.Request.IsSecureConnection, Is.True);
    Assert.That(complexContext.Request.Url.Scheme, Is.EqualTo("https"));
    Assert.That(complexContext.Request.UrlReferrer, Is.EqualTo(google));
    Assert.That(complexContext.Request.QueryString["query"], Is.EqualTo("4"));
    Assert.That(complexContext.Request.Form["form"], Is.EqualTo("5"));
    Assert.That(complexContext.Request.Headers["header"], Is.EqualTo("6"));
    Assert.That(complexContext.Request.Cookies["cookie"].Value, Is.EqualTo("7"));
    Assert.That(complexContext.Request.Cookies["cookie"].Value, Is.EqualTo("7"));
    Assert.That(complexContext.Request.Url, Is.EqualTo(new UriBuilder(url){Scheme = "https", Query = "query=4"}.Uri));
}
```
