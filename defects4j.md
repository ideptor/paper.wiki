Welcome to the paper wiki!

https://github.com/rjust/defects4j

# Pepare docker

```
$ docker image pull ubuntu:18.04
$ docker run --name ubuntu -dit --mount src="d:\gitworkspace",dst=/gitworkspace,type=bind ubuntu:18.04
$ docker exec -it ubuntu bash
```

# install essential packages
```
$ apt-get update
$ apt-get install git subversion openjdk-8-jdk curl unzip build-essential cpanminus -y
```

perl dependencies
```
$ cd defects4j
$ cpanm --installdeps .
```

# run
```
$ cd defects4j
$ ./init.sh
```

Add Defects4J's executables to your PATH:
```
$ export PATH=$PATH:"path2defects4j"/framework/bin
```

Check installation:
```
defects4j info -p Lang
```