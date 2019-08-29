## Local Hub
#### Build Docker Image


```
docker build -t tagname .
```

#### List Docker Images

```
 docker image ls
```

#### SSH into Docker Container

```
docker exec -it <container name> /bin/bash
```

## Docker Compose

YML file that allow you to run `docker run` for multiple containers in once place.