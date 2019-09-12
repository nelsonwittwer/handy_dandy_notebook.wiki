## Running locally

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

#### Connect to another localhost instance

A special DNS name is connected to connect to the host's localhost:

```
host.docker.internal
```

## Docker Compose

YML file that allow you to run `docker run` for multiple containers in once place.

#### Link Command
When you link contianers with compose, you allow them to talk to each other. Networking is done under the hood in the /etc/hosts file to allow this. 🆒 

## Installing ssh on a docker container

When you can't exec into a container (running in Fargate) to debug stuff, running ssh will help a ton

```
  RUN apt-get update && apt-get install -y openssh-server #  FIXME - Temporary
  RUN sh -c 'mkdir /root/.ssh'
  RUN sh -c 'touch /root/.ssh/authorized_keys'
  RUN sh -c 'echo **enter pub key here**'
  RUN sh -c 'echo PasswordAuthentication no >> /etc/ssh/sshd_config' # FIXME - remove once fargate is stable
  RUN sh -c 'echo PermitRootLogin yes >> /etc/ssh/sshd_config' # FIXME - remove once fargate is stable
```