Docker-Logstash
===

> This image is retired. The files and commands below are for historical reference only.
> For a current alternative, see the [NetFlow migration notes](https://github.com/yeasy/docker-compose-files/tree/master/elk_netflow).

Docker images for the logstash.


# Historical tags and Dockerfiles

* [`latest` (latest/Dockerfile)](https://github.com/yeasy/docker-logstash/blob/master/Dockerfile)
* [`1.5` (latest/Dockerfile)](https://github.com/yeasy/docker-logstash/blob/1.5/Dockerfile)

For more information about this image and its history, please see the relevant manifest file in the [`yeasy/docker-logstash` GitHub repo](https://github.com/yeasy/docker-logstash).

# What is docker-logstash?
Docker image with logstash installed. The image is built based on [logstash 1.5](https://hub.docker.com/_/logstash).

# Original usage
Historical image: [yeasy/logstash](https://hub.docker.com/r/yeasy/logstash).


## In Dockerfile
```sh
FROM yeasy/logstash:latest
```

## Local Run
```sh
$ docker run -it --rm -v "$PWD":/config-dir yeasy/logstash logstash -f /config-dir/logstash.conf
```

# Which image is based on?
The image is based on official `logstash:1.5`.

# What has been changed?

## add useful plugin
Add the netflow plugin
