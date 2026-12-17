+++
title = "Running Kannich"
weight = 1
+++

## The Kannich wrapper scripts
Kannich comes with wrapper scripts for MacOS/Linux and Windows. See the [quick start](@/docs/quick-start.md) for how to get them. We recommend adding these scripts to your project and commiting them to your repository right next to the `.kannichfile.main.kts`, so all team members can run the same pipelines. They are also needed in some CI systems, so having them in the repository is a good idea.

## Running Locally
To run Kannich locally, use the wrapper script for your operating system. On Linux/MacOS: 

```bash
./kannichw <execution>
```

And on Windows:

```ps1
.\kannichw.ps1 <execution>
```

You need a Docker daemon running to run Kannich locally. The wrapper scripts will download the Kannich image, prepare a cache volume and then start kannich in a container. Your local checkout will be mounted into the container. Note that Kannich is built in a way that modifications that occur in the container will not be reflected on the host. So for example, if you happen to modify or delete some files of your checkout in the `.kannichfile.main.kts`, your files on the host will remain untouched. The only exception is if you use the `artifacts` functionality - all artifacts will be copied back to the host when Kannich exits. 

### The Cache
Kannich uses caching extensively to speed up the build process. By default, the Kannich wrapper will create a Docker volume named `kannich-cache` and mount it to the container. If the volume already exists, Kannich will reuse it. The cache is used to store downloads and dependencies. It is safe to delete the cache volume at any time if you want to free up space or if you want to start over. It is also possible to store the cache in a local directory by setting the `KANNICH_CACHE_DIR` environment variable. If this is set, the wrapper will use this directory rather than a Docker volume. However, using the volume has better performance and less chance to do _interesting_ things on Windows, so usually you will want to use the volume over the local folder.


## Running in CI
Running Kannich in CI is pretty much the same as running locally. You will need a Docker daemon running in your CI environment, and then you can run the wrapper script exactly like you can locally. This way you know that the build will work exactly the same way in CI as it does locally (at least for the parts that are not environment-specific). However, most CI systems have their own caching mechanism and so a bit of extra work is needed to integrate Kannich with them. 

### CI system flavors
There are two main flavors of CI systems - systems that run CI executions in containers (e.g. GitLab, CircleCI, Woodpecker CI) and systems that run CI executions in VMs (e.g. GitHub Actions, Bitbucket Pipelines, TravisCI). There are also systems that allow both (Jenkins, TeamCity). In general, you could use the wrapper scripts everywhere. However, on container native systems it can be worthwile using the Kannich image directly without going through the wrapper as this avoids firing up a second docker container to run the wrapper.

### GitHub Actions

The easiest way to run Kannich on GitHub Actions is to use the [kannich-action](https://github.com/derkork/kannich-action). It handles cache setup, permissions and running your executions in one step.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # always pin actions to a SHA hash to mitigate against supply chain attacks
      - uses: actions/checkout@34e114876b0b11c390a56381ad16ebd13914f8d5 # v4

      - uses: derkork/kannich-action@4c72ee1cd8280bca530e66eb060f7716dbc8ff3b # v1.1.0
        with:
          image: derkork/kannich@sha256:7a2d1515c319af986d5b641ba39b4891d46d786bd8dbfbe2a9ea1e65cdfb08d2 # 0.12.1-0.10.1
          executions: |
            build
            test
```

You can pass additional environment variables to Kannich using the `env` input:

```yaml
      - uses: derkork/kannich-action@4c72ee1cd8280bca530e66eb060f7716dbc8ff3b # v1.1.0
        with:
          image: derkork/kannich@sha256:7a2d1515c319af986d5b641ba39b4891d46d786bd8dbfbe2a9ea1e65cdfb08d2 # 0.12.1-0.10.1
          executions: build
          env: |
            SOME_VARIABLE=some-value
            SOME_SECRET=${{ secrets.MY_SECRET }}
```

See the [kannich-action README](https://github.com/derkork/kannich-action) for a full list of inputs.

### Forgejo Actions

On Forgejo Actions, use the [kannich-forgejo-action](https://github.com/derkork/kannich-forgejo-action). It works like the GitHub action, but instead of going through `kannichw` it runs Kannich in a step that uses the Kannich image directly. This avoids starting a container from inside the job, and the image stays cached on the runner after the first pull. The action restores and saves Kannich's cache with the runner's built-in cache, so no extra setup is needed for that.

```yaml
jobs:
  build:
    runs-on: docker
    steps:
      # always pin actions to a SHA hash to mitigate against supply chain attacks
      - uses: https://github.com/actions/checkout@34e114876b0b11c390a56381ad16ebd13914f8d5 # v4

      - uses: https://github.com/derkork/kannich-forgejo-action@4f9aa4e350d4360cf201705160ad816a806cc0a3 # v1.1.0
        with:
          image: derkork/kannich@sha256:7a2d1515c319af986d5b641ba39b4891d46d786bd8dbfbe2a9ea1e65cdfb08d2 # 0.12.1-0.10.1
          executions: |
            build
            test
```

Forgejo resolves short action names like `actions/checkout` against the instance's own action mirror, not against GitHub, so use full URLs for actions hosted on GitHub.

The runner needs a bit of configuration that a workflow can't provide itself:

- **Privileged containers.** Kannich needs overlay mounts, so the runner must start containers privileged. Set `privileged: true` in the `container:` section of the runner's config file. Setting `--privileged` in the workflow's `container.options` doesn't work, the runner ignores it.
- **Docker backend.** The job has to run in a container (a runner label like `docker:docker://node:24`), because the action's Kannich step is a `docker://` step. Labels that run on the host or in LXC don't support that.
- **Node.js in the job image.** The cache steps are JavaScript actions. The usual job images (`node:*`, the `ubuntu-*` images from catthehacker) have it.

The cache directory lives inside the workspace (`.kannich-cache` by default), because that is the only directory the Kannich step shares with the job. See the [kannich-forgejo-action README](https://github.com/derkork/kannich-forgejo-action) for a full list of inputs.

### GitLab CI

Here is an example of how to run Kannich in GitLab CI:

```yaml
# Pulls the image. To minimize the attack surface of supply chain attacks, we recommend using the @sha256:... form of 
# the image reference. If you don't like that, we recommend using the tag form over "latest", so you know which version
# of the image you are using. We also recommend using the dependency proxy built into GitLab as this speeds up pulls 
# and prevents issues with Docker Hub rate limits.
image: 
  # Recommended way: use the dependency proxy + @sha256:...
  name: $CI_DEPENDENCY_PROXY_GROUP_IMAGE_PREFIX/derkork/kannich@sha256:7a2d1515c319af986d5b641ba39b4891d46d786bd8dbfbe2a9ea1e65cdfb08d2 # 0.12.1-0.10.1
  
  # You can also use a tag:
  # name: $CI_DEPENDENCY_PROXY_GROUP_IMAGE_PREFIX/derkork/kannich:{{ version(module="kannich-builder-image") }}
  
  # If you don't want to use the dependency proxy, you can use this instead (works also with @sha256:...):
  # name: derkork/kannich:{{ version(module="kannich-builder-image") }}
  
  # This disables Kannich's default entrypoint - it is necessary, so GitLab can do its own things before Kannich starts.
  entrypoint: [""]

# Cache setup. This allows us to make Kannich's cache available to all jobs, and also to reuse it between builds.
cache:
  - key: kannich
    paths:
      - .gitlab-cache  
      
# We need to set up a few variables, so Kannich integrates nicely with GitLab.
variables:
  # This tells Kannich, where Gitlab has checked out the project.
  KANNICH_PROJECT_DIR: $CI_PROJECT_DIR
  
  # This tells Kannich, where the cache should be stored. Note how it refers to the cache directory we created above.
  KANNICH_CACHE_DIR: $CI_PROJECT_DIR/.gitlab-cache
  
  # Fastzip speeds up GitLabs cache compression by a lot. It is strongly recommended for builds that use Kannich.
  FF_USE_FASTZIP: "true"
  CACHE_COMPRESSION_LEVEL: "fastest"

test:
  variables:
    # These will be available in Kannich using the `getEnv` function.
    SOME_VARIABLE: "some value"
  script:
    # This is the entrypoint that Kannich uses and we use it to start a particular execution.
    - /kannich/scripts/entrypoint.sh <execution>
```



