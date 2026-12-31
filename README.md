# Forever

A Linux dev machine in the cloud, for a friend who is learning to code. It runs in its own container on a server that also hosts live projects, and is kept separate from them.

She can use it from any laptop, in a browser tab or over SSH.

## How it fits together

```
        Browser                     SSH
           |                         |
   Cloudflare login              port 2222
      and tunnel                 key only
           |                         |
           v                         v
+------------------- VPS -------------------+
|                                           |
|  Live projects  X  "forever" container    |
|  in Docker         Ubuntu 24.04           |
|                    code-server, Caddy,    |
|                    Docker, Node, Python   |
+-------------------------------------------+
```

- **Incus** runs the container, with its own memory limit and nightly snapshots.
- **Firewall rules** block traffic between the container and the live projects. If they fail to load at boot, the container stays off.
- **Cloudflare Access** is the login for the browser editor, so no web port is opened for it.

## What is in this repo

| Path | What it holds |
|---|---|
| `host/` | Scripts for the server: disk, firewall, Incus, health check and undo |
| `container/` | The script that sets up the tools inside the container |
| `tests/` | Checks for the container, its isolation and the scripts |
| `practice/` | The Lima config for a practice VM |
| `docs/` | The plan, decisions, progress and guides |

## Where to start reading

- [About this machine](docs/about-this-machine.md): the whole project in simple words
- [Plan](docs/plan.md): the design and why each part was chosen
- [Decisions](docs/decisions.md): what was decided, and the reasons
- [Containers](docs/containers.md): running Redis, Postgres and MongoDB on the machine
- [Progress](docs/progress.md): what is done and what is next

## Trying it

The scripts format a disk and change firewall rules, so try them in a practice VM first. [Progress](docs/progress.md) has the commands to build one with Lima.

These tests use a mock of Incus and need no VM:

```bash
python3 tests/incus-replay.py
```
