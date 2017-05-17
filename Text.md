DateFormats
===========
In java, we use `DateFormat` to parse `Date` to `String` and vice-versa.
```java
DateFormat format = new SimpleDateFormat("dd-MM-yyyy");

// Date to String
Date date = new Date();
String formattedDate = format.format(date);

// String to Date
String formattedDate = "17-05-2017";
Date date;
try {
    date = format.parse(formattedDate);
} catch (ParseException e) {
    e.printStackTrace();
}
```
In java, we use `DateFormat` to parse `Date` to `String` and vice-versa.
```java
// Date to String
Date date = new Date();
String formattedDate = DateFormats.format("dd-MM-yyyy", date);

// String to Date
String formattedDate = "17-05-2017";
Date date = DateFormats.parse("dd-MM-yyyy", formattedDate);
```

Spans
=====