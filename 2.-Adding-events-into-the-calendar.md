In the Xalendar, we can add events into the calendar and see some indicator view that represents it. To do this, add a list of events in the `Events` property of the component. This property receives a list of the `ICalendarViewEvent` interface. This interface you will need to implement in your application. `ICalendarViewEvent` is a Xalendar interface.

```cs
using Xalendar.Api.Interfaces;

namespace YourNamespace
{
    public class YourEvent : ICalendarViewEvent
    {
        public object Id { get; }
        public string Name { get; }
        public DateTime StartDateTime { get; }
        public DateTime EndDateTime { get; }
        public bool IsAllDay { get; }
    }
}
```

The `Id` attribute is an object because Xalendar doesn't know you work with integers, longs, strings, or something else.

After this, in your view model, you can create an instance of the list of this type of object.

```cs
using System;
using System.Collections.ObjectModel;

namespace YourNamespace
{
    public class YourViewModel
    {
        public ObservableCollection<YourEvent> MyEvents { get; }

        public YourViewModel()
        {
            var yourEvent = new YourEvent(1, $"Event 1", DateTime.Today, DateTime.Today, false);

            MyEvents = new ObservableCollection<YourEvent>();
            MyEvents.Add(yourEvent);
        }
    }
}
```

In the XAML, you can do a data binding to show events in the calendar.

```xml
<xal:CalendarView Events="{Binding MyEvents}" />
```

Now we can see the events on the calendar!