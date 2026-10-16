# Dockerfiles
- Dockerfiles are the blueprints for images, which are used to run containers.  A rough analogy would be images are operating system ISOs, and containers are additional customization done on the system. Dockerfiles are made up of *instructions* in caps (e.g. FROM, LABEL, EXPOSE).
## Frontend Dockerfile
- This dockerfile makes the image for our Nginx server which serves HTML/CSS/JS to clients, it runs on port 80.
- The nginx server is in the base image, so all we have to do is make the static content accessible.
```Dockerfile
# FROM is almost always the first line of our Dockerfile, it chooses a base image, AS <name> names it.
FROM nginx:latest AS base
# Sets up a key value pair metadata
LABEL Author="Daniel Morine"
# EXPOSE serves as documentation, it doesn't actually map a port.  However, using -P in compose will map EXPOSED ports.
EXPOSE 80/tcp
# This is another build stage, continued from base.
# For dev, we'd stop building here, because we will just add bind mounts for static content (hot reloading).
FROM base AS prod
# In docker, we usually copy to a containers "Build Stage" (i.e. filesystem). E.g. COPY <Destination> <BuildStage>
# We copy from the build context --> build stage. Build context is defined in our compose or when invoking `docker build <context>`.
# So, this is copying the ./static directory into the containers /usr/share/nginx/html directory.
COPY ./static /usr/share/nginx/html
COPY ./nginx/default.conf /etc/nginx/conf.d/default.conf 
```
- Note: The path we copy to, if relative, is ambiguous when using a preset image e.g. our nginx:latest. So, using WORKDIR <path> is recommdended in general. E.g. `WORKDIR /`. In our case, the destination paths are absolute, so setting WORKDIR wasn't needed.

# Middleware Dockerfile
- This dockerfile builds the image for our flask python server.  It handles getting strings from the user, putting them into the database, and vice versa. To make the code work, we need to install project dependencies with pip, and make our code accessible to a container.
```Dockerfile
FROM python:3.12-slim AS base
LABEL authors="AUTHOR"
ENV PYTHONBUFFERED=1
# RUN will run some code with our shell, here we install our apps python requirements.
# In RUN we can bind mount, to avoid creating an unncessary layer with COPY.
# See https://docs.docker.com/build/cache/ for details.
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install --no-cache-dir --requirement /tmp/requirements.txt
EXPOSE 8000
# WORKDIR also sets root path for CMD and other instructions, not just COPY
WORKDIR /server
# This does not RUN anything.  It sets the default app that will be run in the container.
CMD ["python3", "src/middleware.py"] 

# In prod, we just copy the source code directly instead of bind mounting (see VOLUME /server)
# This way, we can hot-reload during dev, load the container without the repo in prod.
FROM base AS prod
COPY ./src ./src

# We could install dev requirements (e.g. unit testing stuff) in here if needed.  
FROM base AS dev
# VOLUME basically serves as documentation, we setup the real volume (bind mount) in docker compose.
# Don't forget to setup the real one in compose though, or this will make an anonymous volume.
VOLUME /server
```

## Database Dockerfile
- This dockerfile just sets some metadata in our postgres database pre-built image.
```Dockerfile
# This just sets some metadata with LABEL.
FROM postgres:18.4 AS base
LABEL Author="Daniel Morine"

```

## How do I use these Dockerfiles
- You can build the images these dockerfiles define with the `docker build` tool.  E.g. docker build <buildcontext>, where build context is the dir with your Dockerfile. For more advanced usage, do `man docker build`, check the docs, or read the `builder.bash` script to see how I actually build these images I showed in this breakdown.

# Final notes
- Remember, the Dockerfiles above build our images. They don't run our containers, compose or `docker run` handle that.
- For understanding compose, please see the compose file breakdown, it also explains differences between the prod and dev compose.
- Throughout these files, we had three stages, `prod`, `base`, and `dev`.  Base sets up the things that both prod and development need, like the author label, default CMD's or shared requirements.  In a more advanced project, you would have a separate `requirements.txt` containing things like testing dependencies that prod doesn't need ( and vice versa for development).
