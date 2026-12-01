# dig

`dig` - Domain Information Groper - DNS lookup utility

## Basic usage

```bash
# look up domain
$ dig example.edu

; <<>> DiG 9.18.8-1-Debian <<>> example.edu
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 36981
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
```

```bash
# short output
$ dig amazon.com +short
54.239.28.85
205.251.242.103
52.94.236.248
```
