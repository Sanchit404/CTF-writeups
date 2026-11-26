# Nice netcat... (picoCTF / CyLab — General Skills)

## 1. Objective
Connect to a remote TCP service via Netcat and decode the non-English output stream to recover the flag.

## 2. Initial Inspection & Recon
Connected to the provided host and port from the terminal:
```bash
nc xebec.cylabacademy.net 21061
```
The service returned a newline-separated stream of integers (`112`, `105`, `99`, `111`, `67`, `84`, `70`, `123`, ...).

## 3. Exploitation / Solution Method
Checked the integer range (`32`–`126`) and mapped the initial values (`112` = `p`, `105` = `i`, `99` = `c`, `111` = `o`), confirming the output was decimal-encoded ASCII rather than hexadecimal.

## 4. Automation
Piped the Netcat output directly into a Python one-liner to convert every decimal code point back to its ASCII character:
```bash
nc xebec.cylabacademy.net 21061 | python3 -c "import sys; print(''.join(chr(int(x)) for x in sys.stdin.read().split()))"
```

## 5. Security Takeaway & Mitigation
Plaintext TCP services transmit data without encryption or authentication. Any sensitive data transmitted over raw sockets should be wrapped in TLS/SSL and authenticated properly.
