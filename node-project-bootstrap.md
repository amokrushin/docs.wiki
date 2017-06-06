```
|- /lib
|- /test
```

```
npm init -y
yi iamtest -D

docker run --rm -it -v `pwd`:/project travis-cli setup npm -r org/repo
```