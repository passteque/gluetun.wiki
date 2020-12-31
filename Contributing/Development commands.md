Once your [development setup](Development-setup) is complete, you have the following commands available.

- Test the code: `go test ./...`
- Lint the code `golangci-lint run`
- Build the Docker image (tests and lint included): `docker build -t qmcgaw/gluetun .`
- Run the Docker container: `docker run -it --rm --cap-add=NET_ADMIN -e OPENVPN_USER=test -e OPENVPN_PASSWORD=test qmcgaw/gluetun`

Other useful commands:

- Update all servers information: `go run cmd/gluetun/main.go update -help`

Now have a look at the [guidelines](Developement-guidelines) to know where to start coding.
