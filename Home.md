# Agentic Engineering

Infraestructura de desarrollo y laboratorio de AI para Deacero.

- [GitHub](https://github.com/deagentic/agentic-engineering)
- [Discussions](https://github.com/orgs/deagentic/discussions)

---

## Servidor: 192.99.38.188 (ns502317)

| Spec | Valor |
|------|-------|
| OS | Ubuntu 22.04 (kernel 5.15) |
| CPU | 8 cores |
| RAM | 32 GB |
| Disco | 438 GB (163 GB usados, 40%) |
| IP | 192.99.38.188 |

### Acceso SSH

```bash
ssh ubuntu@192.99.38.188
```

Usuarios del sistema: `ubuntu`, `dev1`, `dev2`

### Claves SSH (GitHub)

| Host alias | Clave | Autentica como |
|------------|-------|----------------|
| `github.com` (default) | `~/.ssh/id_ed25519` | **coagente** |
| `github.com-karimtouma` | `~/.ssh/id_ed25519_karimtouma` | **karimtouma** |
| `github.com-coagente` | `~/.ssh/id_ed25519` | **coagente** |

Tambien hay acceso a Bitbucket via `~/.netrc` (ktouma@deacero.com).

### Software instalado

| Tool | Version |
|------|---------|
| Node.js | v20.19.5 |
| npm | 10.8.2 |
| Python | 3.10.12 |
| Docker | 28.5.2 |
| Docker Compose | v2.40.3 |
| Git | 2.34.1 |
| Anaconda | 2023.03 |
| code-server | multi-instancia |

### Estructura del servidor

```
/home/ubuntu/
├── deacero/code/          # 645 repos de Bitbucket (47 proyectos)
├── squit/                 # SQUIT - busqueda semantica SQL (GitHub)
├── workspace/
│   ├── cookie-cutter/     # Template base web
│   ├── deacero/           # Workspace Deacero
│   └── knowledge/         # Base de conocimiento
├── docker/
│   └── nginx-proxy/       # Reverse proxy + ACME
├── Cline/                 # Cline AI rules & workflows
├── .claude/               # Claude Code config
└── anaconda3/             # Anaconda Python
```

---

## Servicios

### code-server (3 instancias)

| Instancia | Usuario | Puerto | Dominio |
|-----------|---------|--------|---------|
| Principal | ubuntu | 8080 | code.touma.io |
| Dev | dev1 | 8081 | dev.touma.io |
| Workspace | dev2 | 8083 | workspace.touma.io |

Gestionado por systemd (`code-server@{ubuntu,dev1,dev2}.service`). Nginx hace reverse proxy en puerto 80.

### Docker containers

| Container | Imagen | Puerto | Estado |
|-----------|--------|--------|--------|
| hola-mundo-web | cookie-cutter-web | 80 (interno) | Up |
| nginx-proxy | nginxproxy/nginx-proxy | 8082 -> 80, 8443 -> 443 | Up |
| nginx-proxy-acme | nginxproxy/acme-companion | - | Up |

### nginx-proxy (Docker)

Reverse proxy automatico con ACME/Let's Encrypt. Configurado en `~/docker/nginx-proxy/docker-compose.yml`. Los containers que expongan `VIRTUAL_HOST` se rutean automaticamente.

### Gemini (Antigravity Server)

Extension de VS Code / code-server corriendo en `~/.antigravity-server/`. Language server activo.

---

## Repositorios Bitbucket: 645 repos clonados

Clonado el 12 Feb 2026. **645 repos, 0 fallos**, organizados en 47 proyectos bajo `~/deacero/code/`.

| Proyecto | Repos | | Proyecto | Repos |
|----------|------:|-|----------|------:|
| DTECH | 138 | | MANAF | 90 |
| DAFA | 63 | | CDS | 43 |
| DYA | 42 | | SAP | 40 |
| MES | 21 | | FIS | 15 |
| SCD | 15 | | ONEP | 15 |
| SWFTY | 14 | | LOOKCORE | 11 |
| MID | 10 | | WC | 10 |
| DART | 9 | | LGL | 8 |
| COM | 7 | | FO | 6 |
| GC | 6 | | IN | 6 |
| SAPI | 6 | | CON | 5 |
| EAPI | 5 | | SEG | 5 |
| ARE | 4 | | ATL | 4 |
| KYK | 4 | | PAPI | 4 |
| SUS | 4 | | DEAC | 3 |
| MANAC | 3 | | OCM | 3 |
| ODS | 3 | | RDES | 3 |
| SFDC | 3 | | WT | 3 |
| DYGP | 2 | | MAR | 2 |
| SGD | 2 | | CAPI | 1 |
| CMN | 1 | | COMSAND | 1 |
| DIN | 1 | | FYA | 1 |
| OP | 1 | | PDT | 1 |
| RRHH | 1 | | | |

---

## SQUIT

Busqueda semantica en 5.7M objetos SQL legacy de Deacero.

- **Repo**: https://github.com/grupodeacero/squit
- **Ubicacion en servidor**: `~/squit/`
- **Remote**: `git@github.com-karimtouma:grupodeacero/squit.git` (usa clave karimtouma)

### Servicios (docker-compose.yml)

| Servicio | Dockerfile | Puerto | Perfil |
|----------|-----------|--------|--------|
| squit-client | Dockerfile | - | default |
| squit-cli | Dockerfile.cli | - | `cli` |
| squit-dev | Dockerfile.dev | 8888 (Jupyter) | `dev` |
| squit-mcp | Dockerfile.mcp | 8000 | `mcp` |

### Requisitos

- Credenciales GCP (`credentials.json`)
- Archivo `.env` (ver `.env.template`)

### Uso

```bash
# Cliente por defecto
docker compose up squit-client

# CLI interactivo
docker compose --profile cli run squit-cli

# Jupyter para desarrollo
docker compose --profile dev up squit-dev

# MCP Server para LLMs
docker compose --profile mcp up squit-mcp
```
