Date/time handling in JOPA is based on the Java 8 date/time API. The following sections sum up the handling of temporal values.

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

Check out `DateTimeUtil` and `XsdTemporalMapper` in the _datatype_ module for details on the implementation.