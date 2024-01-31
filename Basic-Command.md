## Java v21
```
/usr/local/Cellar/openjdk/21.0.1/libexec/openjdk.jdk/Contents/Home
```

## brew install nifi
```
/usr/local/Cellar/nifi/1.24.0/
```

## Install zip
```
% echo $JAVA_HOME
/usr/local/Cellar/openjdk@8/1.8.0+312/libexec/openjdk.jdk/Contents/Home

% export JAVA_HOME=$(/usr/libexec/java_home -v21)

% ./nifi.sh start

(base) bin % nifi.sh set-single-user-credentials admin admin1234567

Java home: /usr/local/Cellar/openjdk/21.0.1/libexec/openjdk.jdk/Contents/Home
NiFi home: /Users/zhamri/Hadoop/nifi-2.0.0-M1

Bootstrap Config File: /Users/zhamri/Hadoop/nifi-2.0.0-M1/conf/bootstrap.conf

Login Identity Providers Processed [/Users/zhamri/Hadoop/nifi-2.0.0-M1/./conf/login-identity-providers.xml]

(base) bin % ./nifi.sh restart
```