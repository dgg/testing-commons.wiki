* [[Up to parent|_Testing.Commons]]

The BCL offers some structures to deal with the concept of time.

Despite of their glitches (minor or major) they are widely used, but the API to create their instances is not very intuitive. When testing, sometimes dates are hardcoded within the test code and it would be preferable to include a more expressive way to create those instances.

## Dates
Instances of `DateTime` without the time part can be created using a set of extensions methods like:

``` csharp
DateTime date = 2.January(2000);
```

## Times
If a time of the day is needed, the methods can be chained:

``` csharp
DateTime withSeconds = 11.March(1977).At(12, 30, 45);
DateTime withMinutes = 11.March(1977).At(12, 30);
DateTime withHours = 11.March(1977).At(12);
```

And there are times of the day as important as to deserve their own name:

``` csharp
DateTime midday = 28.August(2006).At(t => t.Noon);
DateTime midnight = 30.September(2008).At(t => t.MidNight);
```

## Offsets
Instances of `DateTimeOffset` can be created by chaining yet another method:

``` csharp
DateTimeOffset utcPlusTwo = 11.March(1977).At(15, 30, 45).In(TimeSpan.FromHours(2)));
DateTimeOffset utc = 11.March(1977).At(13, 30, 45).InUtc())
```

## Intervals
Instances of `TimeSpan` can be created using a set of extension methods:

``` csharp
TimeSpan weeks = 2.Weeks();
TimeSpan days = 3.Days();
TimeSpan hours = 4.Hours();
TimeSpan minutes = 5.Minutes();
TimeSpan seconds = 6.Seconds();
```

For more complex intervals, methods can be chained:

``` csharp
TimeSpan allUnits = 5.Days().Hours(4).Minutes(3).Seconds(2).Milliseconds(1);
```

Intervals can be used to "move time" from a given instant:
``` csharp
DateTimeOffset now;
DateTimeOffset tenMinutesAgo = 10.Minutes().Before(now);
DateTimeOffset inTwoHours = 2.Hours().After(now);
```

## Date generation
Sometimes, hard-coding the date is not event necessary, but we have to narrow down the date or dates to be created. For that purpose the `Generate` class is used:
``` csharp
DateTime one = Generate.Between(11.March(1977)).And(27.August(2011)).Single();
IEnumerable<DateTime> infinite = Generate.Between(11.March(1977)).And(27.August(2011)).Stream();
IEnumerable<DateTime> tenDates = Generate.Between(11.March(1977)).And(27.August(2011)).Stream(10);
```