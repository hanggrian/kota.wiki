DateFormat
==========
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

`DateFormats` automatically creates an instance of `DateFormat` from the pattern and saves it in `WeakHashMap` for reuse.
```java
// Date to String
Date date = new Date();
String formattedDate = DateFormats.format("dd-MM-yyyy", date);

// String to Date
String formattedDate = "17-05-2017";
Date date = DateFormats.parse("dd-MM-yyyy", formattedDate);
```

DecimalFormats
==============
In java, we use `DecimalFormat` to parse decimal number to `String` and vice-versa.
```java
DecimalFormat format = new DecimalFormat("###,###.##");

// decimal to String
double decimal = "92000.5";
String formattedDecimal = format.format(value);

// String to decimal
String formattedDecimal = "92,000.5";
Number decimal;
try {
    decimal = format.parse(formattedDecimal);
} catch (ParseException e) {
    e.printStackTrace();
}
```

`DecimalFormats` automatically creates an instance of `DecimalFormat` from the pattern and saves it in `WeakHashMap` for reuse.
```java
// decimal to String
double decimal = "92000.5";
String formattedDecimal = DecimalFormats.format("###,###.##", decimal);

// String to decimal
String formattedDecimal = "92,000.5";
Number decimal = DecimalFormats.parse("###,###.##", formattedDecimal);
```

It can also pretty print int `1200` to String `1.2k`, `-5_821` to `-5.8k`, `2_000_000` to `2M`, etc.
Number input must be in range of long value.
```java
String formatted = Numerics.format(1200);
```

Spans
=====
#### `Spans.Builder`
Equivalent to `SpannableStringBuilder` for API lower than 21.
```java
textView.setText(new Spans.Builder()
    .append("Hello ")
    .append("World", new ForegroundColorSpan(Color.BLUE))
    .build());
```

#### `Spans#format()`
Equivalent to `String#format()` with span additions to the formatted substring.
```java
textView.setText(Spans.format("Hello %s", 
    Spans.of("World", new ForegroundColorSpan(Color.BLUE))));
```