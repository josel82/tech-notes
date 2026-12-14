
Just type an specific port instead of `$PORT`
```bash
lsof -nP -iTCP -sTCP:LISTEN
```

List UDP ports
```bash
lsof -nP -iUDP
```