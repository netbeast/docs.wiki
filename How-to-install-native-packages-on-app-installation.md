To install additional packages on when you are installing an app on Netbeast router you can place scripts in the <b>package.json</b> like during `npm install`.

For example, to run `echo "Hello world"` on an installation all you need to do is having these lines into the <b>package.json</b> of your application:

```
  "scripts": {
    "postinstall": "echo 'Hello world'"
    }
```

Everything you write inside the scripts object is going to be executed:

```
  "scripts": {
    "preinstall": "./myInstallationScript.sh",
    "postinstall": "echo 'Hello world'",
    "whatever": "echo 'This will be executed too'"
    }
```

As result of this code inside <b>src/installer.js</b>:
```
    //exec scripts if any
    www.io.emit('stdout', 'Running package.json scripts...');
    for (var key in pkgJson.scripts) {
      exec(pkgJson.scripts[key], {cwd: appRoot}, function(err, stdout, stderr) {
        if (err) throw err;
      })
    }
```

> Currently all scripts are performed after the app is copied into the apps directory.