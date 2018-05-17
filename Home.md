Welcome to the EOSBenchTool wiki!

## Expiration
Current expiration is 30 seconds. If you want to test a big bunch size transactions, you should change it by yourself, and build project.

```
// codebase/chain/transactionheader.h

const static int EXPIRATION_SEC = 30;
```

