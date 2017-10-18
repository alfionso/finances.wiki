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
```
version: '2'
services:
  greenmail:
    image: greenmail/standalone:latest
    container_name: finances-mail
    ports:
     - "3025:3025"
     - "3110:3110"
     - "3143:3143"
     - "3465:3465"
     - "3993:3993"
     - "3995:3995"
    environment:
     - GREENMAIL_OPTS=-Dgreenmail.setup.test.all -Dgreenmail.hostname=0.0.0.0 -Dgreenmail.auth.disabled -Dgreenmail.users=admin:1234@finances.com,user:1234@finances.com -Dgreenmail.verbose
    networks:
     alfionso:
      aliases:
        - finances-mail
  finances:
    image: alfionso/finances:latest
    container_name: finances
    ports:
      - "8090:8090"
    networks:
     alfionso:
      aliases:
        - finances
networks:
  alfionso:

```

```
cd docker
docker-composite up
```
## Docker hub
There is a image on docker hub.
For more information go to [https://hub.docker.com/r/alfionso/finances/](https://hub.docker.com/r/alfionso/finances/)
