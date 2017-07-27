## Tips & Tricks
- If you are iterating on the environment a service should have, you can create the service with CMD as `sleep 3600` or something. Then, there will be running containers for the service, and you can get in there with `docker exec -it <container_id> bash` or whatever.

## Get started with Docker: Epilogue
So I followed the Docker getting started guide, but it ends a little abruptly. You create a cloud swarm, cool. You deploy to that swarm. Congratulations! The end.
Ummm, I mean, how do I load the app? Where's it running? Did everything work properly?
Here's the extra steps I figured out to get everything running properly, and how to hit your app.

I'm using a docker cloud managed AWS community edition swarm.

Oh, I found the [Docker for AWS][docker-aws-docs] docs, which has a lot of the info I needed.

### Managing local vs remote swarm
In [Connect to a swarm through Docker cloud][connect-to-cloud-swarm], it talks about setting up the swarm client proxy. Since I also want to be testing services and swarm stuff locally, I figured it would be pretty confusing remembering which terminal windows were connecting to which swarm. So I did some stuff to keep it straight.

First off, they tell you to run this command:
```
docker run --rm -ti -v /var/run/docker.sock:/var/run/docker.sock -e DOCKER_HOST dockercloud/client lordstarmaster/amazon-test
```
This command runs the `dockercloud/client` container as a one-off command. This `client` container prompts you for your Docker cloud credentials, and sets up another container on your local machine, the `client_proxy`. Normally the docker cli sends commands to your locally running docker server. But using the export command printed out by the `client` container, you tell the docker cli to send commands to the `client_proxy` container instead. And the `client_proxy` container forwards your commands the docker server in your cloud swarm.

By default, the client proxy container will have a name like `client_proxy_your_swarm_name`. You can see this with `docker ps`

Now, to make it less confusing about which docker server I was sending my commands to, I added the following shell function to my shell profile (I just use bash):
```
CLIENT_PROXY_CONTAINER=client_proxy_lordstarmaster_amazon-test
function enter-cloud-swarm {
  if ! test $(docker ps -q -f name=^/$CLIENT_PROXY_CONTAINER$); then
    docker start $CLIENT_PROXY_CONTAINER
  fi
  PROXY_PORT=$(docker port $CLIENT_PROXY_CONTAINER | cut -f 2 -d :)
  DOCKER_HOST=tcp://127.0.0.1:$PROXY_PORT PS1=🐝${PS1:1} bash
}
```
This starts the client proxy container if it's been started, and launches a new bash session with the redirection environment variable. I also change my command prompt to visually distinguish a window connecting to the cloud swarm. It looks like this:
```
🚀 ~$ enter-cloud-swarm
🐝 ~$ exit
exit
🚀 ~$
```

### Persistent data volumes
The deployed redis instance you're left with won't work, because the getting started tutorial uses a host local volume.
Read some of this stuff to get up to speed:
- https://docs.docker.com/engine/tutorials/dockervolumes/#add-a-data-volume
- https://docs.docker.com/compose/compose-file/#volumes
- https://docs.docker.com/compose/compose-file/#volume-configuration-reference
- https://docs.docker.com/docker-for-aws/persistent-data-volumes/

### Load balancer, finding ip/dns/hostname

[docker-aws-docs]: https://docs.docker.com/docker-for-aws/why/
[connect-to-cloud-swarm]: https://docs.docker.com/docker-cloud/cloud-swarm/connect-to-swarm/#connect-to-a-swarm-with-a-docker-cloud-generated-run-command