## Encrypt environment variables

https://github.com/travis-ci/travis.rb#encrypt

``` bash
travis encrypt AWS_ACCESS_KEY_ID=ABCABCABCABCABCABCAB --add
travis encrypt AWS_ACCESS_KEY_ID=12Ab3+cDE4fgHIJk5lMnOp67R+Stuvwx --add
```

[docker travis-cli image](https://hub.docker.com/r/caktux/travis-cli/)

``` bash
# setup npm deploy
docker run --rm -it -v `pwd`:/project travis-cli setup npm -r org/repo

# add encrypted env variable to .travis.yml
docker run --rm -it -v `pwd`:/project travis-cli encrypt ENV_VAR=value --add

# lint .travis.yml
docker run --rm -v `pwd`:/project --entrypoint=travis-lint travis-cli /project/.travis.yml
```
