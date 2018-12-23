### The procedure has been tested in CentOS 7

- Pull GalaxyKickStart Docker Image
```
docker pull artbio/galaxykickstart:xenial
```
- Run a first time the container using the following command
```
docker run -d --privileged=true -p 80:80 -p 21:21 -e NAT_MASQUERADE=true -v /tmp/:/tmp/ -v /lubiana:/export artbio/galaxykickstart:xenial
```
Note that an exported folder /lubiana will be created. This can be adapted to your needs / configuration

- Stop and delete the container after checking its name with `docker ps` command
```
docker stop <container_name> && docker rm <container name>

- upload the 25 Gb archive ljubljana_pigz.tar.gz within the `/lubiana` folder
```
wget https://storage.googleapis.com/ljubljana-data/ljubljana_pigz.tar.gz
````
- remove the pre-existing (created at first docker container run) /lubiana/home and /lubiana/var folder
```
rm -rf /lubiana/home /lubiana/var
```
