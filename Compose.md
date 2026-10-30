## Simplified docker-compose.yml 
- The goal of this page is documenting how to setup a docker compose for development. We already saw some differences in the Dockerfiles between the two, but here it will be much more noticeable. Let's take a look at our the compose file for *development* (**note, this is a heavily simplified file, see repo for the real one**).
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
    1. During development we want to be able to see project changes as fast as possible.  To achieve this, this compose file extensively uses bind mounts (see [volumes](docs.docker.com/engine/storage/volumes/)).  In simple terms, a bind mount mirrors the local filesystem to the docker container filesystem. Bind mounts allow *hot reloading*, (i.e. won't need to rebuild our docker images every time to see changes).  
    2. The development compose is not pulling images from dockerhub, instead it builds them with the included Dockerfiles in the repo.  Unlike prod, it's expected you have the repo cloned.  Take note of the `target` attribute in the top level element `build`, that's to mark our build stage, `dev` which you saw in the Dockerfile breakdown.
    - In my opinion, building the prod images in docker compose is unneeded.  It's expected for images to be available on dockerhub, so I simply utilize a build script named `builder.bash` to assist in building and pushing dockerfiles.  Furthermore, this project will cover an automatic workflow e.g. commit code --> github actions --> build and push image to dockerhub automatically (you can even automate pulling in prod, with [watchtower](https://github.com/nicholas-fedor/watchtower), but that's out of scope here).  See github actions for how that works.

## Secrets Handling
- Recall the part about the compose being simplified? Well, the main thing I left out was the secrets management.  When we run this compose file, a lot of these components needs secrets to work properly.  Both compose files use secrets the exact same way, but `docker-compose-production.yml` has less stuff going on, so that's what I'll use to demonstrate the secrets.
- Just skim the file, don't try and understand it at first, I'll explain piece by piece.
```YAML
services:
  postgres:
    image: docker.io/danielfmorine/template:database-latest
    container_name: template-db
    restart: always
    environment:
      POSTGRES_USER_FILE: /run/secrets/POSTGRES_USER
      POSTGRES_PASSWORD_FILE: /run/secrets/POSTGRES_PASSWORD
      POSTGRES_DB: "postgres"
    ports:
      - "5432:5432"
    volumes:
      - type: volume
        source: postgres_data
        target: /var/lib/postgresql
    secrets:
      - POSTGRES_USER
      - POSTGRES_PASSWORD
  nginx:
    image: docker.io/danielfmorine/template:frontend-latest
    container_name: template-frontend
    restart: always
    ports:
      - "80:80"
  middleware:
    image: docker.io/danielfmorine/template:middleware-latest
    container_name: template-middleware
    restart: always 
    environment: # <---- EXAMPLE OF PLAINTEXT ENV VARS
      POSTGRES_HOST: template-db
      POSTGRES_DB: "postgres"
    ports:
      - "8000:8000"
    secrets:
      - POSTGRES_USER
      - POSTGRES_PASSWORD
# -------> secrets TOP LEVEL ELEMENT <-------
secrets:
  POSTGRES_USER:
    file: secrets/postgres_user
  POSTGRES_PASSWORD:
    file: secrets/postgres_password
volumes:
  postgres_data:
```
- First thing to understand is that the postgres db container needs some information for initalization, specfically, we provide 3 pieces of info:
    - POSTGRES_DB which names our database
    - POSTGRES_USER which names our user in the postgres db
    - POSTGRES_PASSWORD sets the login password for our user
    - POSTGRES_HOST is for the projects own usage, not for the container initalization.
- When I say initalization, I mean that these environment variables only matter when running the container for the first time.  Anyway, we have to supply this information somehow, we could just set environment variables in plain-text (we do for POSTGRES_HOST and POSTGRES_DB, but they aren't sensitive) in the docker-compose but that's a horrible idea.  So we use **secrets**.
- First, draw your attention to the `secrets` top level element (at the bottom of the file).  What this does is define two secrets that docker will manage for us. They are named POSTGRES_USER, and POSTGRES_PASSWORD.  **These are not environmenet varialbes**.
    - You'll notice the `file` scalar, pointing to secrets/postgres_password, this is a path relative to our compose file.  `file` means docker will the read the file contents and store them in the docker managed secret.
- So how do we use them now? We use the `secrets` service level element, for example:
```YAML

  postgres:
    < REMOVED STUFF FOR BREVITY >
    environment:
      POSTGRES_USER_FILE: /run/secrets/POSTGRES_USER
      POSTGRES_PASSWORD_FILE: /run/secrets/POSTGRES_PASSWORD
      POSTGRES_DB: "postgres"
    secrets:
      - POSTGRES_USER
      - POSTGRES_PASSWORD
```
- We put the names of our secrets under `secrets` and docker places them into /run/secrets/<secret_name> for us, as files.  Normally the postgres image asks directly for POSTGRES_PASSWORD and POSTGRES_USER as env vars.  However, it also supports using POSTGRES_USER_FILE and POSTGRES_PASSWORD_FILE, which we set to the filepaths of our secrets.  We need that, because docker managed secrets are just mounted files in /run/secrets.
- Note: This method is a slightly more secure compared to just making a .env file and loading it. This is because secrets in plain env vars can accidentally logged or exposed easier, though it's not an insecure approach.
- Example from docker docs:
```YAML
services:
  webapp:
    env_file: "webapp.env"
```
- Example from me:
```YAML
services:
  postgres:
    env_file: "postgres_secrets.env"
```
- You'll also notice that since our middleware is what handles and pulling strings from the DB, it needs our DB authorization access.  But we're not initalizing anything, so we can literally just provide the files and the python app reads them.  I emphasize the POSTGRES_USER_FILE and POSTGRES_PASSWORD_FILE are special env vars the postgres image supports.
    - I learned this information from reading the [postgres image documentation](https://github.com/docker-library/docs/blob/master/postgres/README.md), you should do that for your used based images.

## Basic compose commands
- Hopefully you know the basic compose from the guide I linked, but we can run two different files, the dev or the prod version.  Now, prod won't work because you don't have access to my private dockerhub account token.  However, dev will, if you set the secrets properly (covered in detail in the [Run page](link) and here).
- Running prod would be `docker-compose -f docker-compose-production.yml up -d`, that will daemonize compose and start up the containers.
- For dev, the default name is used, so we can just do `docker-compose up -d`.
## The end
- That pretty much covers compose, you should have an idea of how the dockerization process works with this app now.  You can either look into github actions for automatic pushing and building, or the step by step [how to run this program](link) guide.
