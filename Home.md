# Introduction

- This is the wiki for the docker template repo.  The goal is to teach you some good docker practices and principles.  I am going to assume you know the basics.  The project being dockerized is intentionally basic, it's a simple website that contains a database, with nginx serving the frontend files and a flask server processing requests from the frontend and getting info from the database as a middleware (there's not really a backend, just a database, and the flask server can't really be called a backend).  This project is primarily written with python / JS with a postgres database.

If new to docker, try out some commands and have these references ready:
1. https://docs.docker.com/reference/compose-file
2. https://docs.docker.com/reference/dockerfile/

## Simplified docker-compose.yml 

- The first stage of this project is documenting how to setup a docker compose and Dockerfile(s) for development.  Let's take a look at our the compose file for *development* (**this is a heavily simplified file, see repo for the real one**).
    - NOTE: To contrast the development compose file, below each service (e.g. nginx, middleware), the production version is commented out.

```YAML
services:
  nginx:
    image: nginx:latest
    container_name: template-frontend
    ports:
      - "80:80"
    volumes:
      - ./frontend/static:/usr/share/nginx/html
      - ./frontend/nginx/default.conf:/etc/nginx/conf.d/default.conf
  #nginx:
  # image: docker.io/danielfmorine/template:frontend-latest
  # container_name: template-frontend
  # restart: always
  # ports:
  #     - "80:80"
  middleware:
    build:
      context: ./middleware/
      dockerfile: Dockerfile
      target: dev
    volumes:
      - ./middleware/src:/server
    container_name: template-middleware
    restart: always 
  #middleware:
  #  image: docker.io/danielfmorine/template:middleware-latest
  #  container_name: template-middleware
  #  restart: always 
```

- In prod, we want minimal images without having to clone a git repo. We want our images performant and lean at the cost of ease of use. As such, we build the code into the image and avoid installing testing / development packages. This is not what we want for active development. It's slow and tedious.  Below are two key differences in the development compose compared to prod.
    1. During development we want to be able to see project changes as fast as possible.  To achieve this, this compose file extensively uses bind mounts (see docs.docker.com/engine/storage/volumes/).  In simple terms, a bind mount mirrors the local filesystem and the docker container filesystem. Bind mounts allow *hot reloading*, (i.e. won't need to rebuild our docker images every time to see changes).  
    2. The development compose is not pulling images from dockerhub, instead it builds them with the included Dockerfiles in the repo.  Unlike prod, it's expected you have the repo cloned.  Take note of the `target` attribute in the top level element `build`, we'll cover that when we get to Dockerfiles.
    - In my opinion, building the prod images in docker compose is unneeded.  It's expected for images to be available on dockerhub, so I simply utilize a build script named `builder.bash` to assist in building and pushing dockerfiles.  Eventually, this project will cover an automatic workflow e.g. commit code --> github actions --> watchtower updates prod.  But that's for the future.

## Dockerfiles
So, what do the dockerfiles that are being built look like? Let's look at the middleware Dockerfile:

```Dockerfile
FROM python:3.12-slim AS base
LABEL authors="AUTHOR"
ENV PYTHONBUFFERED=1
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install --no-cache-dir --requirement /tmp/requirements.txt
EXPOSE 8000
WORKDIR /server
CMD ["python3", "src/middleware.py"] 
FROM base AS prod
COPY ./src ./src
FROM base AS dev
VOLUME /server
```

- First thing to note is there are three stages, `prod`, `base`, and `dev`.  Base sets up the things that both prod and development need, like the author label, and some requirements.  In a more advanced project, you would have a separate `requirements.txt` containing things like testing dependencies that prod doesn't need ( and vice versa for development).  In the prod stage, we copy files into the image, while in the dev stage we have a `VOLUME` instruction instead.  What this does is explicitly declare /server as a mount point.  If you do nothing, docker will create an anonymous volume, I don't recommend this.  That's why it's overriden with a bind mount (see the `middleware` attribute in the compose?). `VOLUME` is more for documentation than function (similar to `EXPOSE`).



