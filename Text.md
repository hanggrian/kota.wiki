DateFormats
===========
In java, we use `DateFormat` to parse `Date` to `String` and vice-versa.
```java
DateFormat format = new SimpleDateFormat("dd-MM-yyyy");

Date date = new Date();
String formattedDate = format.format(date);

String formattedDate = "17-05-2017";
Date date;
try {
    date = format.parse(formattedDate);
} catch (ParseException e) {
    e.printStackTrace();
}
```

```java
Date date = new Date();
String formattedDate = DateFormats.format("dd-MM-yyyy", date);
```

Spans
=====