# Docker Installation 
If you're new to docker, my recommendation is to avoid docker desktop (though the docker docs will beg you to install it). This will give a docker setup similar to what would run on a production server e.g. an AWS instance. That means no fancy GUI or `docker ai` subcommand. Of course, Docker Desktop still works if you already have it. Docker uses specific linux kernel features like cgroups and namespaces, so a native linux distro is ideal if possible.  But, I know windows is most popular.  Install a WSL (Windows Subsystem for Linux) distribution of your choice and follow the docker install guide for that distro:
[wsl](https://learn.microsoft.com/en-us/windows/wsl/install) 
[install guides](https://docs.docker.com/engine/install/)

# What are dockerfiles, docker compose, and docker?
- Dockerfiles are basically blueprints for docker images, and images are the base from which containers are run.  A container is similar to a virtual machine, but it doesn't emulate an entire computer, it just provides an isolated environment.  It's more like a sandboxed process.  Once you have multiple containers, you can manage groups of them with docker compose. Compose uses YAML files to declare options for containers, it's essentially a more flexible and readable alternative to `docker run` commands.
- The advantage of Docker is to make sure our app runs in the same environment in the same way everywhere.
- Once you have Docker up and running, try out this guide for a good primer on docker.  Countless YouTube tutorials exist as well. 
- [guide](https://learncloudnative.com/blog/2020-04-29-beginners-guide-to-docker)
- [Archived Guide Link](https://web.archive.org/web/20260709224233/https://learncloudnative.com/blog/2020-04-29-beginners-guide-to-docker)
- As for docker compose, I like this guide.  However, you must look closely at the docs when you are confused about what certain lines do, the docs also have examples for different Dockerfile instructions and compose attributes:
    - [docs](https://docs.docker.com/reference/)
    - [compose guide](https://www.youtube.com/watch?v=YMBT1NguJJw)
- I'd also recommend just browsing docker.com for a bit and seeing the guides they have.
- Once you have a basic familiarity with the above resources, this wiki also contains a breakdown of this projects Dockerfiles and compose file, to help strengthen understanding. I would recommend looking briefly at both guides I linked, then the dockerfiles breakdown, and finally the compose breakdown.  But go in whatever order you like. You find the directory of pages [here](link).
