All apps in xway are launched in a random free port. To figure out in which port is running an app you just have to perform a `GET` request:

```
GET http://home.xway/apps/{{your app name}}/port
```

Or simply interact with it through a proxy you have at:

```
http://home.xway/i/{{your app name}}
```

So there is no need to know the port in advance.

Written with ♥ by Jesús D. Rivera.
Also reviewed and edited with ♥ by <a href="https://es.linkedin.com/pub/jon-senra-dearle/95/418/3bb" target="_blank">Jon Senra</a>.