*This project has been created as part of the 42 curriculum by manandre.*

<div align="center">

# Inception

**A containerized web infrastructure built from scratch with Docker.**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)

</div>

---

## Description

Inception builds a small ecosystem of servers with Docker Compose. Each service runs in its own container, built from a **custom Dockerfile** (no ready-made images), and they communicate over a private network.

```
          HTTPS :443
Client ───────────────► NGINX (TLS) ──► WordPress + PHP-FPM ──► MariaDB
                             └────────── docker network ──────────┘
                     volumes: wordpress files · database data
```

## Design choices

- **Separation of concerns**: NGINX, WordPress and MariaDB in isolated containers
- **Security**: TLS only, port 443 is the single entry point, credentials kept in Docker secrets
- **Persistence**: data survives restarts through Docker volumes
- **Networking**: internal Docker network, no unnecessary ports exposed

## Comparisons

| Virtual Machines | Docker |
|---|---|
| Full OS per instance | Shares the host kernel |
| Heavier, slower startup | Lightweight, fast startup |
| Strong isolation | Process-level isolation |

| Secrets | Environment variables |
|---|---|
| Not exposed in plain text | Easier to use |
| Ideal for passwords and keys | Fine for non-sensitive config |

| Docker network | Host network |
|---|---|
| Isolated, internal DNS | Shares the host network |
| Safer, default for multi-container apps | Used for performance-critical cases |

| Docker volumes | Bind mounts |
|---|---|
| Managed by Docker, portable | Tied to the host filesystem |
| Recommended for production | Common in development |

## Instructions

**Prerequisites:** Docker, Docker Compose, `sudo`, and `manandre.42.fr` pointing to your host (add it to `/etc/hosts` locally).

1. Create `srcs/.env`:

```env
MYSQL_DATABASE=wpress_database
MYSQL_USER=wpress_user
WP_ADMIN_USER=masterUser
WP_EDITOR_USER=user
EDITOR_EMAIL=ole@editor.com
ADMIN_EMAIL=ola@admin.com
```

2. Create a `secrets/` folder at the project root with the password files.
3. Run `make` and open **https://manandre.42.fr**.

| Command | Description |
|---|---|
| `make` | Build images and start all services |
| `make up` / `make down` | Start / stop services |
| `make clean` | Remove containers and images |
| `make fclean` | Remove everything, including volumes and data |
| `make re` | Full rebuild |
| `make logs` | Follow logs (`log-db`, `log-wp`, `log-nginx` per service) |

## Resources

- [Docker documentation](https://docs.docker.com/)
- [NGINX documentation](https://nginx.org/)
- [WordPress documentation](https://pt-ao.wordpress.org/)
- [Inception guide](https://medium.com/@ssterdev/inception-guide-42-project-part-i-7e3af15eb671)

### AI usage

AI supported specific tasks: debugging `docker-compose.yml` and healthchecks, the NGINX TLS config, MariaDB init scripts, WP-CLI automation, secrets handling and reading container error logs. Every suggestion was reviewed, tested and understood before being used. All architectural decisions and responsibility for the project remain with the author.
