# Run a authorization server

This guide explains how to install your own authorization server with Docker. It
is a very basic implementation, whose purpose is to be the reference design for
others.

First, [get the project and build it](building).

Then, build the necessary Docker images.

```bash
make build-docker
```

Create the file `docker-compose.yml` with the following content, or download it from [here][docker-compose].

```yaml
version: "2"

services:
    provider.alias:
        image: alias/provider
        ports:
            - "8080:80"

        links:
            - redis.provider.alias
            - processor.provider.alias

        volumes:
            - config:/config

    processor.provider.alias:
        image: alias/processor
        volumes:
            - config:/config

    redis.provider.alias:
        image: redis
        volumes:
            - redis:/data
        command: redis-server --appendonly yes

volumes:
    config:
    redis:
```

Then start the server with Docker Compose.

```bash
docker-compose up
```

Your authorization server will listen on port 8080.

[docker-compose]: https://github.com/progressive-identity/proposal-2/blob/master/provider/docker-compose.yml