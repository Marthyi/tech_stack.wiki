Pour sortir du réseau docker et "remonter" sur le host
https://host.docker.internal

# Network
```
docker network ls
docker network create public
docker network create --internal proxy 
docker network remove proxy
docker network inspect proxy

docker network connect proxy portainer
docker network disconnect proxy portainer
```

**src:** https://www.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/network/