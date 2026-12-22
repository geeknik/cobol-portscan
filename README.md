## A 595-byte TCP connect scanner in COBOL (GnuCOBOL, free format). 

Scans all 65,535 TCP ports on one IPv4 target and prints the open ones.

Build and run:
```
  cobc -free -x -o portscan portscan.cob
  ./portscan 127.0.0.1
```
Homebrew's GnuCOBOL needs the explicit link/rpath flags:
```
  cobc -free -x -o portscan portscan.cob \
    -L/home/linuxbrew/.linuxbrew/lib -lcob \
    -Q "-Wl,-rpath,/home/linuxbrew/.linuxbrew/lib"
```
Verification: compiled with GnuCOBOL 3.2.0 and run against 127.0.0.2 with controlled listeners on 8080/8443/9000. Output exactly matched an independent Python connect() scan over the full 1-65535 range: expected [22, 1716, 8080, 8443, 9000, 27500], got the same set, missing [] extra []. Full-range scan took 1.99s.

Golf notes:
- AF_INET=2, SOCK_STREAM=1; sockaddr_in is built in place: family, 2-byte port, 4-byte address, 8 zero bytes.
- The port is byte-swapped without htons: COMPUTE P=N*256+N/256 relies on 16-bit truncation of the COMP-5 field.
- Trailing spaces from ACCEPT are turned into NULs with INSPECT CONVERTING so inet_addr sees a clean C string.
- No STOP RUN: falling off the end of PROCEDURE DIVISION exits cleanly under GnuCOBOL.

Limits: IPv4 dotted-quad only (inet_addr, not DNS), blocking connect() with no timeout so firewalled ports stall, no IPv6, no retries, and output is BINARY-LONG display format ("+0000000022").
