DateFormats
===========
```java
Date date = new Date();
DateFormat format = new SimpleDateFormat("dd-MM-yyyy");
String formattedDate = format.format(date);
```
```java
Date date = new Date();
String formattedDate = DateFormats.format("dd-MM-yyyy", date);
```

Spans
=====