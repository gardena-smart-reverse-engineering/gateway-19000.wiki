# Introduction
The gateway (GW) is connected via vpn to its cloud servers (CS). The protocol is based on JSON RPC 2.0 with embedded XMLs as payload via tcpip.
The device identifies itself via its gateway id, which is printed on a sticker on the bottom of the device and is written to its uboot enviroment variables. I will use **13371337-1337-1337-1337-133713371337** as replacement
# Connection-Initialization
At the beginning the connection is initialized. More details about the magic values TDB.
## Data
GW
`ff00000000000000257f`

CS
`ff00000000000000017f`

GW
`03`

CS
`03`

GW
```
0000   00 4e 55 4c 4c 00 00 00 00 00 00 00 00 00 00 00   .NULL...........
0010   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00   ................
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00   ................
0030   00 00 00 00 00                                    .....
```

CS
```
0000   00 4e 55 4c 4c 00 00 00 00 00 00 00 00 00 00 00   .NULL...........
0010   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00   ................
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00   ................
0030   00 00 00 00 00                                    .....
```

GW
```
0000   04 4a 05 52 45 41 44 59 0b 53 6f 63 6b 65 74 2d   .J.READY.Socket-
0010   54 79 70 65 00 00 00 03 52 45 51 08 49 64 65 6e   Type....REQ.Iden
0020   74 69 74 79 00 00 00                              tity...
```
```
$13371337-1337-1337-1337-133713371337
```

CS
```
0000   04 29 05 52 45 41 44 59 0b 53 6f 63 6b 65 74 2d   .).READY.Socket-
0010   54 79 70 65 00 00 00 06 52 4f 55 54 45 52 08 49   Type....ROUTER.I
0020   64 65 6e 74 69 74 79 00 00 00 00                  dentity....
```
# Size + JSON RPC 2.0
As said basicly a JSON RPC 2.0 is used. But there is a small length header at the begin of the TCP data before the JSON data.
## Examples
### Short
Short Header starts with 01 00 00. Data length is 0x3A bytes. It may be used if the payload size is up to 0xFF bytes.
```
0000   01 00 00 3a 7b 22 6a 73 6f 6e 72 70 63 22 3a 22   ...:{"jsonrpc":"
[...]
0030   22 72 65 73 75 6c 74 22 3a 74 72 75 65 7d         "result":true}
```
### Long
Short Header starts with 01 00 02 00 00 00 00. Data length is 0x018E59 bytes
```
0000   01 00 02 00 00 00 00 00 01 8e 59 5b 7b 22 69 64   ..........Y[{"id
[...]
```

