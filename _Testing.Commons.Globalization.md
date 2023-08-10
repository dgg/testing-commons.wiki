* [[Up to parent|_Testing.Commons]]

## CultureReseter
> **DEPRECATED in 3.0**
> <br/>Use test library capabilities. Eg. `NUnit.Framework.SetCultureAttribute`

Some unit testing frameworks provide the ability to change the culture in which certain tests run, but sometimes one needs certain portions of a single test to run under different cultures, or just have finer control on `Thread.CurrentCulture` or `Thread.CurrentUICulture`.
<br>
And of course "cleaning one's mess" after finishing the test is a must.

Setting both `Thread.CurrentCulture` and `Thread.CurrentUICulture` in one test and resetting them to their previous values:
``` csharp
[Test]
public void Set_BothChange_ResetToPreviousValues()
{
    CultureInfo culture = Thread.CurrentThread.CurrentCulture;
    CultureInfo uICulture = Thread.CurrentThread.CurrentUICulture;

    // valid test point if code does not run in Maldives
    using (CultureReseter.Set(CultureInfo.GetCultureInfo("dv-MV"), CultureInfo.GetCultureInfo("dv")))
    {
        Assert.That(Thread.CurrentThread.CurrentCulture, Is.Not.EqualTo(culture));
        Assert.That(Thread.CurrentThread.CurrentUICulture, Is.Not.EqualTo(uICulture));
    }
    Assert.That(Thread.CurrentThread.CurrentCulture, Is.EqualTo(culture));
    Assert.That(Thread.CurrentThread.CurrentUICulture, Is.EqualTo(uICulture));
}
```