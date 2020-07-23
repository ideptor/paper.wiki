Welcome to the paper wiki!

https://github.com/rjust/defects4j

# Pepare docker

```
$ docker image pull ubuntu:18.04
$ docker run --name ubuntu -dit --mount src="d:\_shared",dst=/shared,type=bind ubuntu:18.04
$ docker run --name ubuntu -dit -v /home/ideptor/gitworkspace:/gitworkspace ubuntu:18.04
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
Summary of configuration for Project: Lang
--------------------------------------------------------------------------------
    Script dir: /gitworkspace/defects4j/framework
      Base dir: /gitworkspace/defects4j
    Major root: /gitworkspace/defects4j/major
      Repo dir: /gitworkspace/defects4j/project_repos
--------------------------------------------------------------------------------
    Project ID: Lang
       Program: commons-lang
    Build file: /gitworkspace/defects4j/framework/projects/Lang/Lang.build.xml
--------------------------------------------------------------------------------
           Vcs: Vcs::Git
    Repository: /gitworkspace/defects4j/project_repos/commons-lang.git
     Commit db: /gitworkspace/defects4j/framework/projects/Lang/active-bugs.csv
Number of bugs: 64
--------------------------------------------------------------------------------

```

# docker image commit

```
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
f984c9afaddf        ubuntu:18.04        "/bin/bash"         23 minutes ago      Up 23 minutes                           ubuntu

$ docker commit ubuntu ubuntu-1804-dev
sha256:579f583b4adcd476559f25cbba2070a0d7a....

$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ubuntu-1804-dev     latest              579f583b4adc        7 minutes ago       826MB
ubuntu              18.04               d27b9ffc5667        2 weeks ago         64.2MB
```
## push하기

### Docker cloud 에 로그인 하기

```
$ docker login
```

### docker user id 변수 지정해놓기

```
$ export DOCKER_ID_USER="ideptor"
```

### Docker Image 에 태그 달기

```
$ docker tag ubuntu-1804-dev $DOCKER_ID_USER/ubuntu-1804-dev
```

### Tag 가 적용되어 있는 Image 를 Docker Cloud 에 Push

```
$ docker push $DOCKER_ID_USER/ubuntu-1804-dev
The push refers to repository [docker.io/ideptor/ubuntu-1804-dev]
177fb5aef53f: Pushing [===>                                               ]  56.63MB/761.5MB
4b07a7bca5b7: Mounted from library/ubuntu
2af0e1f1e531: Mounted from library/ubuntu
bf509d6bc5ec: Mounted from library/ubuntu
88cc1a200eb9: Mounted from library/ubuntu
```