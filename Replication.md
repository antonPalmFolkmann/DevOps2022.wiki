# Docker Swarm

While it has been possible to create a docker swarm with a manager node and two worker nodes, wanting to replicate only part of the application stack is problematic. In short, it is difficult to integrate docker-compose with docker swarm. All guides found on the internet (for example [this guide](https://www.ionos.com/digitalguide/server/know-how/docker-orchestration-with-swarm-and-compose/) or [this guide](https://codefresh.io/docker-tutorial/deploy-docker-compose-v3-swarm-mode-cluster/)) suggest firing up a locally host container registry. 
Due to inexperience with the docker swarm and docker registries, we have opted for a hot standby server solution instead.

The benefits of docker swarm is...

The limitations of docker swarm is...

## Creating a Manager Node

1. Run `./src/scripts/digitial-ocean/droplet-up.sh swarm-manager` to create a new droplet
2. Save production's IP using `SWARM_MANAGER_IP=$(doctl compute droplet get swarm-manager --format "Public IPv4" --no-header)`
3. Save production's IP using `SWARM_MANAGER_ID=$(doctl compute droplet get swarm-manager --format ID --no-header)`

## Creating Worker Nodes

The first worker will be the the Droplet already running as production.

1. Save production's IP using `WORKER1_IP=$(doctl compute droplet get itu-minitwit --format "Public IPv4" --no-header)`
2. Save production's IP using `WORKER1_ID=$(doctl compute droplet get itu-minitwit --format ID --no-header)`

Create the second worker and read its information:

1. Run `./src/scripts/digitial-ocean/droplet-up.sh itu-minitwit-2` to create the second worker droplet
1. Save production's IP using `WORKER2_IP=$(doctl compute droplet get itu-minitwit-2 --format "Public IPv4" --no-header)`
2. Save production's IP using `WORKER2_ID=$(doctl compute droplet get itu-minitwit-2 --format ID --no-header)`

# Initializing the Docker Swarm

Open the relevants ports on the swarm manager droplet:

```sh
ssh root@$SWARM_MANAGER_IP "ufw allow 22/tcp && ufw allow 2376/tcp && ufw allow 2377/tcp && ufw allow 7946/tcp && ufw allow 7946/udp && ufw allow 4789/udp && ufw reload && ufw --force  enable && systemctl restart docker"
```

Initialize the swarm:

```sh
ssh root@$SWARM_MANAGER_IP "docker swarm init --advertise-addr $SWARM_MANAGER_IP"
```

Read and save the join token from the swarm manager. This token is required for workers to join:

```sh
WORKER_TOKEN=$(ssh root@$SWARM_MANAGER_IP "docker swarm join-token worker -q")
```

Build a reusable command in the variable `REMOTE_JOIN_CMD` to be executed on both workers (Do not execute this variable on your local machine otherwise your local machine will join the swarm):

```sh
REMOTE_JOIN_CMD="docker swarm join --token $WORKER_TOKEN $SWARM_MANAGER_IP:2377"
```

Execute `REMOTE_JOIN_COMMAND` on both workers:

```sh
ssh root@$WORKER1_IP "$REMOTE_JOIN_CMD" && ssh root@$WORKER2_IP "$REMOTE_JOIN_CMD"
```

Check that the cluster has been set-up correctly. There should be three hosts; itu-minitwit, itu-minitwit-2, and swarm-manager. Swarm manager should have _Leader_ manager status:

```sh
ssh root@$SWARM_MANAGER_IP "docker node ls"
```

## Starting Services

```sh
ssh root@$SWARM_MANAGER_IP "docker service create -p 8081:8081 8080:8080 --name minitwit  antonfolkmann/minitwit"
```