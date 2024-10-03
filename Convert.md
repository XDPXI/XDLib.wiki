### Imports

To get started add the import
```
import dev.xdpxi.xdlib.api.convert;
```

### Convert to String

To convert a `int`, `boolean`, `string`, or `float` to a string you run `toString()`
#### Int
```
String test = convert.toString(1);
```
#### Boolean
```
String test = convert.toString(True);
```
#### Float
```
String test = convert.toString(1.0F);
```

### Convert to Boolean

To convert a `int`, `boolean`, `string`, or `float` to a Boolean you run `toBoolean()`
#### Int
```
boolean test = convert.toBoolean(1);
```
#### String
```
String test = convert.toBoolean("True");
```
#### Float
```
String test = convert.toBoolean(1.0F);
```

### Convert to Int

To convert a `int`, `boolean`, `string`, or `float` to a Boolean you run `toBoolean()`
#### Boolean
```
boolean test = convert.toInt(True);
```
#### String
```
String test = convert.toInt("1");
```
#### Float
```
String test = convert.toInt(1.0F);
```