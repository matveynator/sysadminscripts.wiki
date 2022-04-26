## kill all CLOSE-WAIT states
```
ss --tcp state CLOSE-WAIT --kill
```