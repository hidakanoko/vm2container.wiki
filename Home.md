Welcome to the vm2container wiki!

# Usage

```
usage: vm2container [-h] -p PACKAGE [-s] [-l] [-a]

Create docker image from running full Linux environment.

optional arguments:
  -h, --help            show this help message and exit
  -p PACKAGE, --package PACKAGE
  -s, --showDeps
  -l, --listFiles
  -a, --createArchive
```

# Command example

 - Create archive to run "httpd" service

```
# ./v2c -p httpd -a
-Resolving dependency for httpd...
done!
INFO: Total 115 package(s) found
-Collecting file list of 1 package(s) and its dependent packages...
done!
INFO: Total 23237 file(s) found, however 13193 file(s) are not present in the file system
-Creating archive...
done!
INFO: Archive created in /tmp/archive.tgz
```

 - Import the archive as Docker image

```
# docker import /tmp/archive.tgz v2c-httpd
sha256:5d760809ed6fc6e782a57bfa8cd26ba418418433a37190fb88abd8e5549637d0
```

 - Launch container from the image

```
# docker run -d -p 8080:80 -v "/tmp/html/:/var/www/html/" v2c-httpd /usr/sbin/httpd -DFOREGROUND
46fb18ac8f3e8ac97d5517ee7d3e940087f9ec5354776cc143a601aa04aea3c5
```
