TaskCluster uses Docker when running our tasks, such as compilation and unit tests.

If you receive an error on TaskCluster that you can't reproduce locally, you may need to use Docker to reproduce the TaskCluster build environment.

tldr version to use docker:
```sh
# Install docker from https://www.docker.com/community-edition
     
# Pull image
docker pull mozillamobile/focus-android
     
# Start image and run bash
docker run -it mozillamobile/focus-android /bin/bash
     
# You now have a shell in the image with a checkout of the project (old)
# and all SDK tools installed. Update the checkout and run the failing command.
# This is an ubuntu image. Use "apt-get" to install whatever helps you (e.g. vim)
```

Here's an additional cheat sheet provided by pocmo:
```sh
# See all local images
docker images

# Start bash in image
docker run -it <image> /bin/bash

# Show all containers
docker ps -a

# Join container
docker attach <container>

# Copy file form container to host
docker cp <containerId>:/file/path/within/container /host/path/target

# Build image from Dockerfile with tag
docker build -t foo/bar .

# Push image to Docker hub
docker push foo/bar

# Pull image from Docker hub
docker pull foo/bar
```