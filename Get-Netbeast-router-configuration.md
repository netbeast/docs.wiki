Sometimes you may want to get Netbeast router configuration, to check where are the apps installed or the port it is running. Even where are the public assets stored.

To do so you only need to perform a `GET` request on `http://<Netbeast router ip>/config`.

For example we used this feature with the Market App. We used <a href="https://www.google.es/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=request%20sync">request-sync</a> but you could use any other npm package as <a href="https://www.npmjs.com/package/request">request</a> is.

```javascript
var requestSync = require('sync-request');
[...]
var config = JSON.parse(requestSync('GET', 'http://localhost/config').getBody());
```

Resulting in:
```
{"port":3000,"appsDir":"/Users/jdario/Development/nb-dashboard/sandbox","tmpDir":"/Users/jdario/Development/nb-dashboard/tmp","publicDir":"/Users/jdario/Development/nb-dashboard/public"}
```

To see which routes are available you can visit http://home.netbeast/#/routes at your running router.

![Routes Sample Screenshot](https://lh5.googleusercontent.com/jzZDcu17G-e_vRxZOWWTiW1gXiDC5rqzqO87UP69nfzuUVZHVFi9uGEh1aqn7TV7xQN3Aa6MPSmcq2k=w2506-h996-rw)