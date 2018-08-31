# Getting Started with CalDAV4j

CalDAV4j is client library which provides a high level API for implementing the following RFC specs:

 * CalDAV spec and updates. ([RFC 4791](https://tools.ietf.org/html/rfc4791), [RFC 7809](https://tools.ietf.org/html/rfc7809))
 * CalDAV Scheduling specs. (Work in Progress, [RFC 6638](https://tools.ietf.org/html/rfc6638))

We do this, by leveraging the [iCal4j](https://ical4j.github.io/about/), [Apache Jackrabbit-WebDAV](https://jackrabbit.apache.org/jcr/components/jackrabbit-webdav-library.html) and [Apache HttpComponents Client](https://hc.apache.org/httpcomponents-client-ga/index.html) projects.

On a high level the simplest way to use this library is through the CalDAVCollection class. Here's a quick overview on how to use it:

From version 1.0.0, we can expect these to work.

```java
// Path to CalDAV Calendar
String uri = "http://path/to/my/caldav/server.php/calendar";

// Instiate variables
CalDAVCollection collection = new CalDAVCollection(uri);
HttpClient httpclient = HttpClients.createDefault();

// If you want some other server specific settings, then you'll need to do some extra code with HttpClient.
// You can find further examples here: https://hc.apache.org/httpcomponents-client-ga/examples.html

// Adding a calendar
Calendar cal = ...
collection.add(httpclient, cal);

// Deleting a resources
String path_del = uri + "/" + ICalendarUtils.getUIDValue(cal) + ".ics"
collection.delete(httpclient, path_del)
```

There are more complex API's available in CalDAVCollection and the library which will allow you to interact with the CalDAV Server.