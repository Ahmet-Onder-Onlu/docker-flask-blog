# Dockerised Blog

A minimal blog built with Flask and PostgreSQL and run with Docker Compose. It demonstrates a multi-container setup with a custom network, a persistent volume and configuration through environment variables. The interface is in Turkish.

## Features

- Create posts with a username, title and content
- Find posts by username
- Data persists between container restarts

## Running

Requires Docker with Docker Compose.

```bash
git clone https://github.com/Ahmet-Onder-Onlu/docker-flask-blog.git
cd docker-flask-blog
docker compose up -d --build
```

Open http://localhost:5000. If the database was not ready on the first start, run `docker compose restart web`.

Stop the application with `docker compose down`. Add `-v` to delete the stored posts as well.

## Services

| Service | Image | Port |
|---|---|---|
| `web` | Built from the `Dockerfile` (Flask with Gunicorn) | 5000 |
| `db` | `postgres:17.5` | 5400 on the host |

The credentials in `compose.yaml` are development defaults. Change them before using the project anywhere else.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md). Released under the [MIT License](LICENSE).
