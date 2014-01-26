```
$ ifconfig lo0
lo0: flags=8049<UP,LOOPBACK,RUNNING,MULTICAST> mtu 16384
	options=3<RXCSUM,TXCSUM>
	inet6 ::1 prefixlen 128 
	inet 127.0.0.1 netmask 0xff000000 
	inet6 fe80::1%lo0 prefixlen 64 scopeid 0x1 
	nd6 options=1<PERFORMNUD>

$ sudo ifconfig lo0 alias 127.0.0.2

$ ifconfig lo0
lo0: flags=8049<UP,LOOPBACK,RUNNING,MULTICAST> mtu 16384
	options=3<RXCSUM,TXCSUM>
	inet6 ::1 prefixlen 128 
	inet 127.0.0.1 netmask 0xff000000 
	inet6 fe80::1%lo0 prefixlen 64 scopeid 0x1 
	inet 127.0.0.2 netmask 0xff000000 
	nd6 options=1<PERFORMNUD>

$ ping -c 3 127.0.0.2
PING 127.0.0.2 (127.0.0.2): 56 data bytes
64 bytes from 127.0.0.2: icmp_seq=0 ttl=64 time=0.083 ms
64 bytes from 127.0.0.2: icmp_seq=1 ttl=64 time=0.082 ms
64 bytes from 127.0.0.2: icmp_seq=2 ttl=64 time=0.099 ms

--- 127.0.0.2 ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 0.082/0.088/0.099/0.008 ms
```

```
sudo ifconfig lo0 inet 127.0.0.1 netmask 255.0.0.0
sudo ifconfig lo0 inet 127.0.0.2 add
```