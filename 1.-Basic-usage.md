To use the Xalendar component, you'll need to add the following namespace to the top of your XAML views.

```xml
xmlns:xal="http://xalendar.com/schemas/xaml"
```

To use the component in your XAML, define an instance of the following markup.

```xml
<xal:CalendarView />
```

In the context of a XAML `ContentPage` definition, the code will look like this.

```xml
<ContentPage
    Title="Your Page"
    x:Class=“YourNamespace.YourPage"
    xmlns="http://xamarin.com/schemas/2014/forms"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:xal="http://xalendar.com/schemas/xaml">
    <ContentPage.Content>
        <xal:CalendarView />
    </ContentPage.Content>
</ContentPage>
```

With this code above, we already see the calendar in action!