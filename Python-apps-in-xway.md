This tutorial will show you how to adapt the base application created with the xway package manager. We are going to create a Python server that works as a xway application. We need to create the app base with <em><a href="https://github.com/netbeast-co/xway/wiki/Install-your-own-app-into-xway" target="_blank">xway package manager</a> and make some changes.</em>
<ul>
	<li> Delete<em> node_modules</em> folder (not required but recommended).</li>
	<li> Adapt <em>package.json </em>file.</li>
</ul>
```

json{

"name": "pythonServer",
"version": "0.0.1",
"description": "A sample app for you to start building!",
"main": "server.py",                     //change
"devDependencies": {},
"scripts": {
"test": "python server.py 31416",        //change
"start": "python server.py"              //change
},
"keywords": [
"xway",
"iot",
"netbeast"
],
"author": "netbeast",
"license": "Apache V2"
}

```
<ul>
	<li>Create the server.</li>
</ul>
```python

#!/usr/bin/env python

# server.py

import BaseHTTPServer
from SimpleHTTPServer import SimpleHTTPRequestHandler
from optparse import OptionParser
HandlerClass = SimpleHTTPRequestHandler
ServerClass = BaseHTTPServer.HTTPServer
Protocol = "HTTP/1.0"
parser = OptionParser()

parser.add_option("--port",
action="store", type="int", dest="port", default=50052,
help="set server port")
(options, args) = parser.parse_args()
server_address = ('0.0.0.0', options.port)

HandlerClass.protocol_version = Protocol
httpd = ServerClass(server_address, HandlerClass)

sa = httpd.socket.getsockname()
print "Serving HTTP on", sa[0], "port", sa[1], "..."
httpd.serve_forever()

```

There are two major changes:

1. Shebang has changed.

```bash

#!/usr/bin/env node    //before

#!/usr/bin/env python  //after

```

2. xway´s apps need to be able to receive a port number from command line, so in this case, we included a parser.

```python

from optparse import OptionParser

[...]

parser = OptionParser()

parser.add_option("--port",
action="store", type="int", dest="port", default=50052,
help="set server port")
(options, args) = parser.parse_args()

```

Any doubt reach us at @netbeast_co (twitter) or staff [at] netbeast.co.

&nbsp;

<p>Written with ♥, by Luis F. Pinto</p>
<p>Also edited and reviewed with ♥, by <a href="https://es.linkedin.com/pub/jon-senra-dearle/95/418/3bb" target="_blank">Jon Senra</a></p>