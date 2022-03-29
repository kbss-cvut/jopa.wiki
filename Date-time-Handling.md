Date/time handling has been completely reworked in __0.18.0__ and is now based on the Java 8 date/time API.

The following sections sum up the handling of temporal values.

## Datetime

Datetime values are stored as [`xsd:datetime`](http://books.xmlschemata.org/relaxng/ch19-77049.html) in an ISO 8601 format with offset (if applicable). JOPA loads them always as `OffsetDateTime` and transforms them as necessary according to the following table:

| Target type     | Transformation |
| -------------   | -------------- |
| `ZonedDateTime` | Native transformation `OffsetDateTime.toZonedDateTime` and `ZonedDateTime.toOffsetDateTime` are used. |
| `LocalDateTime` | _System timezone offset_ is determined by JOPA and used to transform to/from `OffsetDateTime`. |
| `Instant`       | `Instant` is interpreted as a timestamp at the UTC timezone. |
| `java.util.Date`| Converted to `Instant`, i.e., interpreted as a timestamp at the UTC timezone. |

Saving the values works in the opposite direction - the value is first transformed to `OffsetDateTime` and then stored in an ISO 8601 format with offset.

## Time

Time values are stored as [`xsd:time`](http://books.xmlschemata.org/relaxng/ch19-77311.html) and are basically the time-part of an `xsd:dateTime` value. That is, they will contain timezone offset. JOPA loads them as `OffsetTime` and transforms them as necessary according to the following table:

| Target type     | Transformation |
| -------------   | -------------- |
| `LocalTime` | _System timezone offset_ is determined by JOPA and used to transform to/from `OffsetTime` |

## Date

Date values are stored as [`xsd:date`](http://books.xmlschemata.org/relaxng/ch19-77041.html) and are always loaded/stored using the `LocalDate` class.

## Duration

Both Java `Duration` and `Period` classes are mapped to [`xsd:duration`](http://books.xmlschemata.org/relaxng/ch19-77073.html). When loading the value, JOPA first attempts to parse it as `Duration`, if it fails (meaning the value is too large for `Duration`), it is parsed as `Period`.

## Resources

Check out `DateTimeUtil` and `XsdTemporalMapper` in the new _datatype_ module for details on the implementation.

## Breaking Changes in [0.18.0](https://github.com/kbss-cvut/jopa/releases/tag/v0.18.0)?

Note that while not strictly a breaking change, the new date/time handling may lead to values differing from the old implementation, which used `java.util.Date` and relied on the underlying repository API to transfer it to a suitable storage value. This mostly meant that `java.util.Date` values were interpreted with system local offset, as opposed to the UTC-based interpretation of the new implementation.

The new implementation should be more faithful to the semantics of the date/time classes in Java.

### Breaking Change

One potential breaking change is could appear when accessing temporal values via the unmapped properties (`@Properties`). Since the old implementation used `java.util.Date`, the values were loaded as such (or `Date.toString` for String-based usage). The new implementation will use `OffsetDateTime`|`OffsetTime`|`LocalDate` and its `toString` serialization (which is currently ISO-based).