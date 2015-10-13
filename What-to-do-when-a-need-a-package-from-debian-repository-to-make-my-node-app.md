Sometimes when we are programming, **we need some packages from debian repository and they might are not include in the default version of XYOS**. 

We are going to explain what to do when we this occurs. 

For instance: We are programming our new Node app and we need "dstat". We look at XYOS and we realise that this package is not installed. 

To make this package auto-installed when we install our app in the Netbeast router, we only need to include a shell script which indicates "Install it when my app is deployed on the Netbeast router!". How to do? Just 3 Simple steps:

**1. Create a shell script saying which package you need and indicate install.** 

package.sh:
'''
>\#!/bin/bash

>sudo apt-get install package_name
'''
Save this as packages.sh (or whatever) in your project directory. 

**2.Give permissions to execute that script.**

`chmod +x packages.sh`

**3. In the Package.json file, add this on the script section:**

'''

>  "scripts": {

>    "packages": "./packages.sh",

>    "start": "node server.js"

>  },

'''

Reminder 1: If you have named your script file with another name, keep this name. 
Reminder 2: Do not forget the shebang on the script