# Install Docker
Review the Docker installation instructions for your Operating System:
* [Mac](https://docs.docker.com/installation/mac/) ([Activates NFS on docker-machine](https://github.com/adlogix/docker-machine-nfs))
* [Linux](https://docs.docker.com/installation/ubuntulinux/)

Optionally [add your user to the `docker` group](https://docs.docker.com/engine/installation/linux/ubuntulinux/#create-a-docker-group).

# Install Docker Compose
You will also need to [install Docker Compose](https://docs.docker.com/compose/install/).
## Ubuntu
Install Docker Compose on Ubuntu Linux with the following command:

```js
sudo apt install docker-compose
```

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

### Create credentials

1. Login to the api-umbrella web admin https://api-umbrella.dev/admin/login and [follow instructions](http://api-umbrella.readthedocs.org/en/latest/getting-started.html#login-to-the-web-admin).
2. Signup to the APInf http://apinf.dev:3000/sign-up
3. Login to the APInf web admin http://apinf.dev:3000/sign-in
4. Fill API Umbrella settings http://apinf.dev:3000/settings :

* Host: https://api-umbrella.dev
* API Key: [Get from step](http://api-umbrella.readthedocs.org/en/latest/getting-started.html#signup-for-an-api-key).
* Auth Token: Get from [My account page](https://api-umbrella.dev/admin)
* Base URL: https://api-umbrella.dev
* Elasticsearch Host: http://api-umbrella.dev:14002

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
alias apinf_web='docker exec -it `docker ps | grep web | sed "s/ .*//"` /bin/bash'
```