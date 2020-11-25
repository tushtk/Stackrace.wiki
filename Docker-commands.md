### Creating own image

**Dockerfile**


>`   From Ubuntu`

>   `RUN apt-get update`

>  `RUN apt-get install python`

 >  `RUN pip install flask`

  > `RUN pip install flask-mysql`

   >`COPY . /opt/source-code`

   >`ENTRYPOINT FLASK_APP=/opt/source-code/app.py flask run`

### Building image

>`docker build Dockerfile -t <acctname/image_name>`

>`docker push <acctname/image_name>`


### Using ENTRYPOINT vs CMD

>FROM Ubuntu

>sleep 5

>`docker run ubuntuslp sleep 10`

vs

>FROM Ubuntu

>ENTRYPOINT['sleep']

> `docker run ubuntuslp 10`

CMD replaces the command to be run; whereas ENTRYPOINT appends. If you want to replace entry point  user the entrypoint option in docker command.

> docker run --entrypoint newsleep


### Networking

- Bridge - Default; private internal n/w (172.17 series)  Containers can access other thru this n/w
- none 
- host - associate with external network

>` docker run ubuntu --network=host`

![](C:\Users\tusht\Pictures\Saved Pictures\Screenshots\dockerhost.png)

172.17.*.* is the default internal n/w
To define a specific n/w within docker
docker network create \
   --driver bridge \
   --subnet 182.18.0.0/16
   custom-isolated-network

docker 
embedded DNS - container names - dns server 127.0.0.11  - nework name spaces 



### Storage 
Local file system  - /var/lib/docker 
 - aufs
 - container
 - image
 - volumes

**Layered Architecture** 
when docker builds images it's done in multiple layers.
 - first layer Base ubuntu
 - second layer with changes in apt packages
each layer is making changes on the previous layer

>` docker volume create data-volume `

> /var/lib/docker
>> volumes
>>> data-volume

docker run -v data-volume:/var/lib/mysql mysql

volume mounting and bind mounting. Any specific directory can be mapped to a volume, which is called bind mounting
the same command can be rewritten as 
> `docker run --mount type=bind,source=/data/mysql,target=/var/lib/mysql mysql`


Docker uses storage drivers to manage storage. Common drivers are 
- AUFS
- ZFS
- BTRFS
- Device Mapper
- Overlay
- Overlay2

### Docker compose

### Docker Registry
image : -  <repositry>/<imagename?>
image : - docker.io/nginx/nginx
          <registry>/<repo>/<image>



[Adding registry](https://docs.docker.com/registry/deploying/)
Registry stores all image names 

gcr.io/kubernetes-e2e-test-images/dnsutils >> google registry which is available for public

Host internal private registry if images hsouldo not be accessible outside

### Docker engine

Docker engine installed in a machine has 3 components 
- Docker CLI
- REST API 
- Docker Deamon


Deamon - manages registries images etc
CLI - command line interface.. users REST api to interact with deamon

- namespaces
- cgroup - used to restrict the CPU/memory used by each process 
   linux system 
   - Docker container 1,2,3
   - CPU 
   - Memory 

> docker run --memory=100m ubuntu
> docker run --cpu=.5 ubuntu


### Docker on windows
1. docker toolbox  - runs on linux VM
   Oracle virtualbox
   docker Engine
   docker machine 
   docker compose
   kitematic GUI

2. docker desktop - runs on windows nano
   uses microsoft hyper-v - which takes care of containerization namespaces etc 

## Docker on Mac - runs on linux VM
1. docker toolbox
   Oracle virtualbox
   docker Engine
   docker machine 
   docker compose
   kitematic GUI

2. docker desktop
   uses hyperkit


### Container Orchestration 
--------------------------
container orchestration help host containers in a production env
Typically consists of multiple container hosts. THat way even if one fails he application is accessible thru the other 
Deploy 100s of replicas of applications with a single command 

Docker swarm command >  
> docker service create --replicas=100 nodejs 

Some orchestration help scale up/down. Or even add or remove hosts. IT can also handle advanced networking/load balancing/security solution.


> Egs - Docker swam, Mesos, Kubernetes

### Docker swarm
Docker swam can get multiple machines into a single cluster and distribute services or application instances across multiple machines/hosts.

1. first install docker on each host machines 
2. Allocate master(swarm manager) and worker nodes
> docker swarm init --advertise-addr 192.168.1.12
Swarm initialized ; current node is swarm manager
to add worker nodes >> 
> docker swarm join --token <token>


Docker services are one more instances of one application that across one more hosts.
> `docker service create  --replicas=3 my-web-server`

> `docker service create --network frontend my-seb-server` 


### Kubernetes

1. Single instance 
> `docker run my-web-server`

2. 1000s of replicas 
> `kubectl run --replicas=1000 my-server`

> `kubectl scale --replicas=1000 my-server`

POD 

Kubernetes uses docker hosts. It can also use CRI-O or containerd or 




 



## Reference - 
[How-to-run-multiple-python-scripts-and-an-executable-files-using-docker](https://stackoverflow.com/questions/53920742/how-to-run-multiple-python-scripts-and-an-executable-files-using-docker)
