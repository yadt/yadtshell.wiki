To install updates (if there are any) and stop/start the defined service use:
```bash
update
```

If you only want to update artefacts without restarting services use **updateartefact**.
Take care when using this command: it is **ignoring all service dependencies.**

```bash
updateartefact <artefact_uri> [<artefact_uri> ...]
```