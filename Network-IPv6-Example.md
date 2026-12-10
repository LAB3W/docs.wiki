# Network IPv6 Example

```bash
VA : 2a01:cb1d:836::/48			2a01:cb1d:0836:0000:0000:0000:0000:0000-2a01:cb1d:0836:ffff:ffff:ffff:ffff:ffff (4 networks /50)
RO : 2a01:cb1d:836:8000::/50		2a01:cb1d:0836:8000:0000:0000:0000:0000-2a01:cb1d:0836:bfff:ffff:ffff:ffff:ffff (16,384 networks /64)
					|
					+-- FF (MULTICAST)
					| 
					+-- FE (ICMPv6)
					|\
					| +- C (client) /8
					| +- D (dlink) /8
					| +- E (encrypted) /10 		
					| +- (F-0) (....) /10

ST : 2a01:cb1d:836:874d::1/64		2a01:cb1d:0836:8000:0000:0000:0000:0000-2a01:cb1d:0836:bfff:ffff:ffff:ffff:ffff  (72,057,594,037,927,936 networks /104 (16,777,216 addresses /128))	
```

🤠