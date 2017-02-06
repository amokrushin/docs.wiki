### remote debug

node --debug-brk --expose_debug_as=v8debug

### nightwatch remote debug

```bash
node --debug-brk --expose_debug_as=v8debug \
./node_modules/nightwatch/bin/runner.js \
--config ./nightwatch.json \
--env chrome \
./test/e2e/*.js 
```
