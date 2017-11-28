[Docker – Clean Up After Yourself!](http://blog.yohanliyanage.com/2015/05/docker-clean-up-after-yourself/)

```bash
# Delete every stopped containers
docker rm $( docker ps -q -f status=exited)

# Delete every dangling (unused) images
docker rmi $( docker images -q -f dangling=true)

# Delete every Docker containers
docker rm -f $(docker ps -a -q)

# Delete every Docker image
docker rmi -f $(docker images -q)
```