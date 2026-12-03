# Tiny HTTP service

A small Python HTTP service with no third-party dependencies. It exposes `GET /health` and `GET /hello`.

## Run it

You need Docker with the Compose plugin. From this directory, run:

```sh
docker compose up --build
```

Open <http://localhost:8000/hello>. To stop it, press `Ctrl+C`. Compose restarts the container if its process exits; the health check polls `/health` every 10 seconds.

If port 8000 is already in use, start it on another local port, for example `HOST_PORT=18000 docker compose up --build` (PowerShell: `$env:HOST_PORT=18000; docker compose up --build`), then use <http://localhost:18000/hello>.

## Check health

```sh
curl -i http://localhost:8000/health
docker compose ps
```

The endpoint returns HTTP 200 and `{"status":"ok"}`. In `docker compose ps`, wait for the service state to show `healthy`.

## Tests

With Python 3.12 or later installed, run `python -m unittest -v`. The tests exercise the health response, hello response, and unknown-path response.

## One thing I would change

For a real service, I would add structured logs and request metrics so an operator can distinguish a process that is merely alive from one that is handling requests well.
