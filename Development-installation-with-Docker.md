### Installation with Docker

* [install with Docker on Mac](https://docs.docker.com/installation/mac/) ([Activates NFS on docker-machine](https://github.com/adlogix/docker-machine-nfs))
* [install with Docker on Linux](https://docs.docker.com/installation/ubuntulinux/)
* [install with Docker compose on Linux](https://docs.docker.com/compose/install/)

### Setup api-umbrella config

API Umbrella configuration should be stored in the ```docker/api-umbrella/config/api-umbrella.yml``` file on host machine. You can fill it based on example ```docker/api-umbrella/config/api-umbrella.yml.example```

### Prepare image

1. Build images
```
$ docker-compose build
```

2. Running your app in containers
```
$ docker-compose up
```

3. Add apinf.dev and api-umbrella.dev hosts entry to your /etc/hosts file so you can visit them from your browser.

See docker ip
```
docker-machine ip
=> 127.0.0.1
```

Then add the IP to your /etc/hosts
```
127.0.0.1 apinf.dev api-umbrella.dev
```

Now you can work with your app from browser by visit http://apinf.dev:3000

### Debugging containers with docker exec

This can be accomplished by grabbing the container ID with a docker ps, then passing that ID into the docker exec command:

```
$ docker ps
CONTAINER ID        IMAGE
ce9de67fdcbe        apinf/apinf:latest
$ docker exec -it ce9de67fdcbe /bin/bash
root@ce9de67fdcbe:/#
```

Add alias to bash:
```
alias apinf_web='docker exec -it `docker ps | grep apinf/apinf | sed "s/ .*//"` /bin/bash'
```
