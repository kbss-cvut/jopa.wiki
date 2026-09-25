This page describes how datatype literals are mapped. Mainly, which datatypes are mapped to which Java types.

## XSD Datatypes

Literal mapping is mainly based on the [XML Schema built-in Datatypes](https://www.w3.org/TR/xmlschema-2/#built-in-datatypes) (`xsd` namespace) and works as follows:

| XSD datatype | Java type | Notes |
|---|---|---|
| `xsd:boolean` | `java.lang.Boolean` | |
| `xsd:byte` | `java.lang.Byte` | |
| `xsd:short` | `java.lang.Short` | |
| `xsd:unsignedByte` | `java.lang.Short` | |
| `xsd:int` | `java.lang.Integer` | |
| `xsd:unsignedShort` | `java.lang.Integer` | |
| `xsd:long` | `java.lang.Long` | |
| `xsd:unsignedInt` | `java.lang.Long` | |
| `xsd:float` | `java.lang.Float` | Supports `INF` and `-INF` |
| `xsd:double` | `java.lang.Double` | Supports `INF` and `-INF` |
| `xsd:string` | `java.lang.String` | |
| `xsd:normalizedString` | `java.lang.String` | |
| `xsd:integer` | `java.math.BigInteger` | |
| `xsd:nonNegativeInteger` | `java.math.BigInteger` | |
| `xsd:nonPositiveInteger` | `java.math.BigInteger` | |
| `xsd:negativeInteger` | `java.math.BigInteger` | |
| `xsd:positiveInteger` | `java.math.BigInteger` | |
| `xsd:unsignedLong` | `java.math.BigInteger` | |
| `xsd:decimal` | `java.math.BigDecimal` | |
| `xsd:anyURI` | `java.net.URI` | |

_Probably the most important is the distinction in mapping `xsd:int` and `xsd:integer`. This is based on the defined ranges of both datatypes and their comparison to the respective Java types._


## Temporal Mapping

Temporal mapping handling in JOPA is based on the Java 8 date/time API. The following sections sum it up.

### Datetime

Datetime values are stored as [`xsd:datetime`](http://books.xmlschemata.org/relaxng/ch19-77049.html) in an ISO 8601 format with offset (if applicable). JOPA loads them always as `OffsetDateTime` and transforms them as necessary according to the following table:

| Target type     | Transformation |
| -------------   | -------------- |
| `ZonedDateTime` | Native transformation `OffsetDateTime.toZonedDateTime` and `ZonedDateTime.toOffsetDateTime` are used. |
| `LocalDateTime` | _System timezone offset_ is determined by JOPA and used to transform to/from `OffsetDateTime`. |
| `Instant`       | `Instant` is interpreted as a timestamp at the UTC timezone. |
| `java.util.Date`| Converted to `Instant`, i.e., interpreted as a timestamp at the UTC timezone. |

Saving the values works in the opposite direction - the value is first transformed to `OffsetDateTime` and then stored in an ISO 8601 format with offset.

### Time

Time values are stored as [`xsd:time`](http://books.xmlschemata.org/relaxng/ch19-77311.html) and are basically the time-part of an `xsd:dateTime` value. That is, they will contain timezone offset. JOPA loads them as `OffsetTime` and transforms them as necessary according to the following table:

| Target type     | Transformation |
| -------------   | -------------- |
| `LocalTime` | _System timezone offset_ is determined by JOPA and used to transform to/from `OffsetTime` |

### Date

Date values are stored as [`xsd:date`](http://books.xmlschemata.org/relaxng/ch19-77041.html) and are always loaded/stored using the `LocalDate` class.

### Duration

Both Java `Duration` and `Period` classes are mapped to [`xsd:duration`](http://books.xmlschemata.org/relaxng/ch19-77073.html). When loading the value, JOPA first attempts to parse it as `Duration`, if it fails (meaning the value is too large for `Duration`), it is parsed as `Period`.

## Strings and Language Strings

See the [Strings and Languages wiki page](https://github.com/kbss-cvut/jopa/wiki/Strings-and-Languages).

## Resources

Check out `XsdDatatypeMapper`, `DateTimeUtil` and `XsdTemporalMapper` in the _datatype_ module for details on the implementation.