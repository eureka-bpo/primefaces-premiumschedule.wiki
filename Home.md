MultiSchedule is a Primefaces component, which has all features of standard [Primefaces Schedule](https://github.com/primefaces/primefaces/blob/master/docs/13_0_0/components/schedule.md) component and some additional features of Premium FullCalendar JavaScript component, on top of which it is build on:
* [Vertical Resource View](MultiSchedule-in-Vertical-Resource-View-mode)
* [Timeline View](MultiSchedule-in-Timeline-View-mode)

**Important**: For use this features, need to add [license key](https://fullcalendar.io/license) into `web.xml`:

```xml
<context-param>
	<param-name>primefaces.SCHEDULE_LICENSE_KEY</param-name>
	<param-value>LICENSE KEY HERE</param-value>
</context-param>
```

