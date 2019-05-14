# Introduction
The gateway (GW) is connected via vpn to its cloud servers (CS). The protocol is based on JSON RPC 2.0 with embedded XMLs as payload via tcpip.
The device identifies itself via its gateway id, which is printed on a sticker on the bottom of the device and is written to its uboot enviroment variables. I will use **13371337-1337-1337-1337-133713371337** as replacement
# Initialization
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