

# GitHub Actions
- Basically, GH Actions is a way to automatically perform tasks when certain things happen on your repo.  The most common use case I see is auto-building binaries daily so users get the latest code changes.  In our case, we want it to automatically update our docker images on docker hub.  
- The first step is making a file at `.github/workflows/<name>.yml`.  I'll show what my docker-image.yml looks like later.

- GitHub Actions has a hierarchial structure of:
    - Workflows
        - Jobs
            - Steps
                - **Actions** (easy to reuse scripts we can and will grab from github)/**Scripts** (e.g. defined with the `run` sequence.)
    - Generally **1 yml file = 1 workflow**, and **jobs** run in parallel while **steps** run in sequence. More details available on githubs [documentation](https://docs.github.com/en/actions). 
- In case you're still unfamiliar with [YAML (Yet Another Markup Language)](https://www.yaml.info/learn/index.html)
    - A quick mental shorthand: **scalars** are literals, **sequences** are lists, and **mappings** are objects (if those terms are unfamiliar, ignore this). Mappings can contain mappings and sequences.
    - Also, if you know JSON it can be conceptually helpful to convert [YAML to JSON](https://jsonformatter.org/yaml-to-json)

- Here's a high level overview of the github action for automatically pushing, tagging, and building images.
    1. Set up the `name:` scalar and `on` mapping.  The `on` mapping lets you set up **events**, that trigger workflows.  We limit the branches it affects with the `branch` sequence (doesn't look much like a sequence, but it uses flow style syntax, covered in the YAML Guide).
    2. Now set set up `jobs` sequence, in this case we just have one for building.
    3. The `runs-on` scalar tells us what runner to use, i.e. what environment our job does stuff.
    4. Now the actual work can happen in our `steps` sequence.  Each entry in the steps sequence should have a `name` and `uses` scalar or `run` scalar. Note: \| marks multiline scalars.  I use both, for logging into DockerHub and checking out the code from git, I use actions (with `uses`).  For building and pushing images, I use `run`.
    5. For example, the `run` scalar contains bash code for building, tagging (with a git hash), and pushing all the docker images.
- So here's the actual file, `.github/workflows/docker-image.yml`

```YAML
name: Docker Build and Push Image 
on:
  push:
    branches: [ "master" ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v7
    - name: Log in to DockerHub
      uses: docker/login-action@v4
      with:
        username: ${{ secrets.DOCKER_USER }}
        password: ${{ secrets.DOCKER_PASS }}
    - name: Build And Push Images
      run: |
        # Build, tag, and push.  
        # Multiple images will show in DockerHub, but they have the same digest (hash), so extra space is not consumed.
        PREFIX="docker.io/${{ secrets.DOCKER_USER }}"/template
        POSTFIX="$(git log --format=%H -1)"
        NAME="frontend"; docker buildx build --target prod -t "$PREFIX:$NAME-$POSTFIX" -t "$PREFIX:$NAME-latest" --push ./$NAME
        NAME="middleware"; docker buildx build --target prod -t "$PREFIX:$NAME-$POSTFIX" -t "$PREFIX:$NAME-latest" --push ./$NAME
        NAME="database"; docker buildx build -t "$PREFIX:$NAME-$POSTFIX" -t "$PREFIX:$NAME-latest" --push ./$NAME
```

- One note, the `--push ./$NAME` snippet works because the directories I choose for my build context happen to have the same name as the images, frontend, middleware, and database. Any directory for build context could be placed at the end, build context is the final arg of docker buildx build.
- `-t` for tag, we use it twice because want to tag the image with latest and the git hash (for if we need to refer to it later, when it's no longer the latest version)
- `--target` because we use multi-stage images, and we want prod if we're pushing to dockerhub, as explained in the docker parts of the wiki.

### Secrets?
- You're probably wondering what the ${{ }} is (i've seen them called double brackets / handlebars).  They are github actions specific expressions, which grab data from github.  Setting secrets on github and accessing them with the notation above is just a matter of following [this](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets).
- Now, I've neglected to mention this, but it's useful to test our github action locally so we don't have to actually push to master to test it.  
- We can test things locally with `act`, it's available as a standalone binary, but if your repo doesn't package it, you can install as a gh-cli extension (which is what I do in most cloud vm`s). All is explained on [their site](https://nektosact.com/installation/index.html), there are also some [builds here](https://github.com/nektos/act/releases/)
- Anyway, we don't need to know much about act to use, just navigate to your repo folder (not the dir where your action is, go to **the repo root**).
- Then run `act`.  Now you'll see that it attempts to run and fails to login to dockerhub, because we didn't set up our secrets.  We supply secrets to act directly instead of using github (obviously). So, supply it with a file, I usually call it secrets.env, which contains key value pairs of secrets (in this case, set DOCKER_USER and DOCKER_PASS).
- **Don't set DOCKER_PASS, to your actual password**. Make a token which can be revoked much easier, and is more granular.  Do it with [this](https://docs.docker.com/security/access-tokens/personal-access-tokens/). 
- Once that's setup, `make to sure to add secrets.env to your .gitignore`.  If you commit secrets to your repo, it's not trivial to remove them, so get it right the first time.
    - If you do commit them to your repo, use [this](https://medium.com/@auios/how-to-remove-secrets-from-git-history-c6f08f78f89b).  If you don't understand this (I don't), then make a new repo, only way to be sure. There are advanced crawlers that will automatically browse online for secrets in repos.

- Assuming secrets.env is in the same dir as the workflows, do `act --secret-file ./github/workflows/secrets.env`.  Now you can use those secrets as if you had set them up in github, pretty useful. 
## Closing notes
- And with that, you're ready to go forth and use github actions.  If you haven't yet, try [running this project for real](link) to get a feel for using docker.
