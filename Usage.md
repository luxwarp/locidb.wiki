To use lociDB in your NodeJS application you need to first [Install](https://github.com/mmcarlsson/locidb/wiki/Installation) it.
Then you require it in your code and create an instance of it.

```javascript
const lociDB = require("locidb");
const loci = new lociDB();
```
You can now access all the functions like this

```javascript
loci.get("string");
loci.set("string", object);
etc.
```

If you don't change the source code in this module it will create a folder named lociDB in your application root folder and inside that folder, all table files will be saved with the name of "tablename".db

