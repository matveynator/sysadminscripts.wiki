# java debian install:

```
#!/bin/bash
path="/usr/lib/jvm"

curl -L 'http://files.matveynator.ru/gurl/latest/linux/amd64/gurl' > /usr/local/bin/gurl; chmod +x /usr/local/bin/gurl;

echo "enter java tar.gz url (get links at https://jdk.java.net/19)"
read url

[ "${url}" == "" ] && echo "java url empty!" && exit 1

gurl ${url} > /tmp/java.tar.gz

tar xfz /tmp/java.tar.gz -C ${path}

for java_path in `ls -d ${path}/*`;
  do
    for app in java javac javadoc javap;
      do
        update-alternatives --install /usr/bin/${app} ${app} ${java_path}/bin/${app} 1
      done
  done
```