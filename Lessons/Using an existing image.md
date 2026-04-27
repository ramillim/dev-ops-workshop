# Lesson: Using an existing image

Ensure that Docker Desktop is running.

Run the following command to see the images on your host machine.
```shell
docker images
```

Pull the container and once it's done, run the command to list images again.
```shell
docker pull nginx
docker images
```

What did you just pull? Take a look at it here.
https://hub.docker.com/_/nginx

Without specifying a tag (e.g. `docker pull nginx:<tag>`), you pulled the `latest` tag.

Navigate over to the Tags tab and type "latest" into the filter bar or go to https://hub.docker.com/_/nginx/tags?name=latest

Notice there are multiple images, one for each supported Instruction Set Architecture. This is because the container
shares the kernel with the host operating system, so it must use the same ISA.

Take a look at the layers on the left and the CVEs on the right (Common Vulnerabilities and Exposures). Expand one of
the CVEs and read about it. Does it look concerning?

Next, we will run a container, but before you do that, list the containers with the
`docker ps command`. There should be nothing running.
```shell
docker ps
docker run -d --name nginx-demo -p 8080:80 nginx
```

Note that the -d option runs in detached mode.

To list the containers, type:

```shell
docker ps
```

Navigate your browser to http://localhost:8080/

You should see the nginx welcome page.

Next, let's inspect the container to see information about it in JSON format.

```shell
docker inspect nginx-demo
```

Your next task is to stop the container.

```shell
docker stop nginx-demo
```

Once the container has stopped, remove it.
```shell
docker rm nginx-demo
```
