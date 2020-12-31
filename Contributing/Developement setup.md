This document describes how to setup your development environment to contribute to this program.

## Using VSCode and Docker

That should be easier and better than a local setup, although it might use more memory if you're not on Linux.

The repository .devcontainer [readme document](https://github.com/qdm12/gluetun/tree/master/.devcontainer#development-container) explains its setup.

## Local installation

1. Install [Go](https://golang.org/dl/)
1. Install [Git](https://git-scm.com/downloads)
1. Download the dependencies

    ```sh
    go mod download
    ```

1. Install [golangci-lint](https://github.com/golangci/golangci-lint#install)
1. You might want to use an IDE such as VSCode with the [Go extension](https://marketplace.visualstudio.com/items?itemName=golang.go)
1. You might want to install [Docker](https://www.docker.com/products/docker-desktop) to build and run the image.

## Next steps

Go to the [development commands document](Developement-commands)
