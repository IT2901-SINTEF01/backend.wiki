## Docker

We build docker images in the continuous integration pipeline (actions) which can be spun up very quickly on your computer (or a server!). As of now, it only publishes release images.

### Downloading and running the docker image

You will need Docker installed for this.

Run the following two commands to run the server locally – exposed on port 5000 over HTTP.
```bash
docker pull ghcr.io/it2901-sintef01/backend:latest
docker run -p 5000:80 ghcr.io/it2901-sintef01/backend:latest
```