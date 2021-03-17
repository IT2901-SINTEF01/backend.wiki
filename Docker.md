## Docker

We build docker images in the continuous integration pipeline (actions) which can be spun up very quickly on your computer (or a server!). As of now, it only publishes release images.

### Downloading and running the docker image

You will need Docker installed for this.

Run the following two commands to run the server locally – exposed on port 5000 over HTTP.

You can also select the build to run based on the tags [here](https://github.com/orgs/IT2901-SINTEF01/packages/container/package/backend).
```bash
docker run -p 5000:80 ghcr.io/it2901-sintef01/backend:latest
```

You will also need to add `-e` with the applicable environment variables (specified in README).