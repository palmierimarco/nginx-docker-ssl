# nginx-docker-ssl

Simple example repo to run an Nginx webserver inside Docker with HTTPS (self-signed certificate).

## Overview

This repository contains a minimal configuration to serve static content over HTTPS using Nginx inside a Docker container.

- `compose.yml` — docker-compose-style file that defines the `webserver` service.
- `nginx.conf` — minimal Nginx configuration pointing to the SSL certificate and static html root.
- `html/index.html` — example static page.
- `ssl/` — intended location for the TLS certificate and key (not committed).

## Prerequisites

- Docker installed (and `docker` daemon running)
- `docker compose` available
- `openssl` (only required if you want to generate self-signed certificates locally)

## Generating a self-signed certificate (quick)

Run these commands from the repository root to generate a certificate and private key into the `ssl/` folder:

```bash
mkdir -p ssl
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout ssl/nginx-selfsigned.key \
  -out ssl/nginx-selfsigned.crt \
  -subj "/C=US/ST=State/L=City/O=Organization/OU=Org/CN=localhost"
```

This creates:

- `ssl/nginx-selfsigned.crt` — the certificate
- `ssl/nginx-selfsigned.key` — the private key

The `nginx.conf` provided expects exactly these filenames under `/etc/nginx/ssl` (mapped from the repo `ssl/` folder).

Note: browsers will show a warning for a self-signed cert. For production use obtain a certificate from a trusted CA (Let’s Encrypt, etc.).

## Run (recommended quick start)

### Option A — Run with the official `nginx:alpine` image (no local image build required):

1. Edit `compose.yml` and change `image: webserver-docker` to `image: nginx:alpine`.
2. Start with docker compose:

```bash
docker compose up -d
```

This will bind port `443` on the host (as defined in `compose.yml`) and mount the files from the repository into the container.

### Option B — Build a local image named `webserver-docker` (if you prefer a Dockerfile):

Create a `Dockerfile` in the repo root (example):

```Dockerfile
FROM nginx:alpine
COPY nginx.conf /etc/nginx/nginx.conf
COPY html/ /usr/share/nginx/html/
```

Then build and run with compose (the `compose.yml` in this repo expects an image named `webserver-docker`):

```bash
docker build -t webserver-docker .
docker compose up -d
```

### Option C — Run quickly without compose:

```bash
docker run --rm -p 443:443 \
  -v "$PWD/html":/usr/share/nginx/html:ro \
  -v "$PWD/nginx.conf":/etc/nginx/nginx.conf:ro \
  -v "$PWD/ssl":/etc/nginx/ssl:ro \
  nginx:alpine
```

## Verify

Open https://localhost/ in your browser (you will need to accept the self-signed certificate). Or curl to verify quickly:

```bash
curl -k https://localhost/
```

## Notes & Troubleshooting

- If port 443 is already in use, stop the service using it or change the exposed port mapping in `compose.yml`.
- Ensure the `ssl/` directory contains the files `nginx-selfsigned.crt` and `nginx-selfsigned.key` as shown above.
- If you modify `nginx.conf`, restart the container to apply changes.

## Next steps (suggestions)

- Replace the self-signed cert with a Let's Encrypt certificate for production.
- Add a `Dockerfile` and `build` configuration to `compose.yml` if you want the repo to be fully buildable via compose.
- Add automated tests or a small health-check endpoint.

---

If you'd like, I can also:

- Add a `Dockerfile` and update `compose.yml` to build automatically.
- Add a small script to create certs and set secure permissions.

File locations:

- `compose.yml`
- `nginx.conf`
- `html/index.html`
- `ssl/` (target for cert/key)

Enjoy!
