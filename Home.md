# Lemonbeat
The gateway connects to its devices via the [Lemonbeat](https://www.lemonbeat.com/) RF protocol.
It is a fat binary "/usr/bin/lemonbeat".

# Shadoway
Shadoway connects the lemonbeat world with the Seluxit cloud. You will find some files in "/usr/lib/shadoway"
```
-rw-r--r--    1 root     root          7710 Feb 11 18:09 errors.log
-rw-r--r--    1 root     root        219283 Feb 11 19:48 infos.log
-rw-r--r--    1 root     root       1000119 Feb 11 20:39 infos.log.1
-rwxr-xr-x    1 root     root          2182 Feb  6 12:39 logger.conf
drwxr-xr-x    2 root     root             0 Feb 11 15:50 lua
-rw-r--r--    1 root     root             0 Feb 11 15:54 proxy_errors.log
-rw-r--r--    1 root     root        564375 Feb 11 19:46 proxy_infos.log
-rw-r--r--    1 root     root       1046363 Feb 11 18:47 proxy_infos.log.1
-rw-r--r--    1 root     root          1241 Feb 11 18:09 proxy_warnings.log
-rwxr-xr-x    1 root     root          1568 Feb 11 15:54 shadoway.conf
-rw-r--r--    1 root     root         19871 Feb 11 19:35 warnings.log
drwxr-xr-x    5 root     root             0 Feb 11 20:04 work
```
# Seluxit
[Seluxit](https://www.seluxit.com/) is the cloud solution used for the gateway. It allows the access to the gateway via app or web.
There are some files on the gateway in the directory "/usr/lib/seluxit"
```
-rw-r--r--    1 root     root        646383 Jan 14 16:13 8192cu.ko
-rw-r--r--    1 root     root           390 Jan  1  1970 authorized_keys
drwxr-xr-x    2 root     root             0 Jan 11 14:51 config
drwxr-xr-x    2 root     root             0 Jan  1  1970 control
drwxr-xr-x    2 root     root             0 Jan 11 14:51 logs
drwxr-xr-x    4 root     root             0 Jan 11 14:51 otau
drwxr-xr-x    7 root     root             0 Jan 11 14:51 rest_service
drwxr-xr-x    2 root     root             0 Jan 11 14:55 rm-update
drwx------    2 root     root             0 Jan 11 14:17 scripts
-rwx------    1 root     root             6 Jan 14 14:32 version
drwxr-xr-x    7 root     root             0 Jan 11 14:52 web
-rwx------    1 root     root          6921 Jan  9 13:42 xt_conntrack.ko
```

# Local Webinterface
The local webinterface is written in ruby with a lib called thin. Its implementation lays in "/usr/lib/seluxit/rest_service". 
The basic interface seems to be implemented for the local access to the gateways webinterface with just some configuration options. But there seems to be a switch to use it as webfronted like smart.gardena.com. The problem is, that the implementation is missing. So we may need to write it again...

```
-rw-r--r--    1 root     root          2025 Nov 16 17:55 Rakefile
-rw-r--r--    1 root     root          9047 Nov 16 17:55 backend.rb
drwxr-xr-x    3 root     root             0 Nov 16 17:55 backends
drwxr-xr-x    2 root     root             0 Jan 12 17:52 config
drwxr-xr-x    7 root     root             0 Jan 12 17:52 lib
drwxr-xr-x    2 root     root             0 Jan 17 18:55 logs
drwxr-xr-x    3 root     root             0 Jan  1  1970 xsd
```