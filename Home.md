Welcome to the vm2container wiki!

# Usage

```
usage: vm2container [-h] [-p PACKAGE] [-s] [-l] [-a] [-d DIRECTORY]
                    [-v VERBOSE]

Create docker image from running full Linux environment.

optional arguments:
  -h, --help            show this help message and exit
  -p PACKAGE, --package PACKAGE
  -s, --showDeps
  -l, --listFiles
  -a, --createArchive
  -d DIRECTORY, --directory DIRECTORY
  -v VERBOSE, --verbose VERBOSE
                        ERROR, WARN, INFO, DEBUG
```

# Command example

 - Create "httpd" docker image with some directories.

```
# ./bin/v2c -p httpd -d /var/www/html -d /etc/httpd/conf.d -a
 * Resolving dependency for httpd...
done!
INFO: Total 115 package(s) found
 * Creating file list of 1 package(s) and its dependent packages...
done!
INFO: Total 23237 file(s) found, however 13193 file(s) are not present in the file system
INFO: Creating file list in 2 directories...
INFO: Total 7 entries found.
 * Creating archive...
done!
INFO: Archive created in /tmp/archive.tgz
```

 - Import the archive as Docker image

```
# docker image import /tmp/archive.tgz v2c-httpd:20190204 -c "ENTRYPOINT [\"/usr/sbin/httpd\"]" -c "CMD [\"-DFOREGROUND\"]"
sha256:c11b2f10d2a0e375856fe9c6883165e737cb29934489f282a03f326cf4672616
```

 - Launch container from the image

```
# docker run -d --rm -p 8080:80 v2c-httpd:20190204
2fe52de6f3a8a4316a1ee474640cdea152844e5b8d0ac12b5fe4a7b9195bab74
```

 - Access to http://yourserver:8080/
