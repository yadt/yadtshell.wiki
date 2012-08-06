To retrieve the status of all services and artefacts versions from the current target via ssh use:

```bash
status
```
this will also perform **info**, which displays a summary of all services for each host within the current target:
```bash
info
```
To display low-level data of components (in yaml format) use
```bash
dump [uri-query0 [uri-query1 ...]]
```

Example: *dump info of all servies.*
```bash
dump service://*
```