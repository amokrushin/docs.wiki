```js
const sortObjectKeys = obj => Object.keys(obj).sort().reduce((r, k) => (r[k] = obj[k], r), {});
```