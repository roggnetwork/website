+++
title = 'Download'
aliases = ['/doc/download/']
+++

## Installation

### Pre-built Binaries

Download the [latest release](https://github.com/roggnetwork/rogg/releases/latest) for your platform:

```bash
curl -LO https://github.com/roggnetwork/rogg/releases/download/<version>/rogg-<version>-x86_64-linux.tar.gz
tar xzf rogg-<version>-x86_64-linux.tar.gz
```

Each release ships two binaries:

- `rogg-bgpd` - the BGP daemon
- `ggsh` - the gg shell, used to manage `rogg-bgpd`

The daemon used to be called `bgpggd`. For one release, a `bgpggd` binary still ships: it prints a notice and runs `rogg-bgpd`.

### From Source

Requires Rust.

```bash
git clone https://github.com/roggnetwork/rogg.git
cd rogg
make
```

Binaries land in `target/release/`.

### Docker

```bash
docker pull roggnetwork/rogg
```

The image used to be `roggnetwork/bgpgg`.

### Rust Library

See [Rust Library](https://docs.roggnetwork.com/library/).

## Quick Start

Create `rogg.conf`:

```
service bgp {
  asn 65000
  router-id 1.1.1.1
  listen-addr 0.0.0.0:179

  peer 192.168.1.1 {
    remote-as 65001
  }
}
```

Start the daemon (defaults to `/etc/rogg/rogg.conf`):

```bash
./rogg-bgpd --config rogg.conf
```

Use `ggsh` to query and manage the running daemon:

```bash
./ggsh show bgp summary
./ggsh show bgp routes
```

Or open an interactive session:

```bash
./ggsh
ggsh> show bgp summary
ggsh> exit
```

See the [docs](https://docs.roggnetwork.com/) for configuration, policy and the full ggsh reference.

## Docker

The image runs `rogg-bgpd` with `/etc/rogg/rogg.conf`. Run with defaults:

```bash
docker run -d --name rogg -p 179:179 roggnetwork/rogg
```

Use a config file:

```bash
docker run -d --name rogg -p 179:179 \
  -v $(pwd)/rogg.conf:/etc/rogg/rogg.conf \
  roggnetwork/rogg
```

Use `ggsh` against the container:

```bash
docker exec rogg ggsh show bgp summary
docker exec rogg ggsh show bgp routes
```

For two peered routers, use the [compose file](https://github.com/roggnetwork/rogg/blob/master/docker/docker-compose.yml):

```bash
curl -LO https://raw.githubusercontent.com/roggnetwork/rogg/master/docker/docker-compose.yml
docker compose up -d
docker exec rogg1 ggsh show bgp summary
```
