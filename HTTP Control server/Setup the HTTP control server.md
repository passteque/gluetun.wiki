# Setup

A built-in HTTP server listens on port `8000` to modify the state of the container.

To access it, simply map the ports for the container `-p 8000:8000/tcp` and set up `EXTRA_SUBNETS` accordingly.
