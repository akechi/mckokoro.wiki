This page describes you how to run craftbukkit and mckokoro as your local server.

## Environment setup

* Windows user
    * Clean up HDD and install Gentoo
* Mac OS X user
    * ok
* Linux user
    * ok

### Install leiningen

* Mac OS X user
    * `brew install leiningen`


## Setup craftbukkit

Setting up craftbukkit is very 簡単.

### Download bukkit.jar

```
mkdir bukkit
cd ./bukkit
wget http://cbukk.it/craftbukkit.jar
```

### Create a startup script

```
touch ./run.sh
chmod +x ./run.sh
vim ./run.sh
```

Write down following lines.

```
#!/bin/bash
cd "$( dirname "$0" )"
java -Xmx1024M -jar craftbukkit.jar -o true
```
then, do `:wq`.

or just wget following gist.

```
wget https://gist.github.com/supermomonga/7113116/raw/run.sh
chmod +x ./run.sh
```


## Setup mckokoro

Setting up mckokoro is そこそこ簡単.

### Clone repository

`git clone` is 便利

### Uberjar

leiningen is 便利

### Setup

## Run and connect to the your local server

```
cd /path/to/bukkit
./run.sh
```

`localhost:25565` is 便利