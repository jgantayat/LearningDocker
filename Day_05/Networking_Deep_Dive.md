# Docker — Day 4: Networking Deep Dive

> **Goal for today:** Understand how containers talk — to each other, to the host, and to the outside world. You'll learn the network drivers, why user-defined bridge networks with automatic DNS are the everyday workhorse, how port mapping actually works under the hood, the tools to debug networking, the security posture to adopt, and finally **Docker Compose**, which ties the whole week together into a multi-container app.
>
> **Time budget:** ~40 min theory → ~90 min hands-on → ~30 min review and notes.
>
> **Prerequisite:** Days 1–3 complete. You'll reuse the port mapping (`-p`) from Day 1, the images you built on Day 3, and the Postgres-with-a-volume pattern from Day 3 (Compose will orchestrate exactly that).
>
> **Note:** This guide follows your instructor's lecture outline section-for-section, so you can read along with the class.

---

## Table of Contents

1. [Networking Fundamentals](#1-networking-fundamentals)
2. [Docker Network Types](#2-docker-network-types)
3. [Working With Networks](#3-working-with-networks)
4. [Deep Dive: Bridge Networks](#4-deep-dive-bridge-networks)
5. [Networking Tools and Debugging](#5-networking-tools-and-debugging)
6. [Security in Docker Networking](#6-security-in-docker-networking)
7. [Docker Compose Networking](#7-docker-compose-networking)
8. [Quick Reference / Troubleshooting](#8-quick-reference--troubleshooting)
9. [Troubleshooting Decision Tree](#9-troubleshooting-decision-tree)
10. [Quick Summary](#10-quick-summary)
11. [Hands-On Labs](#11-hands-on-labs)
12. [Day 4 Checklist](#12-day-4-checklist)

---

## 1. Networking Fundamentals

Back on Day 1 you learned that a container is essentially an isolated process, and that isolation comes partly from the **network namespace** — each container gets its own network stack: its own interfaces, its own IP address, its own routing table, its own ports. Today is about what happens *across* those boundaries.

### The core questions Docker networking answers

- How does a container reach the **internet** (e.g. `apt-get`, calling an API)?
- How do **two containers** talk to each other (app → database)?
- How does the **outside world** reach a container (your browser → nginx)?
- How do we **isolate** groups of containers so they *can't* reach each other?

### The building blocks

- **Network namespace** — the per-container isolated network stack (from Day 1's internals).
- **veth pair** — a virtual "cable." One end sits inside the container; the other plugs into a bridge on the host. Traffic in one end comes out the other.
- **Bridge** — a virtual switch on the host (the default one is called `docker0`). Containers plugged into the same bridge can talk to each other.
- **NAT (Network Address Translation)** — how a container's private IP is translated to the host's IP for outbound internet traffic, and how host ports are forwarded into containers (`-p`). Implemented with the Linux firewall (iptables/nftables).
- **Embedded DNS** — Docker runs a small DNS server (at `127.0.0.11` inside containers) so containers can find each other by **name** instead of by IP.

```
        Outside world / Internet
                  ▲
                  │  NAT (iptables)
        ┌─────────┴───────────┐
        │        HOST          │
        │   ┌───────────────┐  │
        │   │  docker0      │  │  ← virtual bridge (a switch)
        │   │  bridge       │  │
        │   └──┬─────────┬──┘  │
        │  veth│         │veth │  ← virtual cables
        └──────┼─────────┼─────┘
               │         │
        ┌──────┴──┐  ┌───┴─────┐
        │Container│  │Container│   ← each has its own eth0, IP, namespace
        │   A     │  │   B     │
        └─────────┘  └─────────┘
```

> **Mental model:** each container is a computer with one network cable (veth). That cable plugs into a switch (bridge) on the host. The host acts as a router with NAT to reach the internet, and Docker's built-in DNS is the "phone book" so containers can call each other by name.

---

## 2. Docker Network Types

Docker ships several **network drivers**. You pick one per network depending on what you need.

| Driver | What it does | When to use |
|---|---|---|
| **bridge** | Default. A private internal network on a single host; containers get private IPs and reach the outside via NAT. | Most single-host setups. **This is what you'll use 95% of the time.** |
| **host** | Container shares the host's network stack directly — no isolation, no NAT, no separate IP. | Rare; performance-critical cases where NAT overhead matters (Linux only). |
| **none** | Container gets *no* network at all (only loopback). | Total isolation; batch jobs that must not touch the network. |
| **overlay** | A network spanning **multiple hosts**, so containers on different machines can talk. Used with Swarm/orchestration. | Multi-host clusters. |
| **macvlan** | Gives a container its own MAC address so it appears as a physical device on the LAN. | Legacy apps needing a "real" IP on the network. |
| **ipvlan** | Similar to macvlan but shares the host's MAC; finer L2/L3 control. | Specialized networking needs. |

### The two you must know cold

**bridge** — the default. There's a subtle but critical distinction here that section 4 covers in depth:
- The **default bridge** (`docker0`) — what containers use if you don't specify a network. **No automatic DNS** — containers can only reach each other by IP.
- A **user-defined bridge** — one you create yourself. **Has automatic DNS** — containers reach each other by name. This is the recommended default.

**host** — removes network isolation entirely:
```bash
docker run -d --network host nginx
```
Here nginx binds directly to the host's port 80 — no `-p` needed, no NAT. Faster, but you lose isolation and can get port conflicts with the host. Linux-only (behaves differently on Docker Desktop for Mac/Windows because of the hidden Linux VM).

> **Rule of thumb:** default to a **user-defined bridge**. Reach for `host` only when you've measured that NAT overhead is a real problem, `none` when you want zero network access, and `overlay` when you go multi-host.

---

## 3. Working With Networks

The command family is `docker network`.

```bash
docker network ls                       # list all networks
docker network create mynet             # create a user-defined bridge
docker network create --driver bridge mynet   # explicit driver
docker network inspect mynet            # full details: subnet, containers, gateway
docker network connect mynet web        # attach a running container to a network
docker network disconnect mynet web     # detach it
docker network rm mynet                 # delete a network
docker network prune                    # remove all unused networks
```

Out of the box, `docker network ls` shows three networks you didn't create:

- **bridge** — the default bridge (`docker0`) that containers use when you don't specify one.
- **host** — the host driver network.
- **none** — the null network.

### Attaching containers to a network

At run time:
```bash
docker network create appnet
docker run -d --name web --network appnet nginx
docker run -d --name api --network appnet myapi:1.0
```
Both containers are now on `appnet` and — because it's a user-defined bridge — can reach each other by name (`web`, `api`).

A container can be on **multiple networks** at once (e.g. a frontend network and a backend network), which is a common isolation pattern you'll see in Compose.

---

## 4. Deep Dive: Bridge Networks

This is the heart of the day. Get this and everything else clicks.

### Default bridge vs user-defined bridge

Both are "bridge" networks, but they behave differently in one decisive way: **DNS**.

| | Default bridge (`docker0`) | User-defined bridge |
|---|---|---|
| Created by | Docker, automatically | You (`docker network create`) |
| Container-to-container by **name** | ❌ No — IP only | ✅ **Yes** — automatic DNS |
| Isolation from other containers | Weak (all default-bridge containers share it) | Strong (only containers you attach) |
| Attach/detach a running container | ❌ No | ✅ Yes |
| Recommended? | No (legacy) | **Yes** |

The killer feature of a user-defined bridge is **automatic service discovery by name**. On the default bridge, if container A wants to reach container B, it needs B's IP address — which changes every time B restarts. On a user-defined bridge, A just uses the name `B`, and Docker's embedded DNS resolves it. This is *the* reason to always create your own network.

```
   User-defined bridge "appnet"
   ┌──────────────────────────────────────────┐
   │   Docker embedded DNS (127.0.0.11)         │
   │   "api"  → 172.18.0.3                       │
   │   "web"  → 172.18.0.2                       │
   │   "db"   → 172.18.0.4                       │
   └───┬──────────────┬──────────────┬──────────┘
       │              │              │
   ┌───┴───┐      ┌───┴───┐      ┌───┴───┐
   │  web  │─────▶│  api  │─────▶│  db   │
   └───────┘ curl └───────┘      └───────┘
             http://api          postgres://db:5432
```

`web` can literally `curl http://api:8000` and it just works — no IPs anywhere.

### How outbound traffic works (NAT)

When a container reaches the internet:
1. Packet leaves the container via its `veth` into the bridge.
2. The host applies **source NAT** (masquerade): the packet's source IP is rewritten from the container's private IP to the host's IP.
3. The reply comes back to the host, which translates it back and delivers it to the container.

The container's private IP (like `172.18.0.3`) is never seen on the internet — the host's IP is.

### How inbound port mapping works (`-p`)

Recall `-p 8080:80` from Day 1. Under the hood, Docker inserts a **DNAT (destination NAT)** rule into the host firewall: "any traffic arriving on host port 8080, forward it to container 172.x.x.x:80." That's why your browser hitting `localhost:8080` reaches nginx inside the container.

```bash
docker run -d -p 8080:80 nginx
# Host firewall now has: dst host:8080  →  container:80
```

- `-p 8080:80` → map host 8080 to container 80.
- `-p 80` or `-P` → let Docker pick a random high host port (see it with `docker port <container>`).
- `-p 127.0.0.1:8080:80` → only expose on localhost, not to the whole network (a security nicety — section 6).

> **`EXPOSE` (Day 3) vs `-p` (today):** `EXPOSE` in a Dockerfile only *documents* the port. `-p` at run time actually creates the firewall rule that publishes it. `EXPOSE` alone makes nothing reachable.

---

## 5. Networking Tools and Debugging

When networking misbehaves, these tools tell you what's happening. Many minimal images (alpine, slim, distroless) don't ship networking tools, so you often install them temporarily or use a debug container.

### Inspecting from the host

```bash
docker network inspect appnet     # subnet, gateway, which containers are attached
docker port web                   # show published port mappings for a container
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web   # container IP
docker exec web hostname -i       # container's IP from inside
```

### Testing connectivity from inside a container

```bash
# Get a shell and test reaching another container by name
docker exec -it web sh
  ping api                # is 'api' resolvable and reachable? (ICMP)
  nslookup api            # does DNS resolve the name? (needs dnsutils)
  curl http://api:8000    # can we actually talk to the service?
  wget -qO- http://api:8000
  cat /etc/resolv.conf    # shows nameserver 127.0.0.11 (Docker's DNS)
```

### A throwaway debug container on a network

A popular trick — attach a fully-loaded toolbox container to the network to poke around:

```bash
docker run -it --rm --network appnet nicolaka/netshoot bash
# netshoot has ping, curl, dig, nslookup, tcpdump, netstat, ip, and more
  dig api
  curl -v http://api:8000
  tcpdump -i any port 8000
```

`nicolaka/netshoot` is the go-to network-debugging image — worth remembering.

### Common checks

- **Name won't resolve?** Are both containers on the *same user-defined* network? (Default bridge has no DNS.)
- **Connection refused?** The name resolved but the app isn't listening on that port, or is bound to `127.0.0.1` inside the container instead of `0.0.0.0`.
- **Can't reach the internet?** Check the host's DNS/NAT; try `docker run --rm alpine ping -c1 1.1.1.1`.

---

## 6. Security in Docker Networking

Networking is a major part of the attack surface — this section previews tomorrow's DevSecOps day.

### Principles

- **Isolate by default.** Don't put everything on one network. Give each app its own network, and split frontend/backend so a compromised web tier can't directly reach every database.
- **Only publish what must be public.** Every `-p` is a door to the outside. A database almost never needs `-p 5432:5432` — other containers reach it *inside* the Docker network by name; the host doesn't need to expose it at all.
- **Bind to localhost when possible.** `-p 127.0.0.1:8080:80` exposes a service only on the host itself, not to your whole LAN.
- **Avoid `--network host` in production.** It removes isolation entirely and lets the container bind any host port.
- **Segment tiers with multiple networks.** A common pattern: `frontend` network (web + reverse proxy) and `backend` network (api + db). The web tier can't touch the db directly.

```
   Internet
      │  only port 443 published
   ┌──┴─────────────┐
   │  reverse-proxy │──┐
   └────────────────┘  │  frontend network
   ┌────────────────┐  │
   │      api        │◀─┘──┐
   └────────────────┘      │  backend network (NOT published)
   ┌────────────────┐      │
   │       db        │◀─────┘   db has NO -p at all
   └────────────────┘
```

The database has **no published port** — it's reachable only by `api` over the backend network. Nothing outside the host can touch it. That's defense in depth.

> **Carry into Day 5:** the fewer published ports and the more network segmentation, the smaller your attack surface. Networking hygiene *is* security hygiene.

---

## 7. Docker Compose Networking

Everything so far has been manual `docker run` commands. **Docker Compose** lets you declare a whole multi-container application in one YAML file and bring it all up with a single command — and it handles networking for you automatically.

### Why Compose

Running an app + database + cache by hand means many long `docker run` commands, a hand-created network, and careful ordering. Compose replaces all of that with a declarative file you can version-control.

### The automatic networking magic

When you run `docker compose up`, Compose **automatically creates a user-defined bridge network** for your app and attaches every service to it. That means **every service can reach every other service by its service name** — the DNS feature from section 4, for free. No manual `docker network create`, no IPs.

### A complete example

This is the week coming together: the Python image you learned to build on Day 3, plus the Postgres-with-a-volume you set up on Day 3, plus Redis, all wired by name.

`docker-compose.yml`:
```yaml
services:
  web:
    build: .                 # build from the Dockerfile in this folder (Day 3)
    ports:
      - "8000:8000"          # publish to the host (Day 1 port mapping)
    environment:
      DATABASE_URL: postgres://postgres:secret@db:5432/app
      REDIS_URL: redis://cache:6379
    depends_on:
      - db
      - cache

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data   # named volume (Day 3)
    # NOTE: no "ports" — db is reachable only inside the network

  cache:
    image: redis:7
    # no ports either — internal only

volumes:
  pgdata:                    # declares the named volume
```

Notice the connection strings: `@db:5432` and `redis://cache:6379`. The names `db` and `cache` are just the **service names** — Compose's DNS resolves them. The web service reaches Postgres at the hostname `db` because that's what the service is called. No IP addresses anywhere.

### Compose commands

```bash
docker compose up -d          # build (if needed) & start everything, detached
docker compose up --build     # force a rebuild of images first
docker compose ps             # list this project's containers
docker compose logs -f        # tail logs from all services
docker compose logs -f web    # tail logs from one service
docker compose exec web sh    # shell into a running service
docker compose down           # stop & remove containers + the network
docker compose down -v        # ...and delete named volumes too (data gone!)
```

> **Modern syntax note:** it's `docker compose` (a plugin, two words) in current Docker. Older tutorials use `docker-compose` (hyphenated, the legacy standalone tool). Prefer the two-word form.

### Only publish the front door

See how `db` and `cache` have **no `ports:`** entry? They're reachable by `web` *inside* the Compose network but are invisible from outside the host — exactly the security posture from section 6. Only `web` publishes a port. This is the single most important Compose habit to build.

---

## 8. Quick Reference / Troubleshooting

### Command cheat sheet

```bash
# Networks
docker network ls
docker network create <name>
docker network inspect <name>
docker network connect <net> <container>
docker network disconnect <net> <container>
docker network rm <name>
docker network prune

# Running with networks
docker run --network <net> ...          # attach at creation
docker run --network host ...           # share host stack
docker run --network none ...           # no network
docker run -p 8080:80 ...               # publish a port
docker run -p 127.0.0.1:8080:80 ...     # publish to localhost only
docker port <container>                 # show published ports

# Debugging
docker exec -it <c> sh                  # get inside
docker exec <c> hostname -i             # container IP
docker exec <c> cat /etc/resolv.conf    # DNS config (127.0.0.11)
docker run -it --rm --network <net> nicolaka/netshoot   # toolbox

# Compose
docker compose up -d / down / ps / logs -f / exec <svc> sh
```

### Common symptoms → likely cause

| Symptom | Likely cause | Fix |
|---|---|---|
| `could not resolve host: api` | Containers not on the same user-defined network (or on default bridge) | Put both on one `docker network create`d network / use Compose |
| `connection refused` | App not listening, or bound to `127.0.0.1` inside container | Bind app to `0.0.0.0`; check the port |
| `port is already allocated` | Host port already in use | Change host port, e.g. `-p 8081:80` |
| Browser can't reach container | Forgot `-p`, or only `EXPOSE`d | Add `-p host:container` at run time |
| Container has no internet | Host DNS/NAT issue | Test `docker run --rm alpine ping -c1 1.1.1.1` |
| DB reachable from the internet | Published a port you shouldn't | Remove `-p` for the DB; reach it internally by name |

---

## 9. Troubleshooting Decision Tree

Follow this when "container A can't reach container B."

```
Can A reach B?
│
├─ Does the NAME resolve?  (docker exec A nslookup B  /  ping B)
│   │
│   ├─ NO ──▶ Are A and B on the SAME user-defined network?
│   │          ├─ NO  ──▶ Create a network & attach both
│   │          │           (or use Compose, which does it automatically)
│   │          └─ YES ──▶ Are you on the DEFAULT bridge? It has no DNS.
│   │                      ──▶ Switch to a user-defined bridge.
│   │
│   └─ YES (name resolves to an IP) ──▶ Can you CONNECT to the port?
│        (docker exec A curl http://B:PORT)
│        │
│        ├─ "connection refused" ──▶ Is B's app actually listening?
│        │     ├─ Is it bound to 127.0.0.1 inside B? ──▶ bind to 0.0.0.0
│        │     └─ Is it the right PORT? ──▶ check the app / EXPOSE
│        │
│        ├─ "timeout" ──▶ Firewall / network policy blocking it?
│        │                 Different networks not connected?
│        │
│        └─ works ──▶ 🎉 the network is fine; look at the app logic
│
└─ Reaching the INTERNET (not another container)?
     docker run --rm alpine ping -c1 1.1.1.1
     ├─ fails ──▶ host DNS/NAT/proxy issue
     └─ works ──▶ DNS issue? test with an IP vs a hostname
```

The two questions that solve most problems: **(1) does the name resolve** (a DNS / same-network question), and **(2) can you connect to the port** (an app-is-listening question). Always check them in that order.

---

## 10. Quick Summary

- Each container has its own **network namespace** (own IP, ports, routes) — isolation from Day 1.
- Containers connect via **veth pairs** into a **bridge** (virtual switch) on the host; **NAT** handles internet access and port publishing.
- **Network drivers:** `bridge` (default, single-host), `host` (no isolation), `none` (no network), `overlay` (multi-host), `macvlan` (real LAN identity).
- **Always use a user-defined bridge**, not the default one — it gives **automatic DNS**, so containers reach each other by **name**, not fragile IPs.
- **Port mapping** (`-p host:container`) inserts a DNAT firewall rule; `EXPOSE` (Day 3) only documents and publishes nothing by itself.
- **Debug** with `docker network inspect`, from inside containers with `ping`/`curl`/`nslookup`, and with the `nicolaka/netshoot` toolbox.
- **Security:** isolate by default, segment tiers into separate networks, publish only the front door, and never expose databases to the host.
- **Docker Compose** declares a multi-service app in one file, auto-creates a network, and gives every service name-based discovery for free — the culmination of the week.

---

## 11. Hands-On Labs

> **Do these in order, type don't paste, predict outputs first.**

### Lab 1 — See the default networks

```bash
docker network ls          # note: bridge, host, none
docker network inspect bridge   # find the subnet (e.g. 172.17.0.0/16) and gateway
```

✅ **What you learned:** the three built-in networks and how to read a network's subnet/gateway.

---

### Lab 2 — Prove the default bridge has NO DNS

```bash
docker run -dit --name c1 busybox sh
docker run -dit --name c2 busybox sh
docker exec c1 ping -c2 c2      # FAILS — name not resolvable on default bridge
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' c2
docker exec c1 ping -c2 <that-IP>   # works by IP, but IPs are fragile
docker rm -f c1 c2
```

✅ **What you learned:** on the default bridge you're stuck using IPs — the pain that user-defined networks solve.

---

### Lab 3 — User-defined bridge with automatic DNS

```bash
docker network create appnet
docker run -dit --name c1 --network appnet busybox sh
docker run -dit --name c2 --network appnet busybox sh
docker exec c1 ping -c2 c2      # WORKS — resolved by name! 🎉
docker exec c1 nslookup c2      # see it resolve via 127.0.0.11
docker rm -f c1 c2
```

✅ **What you learned:** the single most important networking habit — create a network so containers find each other by name.

---

### Lab 4 — Real service discovery (web reaches api by name)

```bash
docker run -d --name api --network appnet nginx           # 'api' serves on port 80
docker run -it --rm --network appnet busybox sh -c "wget -qO- http://api"
```

✅ **Expected:** the nginx welcome HTML, fetched using the hostname `api` — no IP anywhere.

---

### Lab 5 — Port mapping and the localhost trick

```bash
docker run -d --name pub -p 8080:80 nginx
curl http://localhost:8080          # reachable from the host
docker port pub                     # shows 80/tcp -> 0.0.0.0:8080

docker run -d --name local -p 127.0.0.1:8081:80 nginx
curl http://localhost:8081          # works from the host only
docker rm -f pub local
```

✅ **What you learned:** how `-p` publishes ports and how binding to `127.0.0.1` limits exposure (a security lever for Day 5).

---

### Lab 6 — Debug with netshoot

```bash
docker run -d --name api --network appnet nginx
docker run -it --rm --network appnet nicolaka/netshoot bash -c "dig api; curl -s -o /dev/null -w '%{http_code}\n' http://api"
docker rm -f api
```

✅ **What you learned:** the professional debugging toolbox — `dig` to check DNS, `curl` to check the service.

---

### Lab 7 — The whole week in one Compose file

Create a folder with the `app.py`/`Dockerfile` from Day 3 and this `docker-compose.yml`:

```yaml
services:
  web:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db
      - cache
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
  cache:
    image: redis:7

volumes:
  pgdata:
```

Bring it up and explore:
```bash
docker compose up -d --build
docker compose ps                       # web, db, cache all running
docker network ls | grep $(basename "$PWD")   # the auto-created network
docker compose exec web sh -c "getent hosts db; getent hosts cache"  # names resolve!
docker compose logs -f web              # Ctrl+C to stop tailing
docker compose down                     # tear it all down
docker compose down -v                  # also remove the pgdata volume
```

✅ **What you learned:** Compose auto-creates the network, every service resolves the others by name, `db` and `cache` are internal-only (no published ports), and the whole stack comes up and down with one command. This is Days 1–4 combined.

---

### Lab 8 — Clean up

```bash
docker network rm appnet 2>/dev/null; true
docker network prune -f
docker container prune -f
docker network ls          # back to the three defaults
```

---

## 12. Day 4 Checklist

Tick these before Day 5. Redo the matching lab for anything shaky.

- [ ] I can describe the building blocks: **network namespace, veth pair, bridge, NAT, embedded DNS**.
- [ ] I can name the main **drivers** (bridge, host, none, overlay, macvlan) and when to use each.
- [ ] I can explain the crucial difference between the **default bridge** (no DNS) and a **user-defined bridge** (automatic DNS).
- [ ] I proved, hands-on, that containers resolve each other **by name** only on a user-defined network.
- [ ] I understand how **`-p`** publishes a port (DNAT) and how it differs from **`EXPOSE`**.
- [ ] I know how to expose a service on **localhost only** (`127.0.0.1:host:container`).
- [ ] I can **debug** with `docker network inspect`, in-container `ping`/`curl`/`nslookup`, and `nicolaka/netshoot`.
- [ ] I understand the **security** posture: isolate by default, segment tiers, publish only the front door, never expose the DB.
- [ ] I wrote a **docker-compose.yml** with web + db + cache and brought it up with one command.
- [ ] I saw that Compose **auto-creates a network** and gives **name-based discovery** for free.
- [ ] I can read the **troubleshooting decision tree**: check name resolution first, then port connectivity.

---

### What's next — Day 5 preview

Tomorrow is the finale: **Hardening the Docker environment (DevSecOps)** — the industry-standard practices that separate "using Docker" from "using Docker safely in production." You'll minimize images with **distroless/scratch** bases (extending Day 3's multi-stage builds), **pin versions and digests** (the immutability you learned on Day 2), **run as non-root** (the `USER` instruction from Day 3), keep **secrets out of images**, drop Linux **capabilities**, scan images for vulnerabilities with **Trivy** and **Docker Scout**, and audit your host against the **CIS Docker Benchmark**. Today's networking-security section — segment networks, publish only what's necessary — is the network half of that same hardening story.

> **Tip:** In your `docker-notes.md`, write the one-sentence reason to always use a user-defined bridge (automatic DNS / name-based discovery), and sketch the troubleshooting decision tree from memory. Those two are the highest-value takeaways from today.