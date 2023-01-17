# Overview

## Development

## Deployment

Docker can also be run in a load-balanced, clustered setup using [Docker Swarm Mode](https://docs.docker.com/engine/swarm/).  To start, each node in the cluster must have `docker` installed, and each node must be able to read the others over the network.

### Create a Swarm Cluster

A swarm has 1 or more **manager** nodes, which are in charge of the cluster, as well as various **worker** nodes, which run the swarm's containers.  We begin by creating our manager node(s), then joining our workers to the manager(s)

Begin by obtaining the IP address of the manager node using `ifconfig` or `ip` or some other Linux command.  For example, supposed our manager node is running at `192.168.1.57`.  If the nodes have multiple IP addresses (e.g., internal vs external networks), you want to choose the internal IP address (i.e., we'll use this to network between the nodes in the swarm).

Once you know the manager's IP address, use it to create the swarm and define the manager node:

```sh
# Needs to be run as root/sudo
$ sudo docker swarm init --advertise-addr 192.168.1.57
Swarm initialized: current node (z2kzrlomvm4f05ru94zksw5iu) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-0pnx5m0x6seoezo5w1ihru2kjuffvmloqmq9uc0tqsx6uigjnt-daiis27rzreqzspzko70kijah 192.168.1.57:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

Here we seed that our node `z2kzrlomvm4f05ru94zksw5iu` has been added to a swam as the manager.  We also see the command necessary to join a worker node to our swarm, including the security token.  The manager and worker nodes will communicate over TCP port `2377`, which must be open in the firewall for this to work.

### Add a Worker Node to a Swarm

Once we have our swarm created and manager node joined, we can begin to add our worker nodes.  Each worker node needs to run the `docker swarm join ...` command displayed when we added the manager node:

```sh
# Needs to be run as root/sudo
$ sudo docker swarm join --token SWMTKN-1-5p759blc640c6akn3x2i36govqpt9oefqhefe877dhgcncglqe-5oj7je1dowj4rsuou3vlvil4r 192.168.1.57:2377
This node joined a swarm as a worker.
```

This process can be done immediately, or later on when more worker nodes are needed.  If you need to do this in the future, run the following command to get the join token again (NOTE: you can request the token for adding more managers or workers):

```sh
# For adding another worker
$ sudo docker swarm join-token worker
To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-5p759blc640c6akn3x2i36govqpt9oefqhefe877dhgcncglqe-5oj7je1dowj4rsuou3vlvil4r 192.168.1.57:2377

# For adding another manager
$ sudo docker swarm join-token manager
To add a manager to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-5p759blc640c6akn3x2i36govqpt9oefqhefe877dhgcncglqe-2yyy06e2u9476cisor0yoy3ul 192.168.1.57:2377
```

The swarm can grow (or shrink) dynamically as needs change, and workloads will automatically be moved and load-balanced.

### Listing Nodes in a Swarm

We can see the list of all nodes participating in the swarm by using `docker node ls`:

```sh
$ sudo docker node ls
ID                            HOSTNAME   STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
gm6z5pn7nunainw8foznrmxuy *   ubuntu     Ready     Active         Leader           20.10.17
nrcr6mx1kks1ydvn1x6k76ih6     worker     Ready     Active                          20.10.17
```

Here we see that we have one manager node (i.e., the Leader), and one non-manager (i.e., worker).  Both nodes are `Active`.

### Running a Container on a Swarm

When you want to run a container on the swarm, we first need to create a **service** using [`docker service create`](https://docs.docker.com/engine/reference/commandline/service_create/):

```sh
# Needs to be run as root/sudo
$ sudo docker service create --name web --publish 8080: 80 nginx:latest
y7uv8fqc800xi184rctjxtyjt
overall progress: 1 out of 1 tasks 
1/1: running   
verify: Service converged
```

Here we are creating a new **service** in the swarm named **web**, which will map port `80` within the container to port `8080` in the host (i.e., swarm).  Our web service uses the nginx web server image and the `latest` tagged image.  Running the command above causes docker to **pull** the `nginx:latest` image (if it doesn't already exist) and create a new container in the cluster on a free node.

We can discover where this container is running using `docker service ps <service-name>`:

```sh
# Needs to be run as root/sudo
$ sudo docker service ps web
ID             NAME      IMAGE          NODE      DESIRED STATE   CURRENT STATE           ERROR     PORTS
rfcbglhb6vbd   web.1     nginx:latest   ubuntu    Running         Running 2 minutes ago           
```

Here we seed that we have 1 instance of the `web` container running (i.e., `web.1`), and that it is running on the `ubunut` node (i.e., our manager).  We can also see that it is in the `Running` state.
