The `HttpPutMethod`, is an extension of the `HttpPut` class in HttpClient 4.x, to allow calendar specific settings to be applied. Similarly, `HttpPostMethod` is an extension of the `HttpPost`, for the same reasons.

**NOTE:** If you do not intend to do use PUT and POST methods with Calendar specific functionality, then just use the general classes, i.e. use `HttpPut` or `HttpPost` instead.

These two classes in their API's are the similar, implementing method specific functionality of course.. Their constructors in general are of the form:

```java
public HttpPutMethod(URI uri, CalendarRequest calendarRequest, CalendarOutputter calendarOutputter) { ... }
```

and

```java
public HttpPostMethod(URI uri, CalendarRequest calendarRequest, CalendarOutputter calendarOutputter) { ... }
```

The two main things to note are these require a CalendarRequest object, and CalendarOutputterObjects.

 * CalendarRequest: This object represents a marshalling object representing the parameters to be used along with PUT or POST. In essence it is a simple container class.
 * CalendarOutputter: These are required to produce the String versions of the Calendar request.