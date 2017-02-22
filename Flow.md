## webpack config

```js
// enable flow runtime validation in development mode
if (NODE_ENV === 'development') {
    Object.keys(config.entry).forEach((key) => {
        if (/modules/.test(config.entry[key])) {
            config.entry[key] = [
                'regenerator-runtime/runtime',
                'flow-runtime',
            ].concat(config.entry[key]);
        }
    });
}
```

## babel config

```json
{
  "presets": [
    "flow",
    "es2015",
    "es2016",
    "stage-0"
  ],
  "plugins": [
    "lodash",
    "transform-object-rest-spread",
    "syntax-flow",
    "transform-decorators-legacy",
    [
      "flow-runtime",
      {
        "assert": true,
        "warn": true,
        "annotate": true
      }
    ]
  ]
}
```

## package.json

```json
{
  "devDependencies": {
    "babel-plugin-transform-decorators-legacy": "^1.3.4",
    "babel-plugin-flow-runtime": "^0.5.0",
    "babel-plugin-syntax-flow": "^6.18.0",
    "babel-plugin-transform-flow-strip-types": "^6.22.0",
    "babel-preset-flow": "^6.23.0",
    "flow-bin": "^0.39.0",
    "flow-runtime": "^0.5.0"
  }
}
```

