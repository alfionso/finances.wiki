# Docker
Build the image
```
mvn clean package -P docker
```

The docker image will be localy.

```
# docker images
REPOSITORY          TAG      IMAGE ID       CREATED             SIZE
alfionso/finances   latest   383b2ee0460c   11 hours ago        753MB
```

Docker composite run the finances application and a greenmail server.
[docker-compose.yml](/docker/docker-compose.yml)

```
cd docker
docker-composite up
```
## Docker hub
There is a image on docker hub.
For more information go to [https://hub.docker.com/r/alfionso/finances/](https://hub.docker.com/r/alfionso/finances/)
