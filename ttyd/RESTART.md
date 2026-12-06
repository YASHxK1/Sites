# Restart ttyd from scratch

Stops the container, deletes the image, and rebuilds it. Anything installed or
created inside the container (`/home/terminal`, packages, files) is lost.

## Quick reset

```bash
cd ~/Apps/Sites/ttyd
docker compose down
docker image rm sites-ttyd
docker compose up -d --build
```

Then open <http://localhost:10000> and log in with `admin` / `localdev`.

## One-liner

```bash
cd ~/Apps/Sites/ttyd && docker compose down && docker image rm -f sites-ttyd && docker compose up -d --build
```

## If something is stuck

```bash
docker compose down --rmi local --volumes --remove-orphans
docker compose up -d --build
```

Check status and logs:

```bash
docker compose ps
docker compose logs -f
```

## Changing the login

The credential is baked into `Dockerfile`. Edit the `-c` value in the `CMD`
line, then run the quick reset above:

```dockerfile
CMD ["sh", "-c", "exec ttyd -i 0.0.0.0 -p \"${PORT:-10000}\" -c \"${TTYD_CREDENTIAL:-admin:localdev}\" -W bash"]
```

> Local use only. The default password is in the image in plain text; do not
> publish or deploy this image without overriding `TTYD_CREDENTIAL`.
