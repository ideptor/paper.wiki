
## ConFix 실행방법
- https://github.com/thwak/confix2019result/tree/master/replication

## STEP1. Prepare Pool for 

1. clone `https://github.com/thwak/confix2019result.git` to obtain `pool` for fix and `coverage-info` for each version

2. In `pool` directory, unarchive `pool.tar.gz.*` for change pools. There should be `ptlrh` and `plrt` directories under pool after this step.

3. copy `/lib/las.jar` and `lib/confix-ami.jar` into appropriate location (*ex.* `/Confix/lib`)



### STEP2 Checkout specific version of the project & Compile & Test

Checkout
```
# defects4j checkout -p Chart -v 1b -w chart01b
Checking out 2266 to /tmp/chart01b......................................... OK
...
```

Compile
```
# cd chart01b
# defects4j compile
Running ant (compile)...................................................... OK
Running ant (compile.tests)................................................ OK
```

### STEP3 Configure confix

Create confix.properties and tests.* for configuration.
```
# cp ../confix.properties.sample .
# ../config.sh . 
```

Modify `confix.properties` for `pool` directory

*example in confix.properties*
```
pool.path=../../confix2019result/pool/ptlrh,../../confix2019result/pool/plrt
```

copy `coverage-info.obj` and `confix.sh` to the bug directory (ex. *chart01b*).

*You can get coverage-info.obj by unarchive coverage.tar.gz in the repository, and find corresponding directory for a bug. confix.sh can be copied from the sample chart10b.*

## Run Confix

```
/usr/bin/java -Xmx4g -cp ../lib/las.jar:../lib/confix-ami.jar -Duser.language=en -Duser.timezone=America/Los_Angeles com.github.thwak.confix.main.ConFix
```
