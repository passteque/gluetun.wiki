# Docker image

![Visitors count](https://visitor-badge.laobi.icu/badge?page_id=gluetun.faq.dockerimage)

If you use the default `qmcgaw/private-internet-access` image, you are technically using the Docker image with the `:latest` tag.
If it happens to be **broken**, this page is for you.

## Release tag

[Multiple releases](https://github.com/qdm12/private-internet-access-docker/releases) are made through time when the image is considered stable.

ℹ️ [List of image tags](https://hub.docker.com/r/qmcgaw/private-internet-access/tags?page=1&ordering=last_updated)

Each time a Github release is made, an associated Docker image tag is made, for example a `v3.1.0` release produces the image `qmcgaw/private-internet-access:v3.1.0`.

You can thus use one of these image tags if `:latest` doesn't work for you. Also, don't forget to create an issue for it 😉

## Build the image from a Git commit

1. Install [Git](https://git-scm.com/), test it's here with `git version`
1. Find a [commit](https://github.com/qdm12/private-internet-access-docker/commits/master) you want to build for, in example `095623925a9cc0e5cf89d5b9b510714792267d9b`
1. Build the image

    ```sh
    docker build -t qmcgaw/private-internet-access https://github.com/qdm12/private-internet-access-docker.git#095623925a9cc0e5cf89d5b9b510714792267d9b
    ```

1. You can now use `qmcgaw/private-internet-access` which is the image you just built.
