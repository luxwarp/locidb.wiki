To use lociDB in your NodeJS application you need to first [Install](https://github.com/mmcarlsson/locidb/wiki/Installation) it.
Then you require it in your code and create an instance of it.

```javascript
var lociDB = require("locidb");
var loci = new lociDB();
```
You can now access all the functions like this

```javascript
loci.get("string");
loci.set("string", object);
etc.
```

