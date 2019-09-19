# Building the project

Clone the project.

```bash
git clone --recursive https://github.com/progressive-identity/alias-js
cd alias-js
```

## Build using Docker

If you do not want to install any dependencies to your host system, we provide a
Docker image to build the project

```bash
# build the Docker image to build the project
make build-docker-builder

# build the project
make build-inside-docker
```