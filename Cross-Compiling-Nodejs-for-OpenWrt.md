# How to cross compile Nodejs for OpenWRT

## 1. Summary

In this guide, we will explain how to compile Nodejs for any cpu-architecture supported.

We will use the OpenWRT Toolchain. Before continuing, I recommend reading this useful [guide](https://github.com/netbeast-co/router/wiki/Cross-compile-test-application) where that tool is introduced if you haven't done it yet.

***


##2. Prerequisites

You should have downloaded and compiled the OpenWRT Toolchain according to your cpu-architecture. 

In this example, we will work with arm cpu architecture.

***

## 3. Cross Compiling

* Firstly, We need to download node source files. 

```
git clone https://github.com/nodejs/node
```

* A folder named "node" will be created. 

```
cd node
```

* Now, we need to define some global variables. This is the most important step. 

```
export AR=/route/to/openwrt/folder/staging_dir/toolchain-name-of-your-architecture-something/bin/your-architecture-ar
export CC=/route/to/openwrt/folder/staging_dir/toolchain-name-of-your-architecture-something/bin/your-architecture-gcc
export CXX=/route/to/openwrt/folder/staging_dir/toolchain-name-of-your-architecture-something/bin/your-architecture-g++
export LINK=/route/to/openwrt/folder/staging_dir/toolchain-name-of-your-architecture-something/bin/your-architecture-g++
export STAGING_DIR=/route/to/openwrt/folder/staging_dir
export LIBPATH=/route/to/openwrt/folder/staging_dir/toolchain-name-of-your-architecture-something/lib
export LDFLAGS='-Wl,-rpath-link '${LIBPATH}
```

* Configuration file
```
./configure --without-snapshot --without-npm 
```

* Compile 
```
make
```

* If all went fine, you will get your compiled version of nodejs in node/out/Release/node

## 4. Test

Copy node file to your OpenWRT device and execute
```
./node
console.log("Hello Netbeast Wolrd")
```

* You will see "Hello Netbeast World" on the terminal.

* You have cross compiled NodeJS successfully.

##CONTACT

Netbeast: http://netbeast.co / staff@netbeast.co