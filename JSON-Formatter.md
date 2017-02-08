This class can format your JSON input (String/JSONObject/JSONArray) and return a String or colored HTML version of the same.

## format JSON as String.

```java
new JsonFormatter.Builder().build().format(json);
```

## format JSON as colored HTML
```java
new JsonFormatter.Builder()
        .setOutputFormat(JsonFormatter.HTML)
        .build()
        .format(json);
```
The library is provided with a default color theme which kind of look like that of [Json Parser Online](http://json.parser.online.fr/). The developer can change the color theme using the Builder class's methods.

Here is an example that changes the color of keys in the JSON.

```java
new JsonFormatter.Builder()
        .setOutputFormat(JsonFormatter.HTML)
        .setKeyColor("#00ff00")
        .build()
        .format(json);
```

> Note: The color theme works only for the HTML output.