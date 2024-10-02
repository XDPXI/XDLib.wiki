### Imports

To get started add the import
```
import dev.xdpxi.xdlib.api.network;
```

### Post Requests

To send a post request to a URL you run `postRequest()`
```
network.postRequest("example.com" "{\"name\": \"John\", \"age\": 30}");
```

### Get Requests

To send a post request to a URL you run `getRequest()`
```
String example = network.getRequest("example.com");
```