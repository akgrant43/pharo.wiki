If Pharo appears to have locked up, i.e. Ctrl-. doesn't regain control, on Linux it is possible to request the VM to dump its current status, including version info, process list and call stack, and recently called primitives:

```
kill -s SIGUSR1 <pharo process pid>
```
