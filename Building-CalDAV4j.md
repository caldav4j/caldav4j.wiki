# Building CalDAV4j

## For versions >= 1.0.x

 Requirements:
   - Java JDK 1.8
   - [Apache Maven 3.x](https://maven.apache.org/)
   - [Get the Source code.](https://github.com/caldav4j/caldav4j/)

## For versions <= 0.9.x

 Requirements:
   - Java JDK 1.6+
   - [Apache Maven 3.x](https://maven.apache.org/)
   - [Get the Source code.](https://github.com/caldav4j/caldav4j/)

### Building without Tests

In the source folder, run:

```
mvn -DskipTests package
```

which will build a `caldav4j-x.x.x.jar` in the target folder.

To install to the local maven repository, you can do:

```
mvn -DskipTests install
```

### Building with Tests

For now Caldav4j uses a online caldav server for testing, so you can run your test easily.

This section can normally be ignored, unless you are developing or want to verify that the library works.

To test against you favorite CalDAV Server implementation, follow the steps:

  1. Download and Install a caldav server (Bedework, Baikal, DAViCAL, SoGo, ..)

     * [Bedework](http://www.bedework.org)
     * [Baikal](http://sabre.io/baikal/)
     * [DAViCal](https://www.davical.org/)
     * [sogo](https://sogo.nu/)
  2. Create a Test User, with any credentials
  3. Build with the following command:
  ```
  mvn package -Dcaldav4jUri='https//user:password@path.to/my/user/collections/'
  ```
  Note: Remember to replace the `user`, `password`, and the rest of the path pointing to your caldav server.

The so-called unit tests are really functional tests, which require a CalDAV Compliant server to test against.

Making CalDAV4j run and be tested against ANY CalDAV compliant server is a priority for the project.