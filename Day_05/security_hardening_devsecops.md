# Docker — Day 5: Security Hardening & DevSecOps

> **Goal for today:** Learn what separates "using Docker" from "using Docker safely in production." You'll think about the **threat model**, lock down the **host**, restrict **containers**, harden **images** to a minimal attack surface, verify image **trust**, enforce **runtime** protections, meet **compliance** benchmarks, and walk away with a reusable **security checklist**. This is the DevSecOps finale that ties the whole week together.
>
> **Time budget:** ~40 min theory → ~90 min hands-on → ~30 min review and notes.
>
> **Prerequisite:** Days 1–4 complete. Today builds directly on the multi-stage builds and `USER` instruction (Day 3), image digests and layers (Day 2), and network segmentation (Day 4).
>
> **Note:** This guide follows your instructor's lecture outline section-for-section, so you can read along with the class.

---

## Table of Contents

1. [Threat Model](#1-threat-model)
2. [Host-Level Security](#2-host-level-security)
3. [Container-Level Security](#3-container-level-security)
4. [Image Hardening](#4-image-hardening)
5. [Image Signing & Trust](#5-image-signing--trust)
6. [Runtime Security](#6-runtime-security)
7. [Compliance and Best Practices](#7-compliance-and-best-practices)
8. [Security Checklist](#8-security-checklist)
9. [Hands-On Labs](#9-hands-on-labs)
10. [Day 5 Checklist](#10-day-5-checklist)

---

## 1. Threat Model

Before locking anything down, you have to know *what you're defending against*. A threat model is simply the question: **what could go wrong, and who could make it go wrong?**

### The fundamental risk: shared kernel

Recall from Day 1 that containers are **not** VMs — every container **shares the host's kernel**. This is what makes them fast and light, but it's also the central security fact: the isolation between a container and the host is enforced by kernel features (namespaces, cgroups, capabilities), not by a hardware boundary like a VM has. If an attacker can break those kernel-level controls — a **container escape** — they're on the host, and from the host they can reach *every* container.

```
   VM isolation                Container isolation
   ┌──────────┐                ┌──────────┐
   │  Guest   │                │Container │
   │  kernel  │ ← hardware     │ (process)│ ← kernel
   │  barrier │   boundary     └────┬─────┘   features only
   └──────────┘                     │ shared kernel = thinner boundary
                                ┌────┴─────┐
                                │Host kernel│
                                └───────────┘
```

The takeaway isn't "containers are insecure" — it's "container isolation is **thinner** than VM isolation, so you must actively harden it."

### The main threat categories

- **Container escape** — breaking out of the container to the host (the worst case).
- **Compromised image** — you pulled a malicious or vulnerable image (supply-chain attack).
- **Excessive privileges** — a container running as root, or with too many Linux capabilities, so a break-in becomes catastrophic.
- **Secret leakage** — API keys, passwords, or tokens baked into images or environment variables.
- **Vulnerable dependencies** — known CVEs in base images or app libraries.
- **Network exposure** — services published that shouldn't be (Day 4's lesson).
- **Resource abuse** — a container consuming all CPU/RAM (denial of service) because no limits were set.

### The guiding principles

Everything today flows from three ideas:

1. **Least privilege** — give every container the *minimum* it needs (no root, no extra capabilities, no unnecessary access). If it's compromised, the blast radius is tiny.
2. **Defense in depth** — layer independent controls (hardened image + non-root + dropped capabilities + read-only filesystem + network segmentation). No single failure is fatal.
3. **Minimize attack surface** — the less that's in the image and the less it can do, the less there is to exploit. This is why Day 3's multi-stage builds were "step one of hardening."

---

## 2. Host-Level Security

The host is the foundation. If the host is compromised, every container on it is compromised. Harden it first.

### Keep Docker and the host patched

Container escapes usually exploit kernel or Docker-engine bugs that already have fixes. Keep the host OS, the kernel, and the Docker engine up to date.

### The `docker` group = root

From Day 1 you added yourself to the `docker` group so you could run Docker without `sudo`. Understand the trade-off: **membership in the `docker` group is effectively root on the host.** Anyone in it can mount the host's `/` into a container and read or change anything. On a personal dev machine that's fine; on a shared server, treat `docker` group membership like handing out root.

### Protect the Docker daemon socket

The daemon listens on `/var/run/docker.sock`. Anything that can talk to that socket controls Docker — and therefore the host. **Never expose the Docker socket to the network**, and be extremely cautious about mounting it into a container (`-v /var/run/docker.sock:...`), since that gives the container full control of the host.

### Rootless mode

Docker can run in **rootless mode**, where the daemon and containers run as an unprivileged user instead of root. This dramatically limits the damage of an escape — a breakout lands you as a normal user, not root. It's the strongest single host-level improvement, and increasingly the recommended setup for multi-tenant environments.

### Isolate and limit resources

Set CPU and memory limits (section 6) so one container can't starve the host. Consider running untrusted workloads on dedicated hosts.

> **Host-level summary:** patch everything, respect that `docker` group = root, guard the daemon socket, prefer rootless mode, and cap resources so no container can take the host down.

---

## 3. Container-Level Security

These are the per-container controls — the ones you apply at `docker run` (or in Compose). This is where least privilege becomes concrete.

### Run as non-root

By default a container runs as **root** (UID 0). If an attacker breaks in, they're root inside the container — and if they then escape, potentially root on the host. Running as a non-root user is the single highest-value container control.

Two ways (you saw the Dockerfile way on Day 3):

```dockerfile
# In the Dockerfile — bake in a non-root user
RUN useradd -m -u 1001 appuser
USER appuser
```

```bash
# Or at runtime
docker run --user 1001:1001 myapp
```

### Drop Linux capabilities

Root inside a container isn't full root — Docker already removes some **capabilities** (the fine-grained privileges that make up "root"). Best practice: **drop them all, then add back only what you need.**

```bash
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE myapp
```

`NET_BIND_SERVICE`, for example, is the specific capability needed to bind to ports below 1024. Instead of running as full root just to listen on port 80, drop everything and add back only that one capability.

### Prevent privilege escalation

Stop a process inside the container from gaining *more* privileges than it started with (e.g. via setuid binaries):

```bash
docker run --security-opt no-new-privileges myapp
```

### Read-only root filesystem

Recall the writable container layer from Day 2. If your app doesn't need to write to its own filesystem, make it **read-only** — an attacker then can't drop malware or modify files:

```bash
docker run --read-only --tmpfs /tmp myapp
```

The `--tmpfs /tmp` gives it a small writable in-memory scratch area (from Day 3) for the few places it genuinely needs to write, while everything else stays immutable.

### Set resource limits

Prevent one container from exhausting the host (a denial-of-service safeguard):

```bash
docker run --memory 512m --cpus 1.5 myapp
```

### Never use `--privileged`

```bash
docker run --privileged myapp   # ☠️ DON'T
```

`--privileged` disables almost all isolation — it gives the container nearly full access to the host. It's the opposite of least privilege. You'll occasionally see it in tutorials for convenience; avoid it in anything real.

> **Container-level summary — the least-privilege stack:** non-root user + `--cap-drop ALL` (add back the minimum) + `--security-opt no-new-privileges` + `--read-only` + resource limits, and never `--privileged`. Each is one independent layer of defense in depth.

---

## 4. Image Hardening

The smaller and cleaner the image, the less there is to attack. This section extends Day 3's multi-stage builds into a full hardening discipline.

### Use minimal base images

Every binary, shell, and library in your image is potential attack surface. Base-image options from largest/most-featureful to smallest/most-locked-down:

| Base | Size | Contains | Trade-off |
|---|---|---|---|
| `ubuntu`, `debian` | ~70–120 MB | Full OS, shell, package manager | Familiar, but large attack surface |
| `python:3.12-slim` | ~45 MB | Trimmed OS + runtime | Good default balance |
| `alpine` | ~7 MB | Tiny OS, shell, `apk` | Very small; occasional musl-libc quirks |
| **`distroless`** | ~2–20 MB | *Just* your app + runtime — **no shell, no package manager** | Smallest attack surface; harder to debug |
| `scratch` | 0 MB | Absolutely nothing | For fully static binaries only |

**Distroless** (from `gcr.io/distroless/...`) is the industry favorite for hardening: because there's **no shell and no package manager**, even if an attacker gets code execution, they have almost no tools to work with — no `sh`, no `curl`, no `apt`. There's nothing to pivot with.

### Pin versions — and pin digests

From Day 2: a tag like `latest` is mutable and can silently change. For security you want **exactly** the image you reviewed and scanned. Pin an explicit version, and for production pin the **digest**:

```dockerfile
# Reproducible and tamper-evident
FROM python:3.12.4-slim-bookworm@sha256:a1b2c3...
```

The `@sha256:...` guarantees you get precisely those bytes every build — no surprise updates, no supply-chain swap.

### Combine multi-stage + minimal base + non-root

The hardened Dockerfile pattern pulls together Day 3 and today:

```dockerfile
# ---- build stage: has the toolchain ----
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app/server .

# ---- final stage: distroless, non-root ----
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /app/server /server
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/server"]
```

Only the compiled binary ships. No shell, no build tools, running as a non-root user. This is what an industry-standard hardened image looks like.

### Keep secrets out of images

**Never** `COPY` a `.env` file or bake API keys into layers — remember from Day 2 that layers are permanent and inspectable, so a secret added in one layer stays in the image history *even if a later layer deletes it*. Anyone who pulls the image can extract it.

Do instead:
- Pass secrets at **runtime** via environment or, better, secret files: `docker run --env-file` or mounted secrets.
- Use **BuildKit build secrets** for build-time secrets so they never land in a layer:
  ```bash
  docker build --secret id=npmtoken,src=./token.txt .
  ```
  ```dockerfile
  RUN --mount=type=secret,id=npmtoken npm install
  ```
  The secret is available during that `RUN` but is **not** written to any layer.

### Scan images for vulnerabilities

Known CVEs in your base image and dependencies are the most common real-world risk. **Scan every image** before shipping. Two standard tools:

```bash
trivy image myapp:1.0          # Aqua Trivy — the popular open-source scanner
docker scout cves myapp:1.0    # Docker's built-in scanner
```

They list CVEs by severity. The workflow: scan, then reduce — switch to a slimmer base, update dependencies, rebuild, scan again. You'll do exactly this in the labs and watch the CVE count drop.

### Add a `.dockerignore`

From Day 3 — keep `.git`, `.env`, and credentials out of the build context so they can't accidentally be copied in.

> **Image-hardening summary:** minimal base (distroless/scratch) + multi-stage + pinned digest + non-root + no baked secrets + vulnerability scanning. Every item removes attack surface or a class of mistake.

---

## 5. Image Signing & Trust

Hardening the image doesn't help if you can't be sure the image you're running is the one you *think* you're running. **Trust** is about provenance and integrity: *did this image really come from us, and has it been tampered with?*

### The supply-chain problem

You pull `someorg/app:1.0` from a registry. How do you know it's authentic and wasn't swapped by an attacker who compromised the registry or a mirror? A digest (Day 2) proves integrity *if you already know the right digest* — but signing proves **authenticity**: that a trusted party actually produced it.

### Signing with Cosign

The modern standard is **Sigstore's Cosign**. The publisher signs an image; consumers verify the signature before running it.

```bash
# Publisher signs the image (keyless signing uses an identity, no key to manage)
cosign sign myregistry/myapp@sha256:...

# Consumer verifies before deploying
cosign verify myregistry/myapp@sha256:...
```

If verification fails, you don't run it. In a real pipeline, the deploy step *requires* a valid signature — unsigned or tampered images are rejected automatically.

### SBOM — know what's inside

A **Software Bill of Materials** is a machine-readable inventory of every component in an image (packages, versions, licenses). It's increasingly required for compliance and makes vulnerability response fast: when the next big CVE drops, you can instantly query which images contain the affected package.

```bash
docker sbom myapp:1.0          # generate an SBOM (or: trivy sbom / syft)
```

### Provenance / attestations

Build systems can produce signed **attestations** describing *how* an image was built (which source commit, which builder). Combined with signing, this gives end-to-end supply-chain assurance — the goal of frameworks like **SLSA**.

> **Trust summary:** pin digests for integrity, **sign** images (Cosign) for authenticity, generate an **SBOM** to know your contents, and require verification in your deploy pipeline so only trusted images run.

---

## 6. Runtime Security

Hardening the image is build-time. Runtime security is about what happens **while containers run** — enforcing restrictions and detecting bad behavior live.

### Enforce the least-privilege flags

Everything from section 3 is applied at runtime. In production these aren't optional — they're enforced by policy. A hardened `docker run` looks like:

```bash
docker run -d \
  --user 1001:1001 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --read-only --tmpfs /tmp \
  --memory 512m --cpus 1 \
  --network backend \
  myapp:1.0
```

### Seccomp, AppArmor, SELinux

The kernel offers additional mandatory-access-control layers that Docker integrates with:

- **seccomp** — filters which **system calls** a container may make. Docker applies a sensible default seccomp profile that already blocks dangerous syscalls. You can supply a stricter custom profile.
- **AppArmor** (Debian/Ubuntu) / **SELinux** (RHEL/Fedora) — mandatory access control that confines what files and resources a container process can touch, beyond standard permissions.

You usually rely on Docker's sensible defaults and tighten them for sensitive workloads. Know the names and what they do.

### Detect threats at runtime

Static scanning finds known-bad *before* running. Runtime detection catches bad *behavior* while running — a container suddenly spawning a shell, making unexpected network connections, or writing to sensitive paths. **Falco** (a CNCF project) is the standard open-source runtime-security monitor: you write rules, and it alerts when a container does something suspicious.

### Network runtime posture (from Day 4)

Runtime security includes the network: segment tiers into separate networks, publish only the front door, never expose databases, and bind sensitive services to localhost. Day 4's security section was the network half of this exact topic.

### Logging and monitoring

Collect container logs centrally and monitor them. An attack you can't see is one you can't stop. `docker logs` (your Day 1 friend) is the local view; production ships logs to a central system.

> **Runtime summary:** enforce the least-privilege flags as policy, lean on seccomp/AppArmor/SELinux, add behavioral detection (Falco), keep the network segmented, and centralize logs/monitoring.

---

## 7. Compliance and Best Practices

Security also means *provably* meeting a standard — for audits, customers, and regulators. This is where individual habits become an organizational baseline.

### CIS Docker Benchmark

The **CIS (Center for Internet Security) Docker Benchmark** is the industry-standard checklist for securing Docker — dozens of concrete recommendations covering the host, daemon, images, and containers. It's the reference auditors use.

You don't check it by hand — you run **docker-bench-security**, an official script that audits your host against the benchmark and reports PASS/WARN/INFO for each item:

```bash
docker run --rm --net host --pid host --userns host --cap-add audit_control \
  -v /etc:/etc:ro \
  -v /var/lib:/var/lib:ro \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  docker/docker-bench-security
```

Read the `[WARN]` lines — each is a concrete thing to fix.

### Integrate security into CI/CD (the "Sec" in DevSecOps)

The whole point of DevSecOps is **shifting security left** — catching problems early and automatically, not in a manual review before release. A hardened pipeline:

1. **Lint the Dockerfile** (e.g. `hadolint`) — catch bad practices at commit time.
2. **Scan the image** (`trivy` / `docker scout`) — fail the build if severe CVEs are found.
3. **Sign the image** (`cosign`) — only signed images proceed.
4. **Generate an SBOM** — attach it to the release.
5. **Enforce policy at deploy** — reject unsigned, unscanned, or over-privileged images.

Each gate is automated, so security scales without slowing developers.

### Best-practice baseline (the greatest hits of the week)

- Pin base images by digest; rebuild regularly to pick up patches.
- Always multi-stage; always minimal base; always non-root.
- Drop all capabilities; add back the minimum; `no-new-privileges`.
- Read-only filesystem where possible; resource limits always.
- No secrets in images; use runtime secrets / BuildKit secrets.
- Scan on every build; block on severe CVEs.
- Segment networks; publish only what's necessary.
- Keep host, kernel, and engine patched; prefer rootless.

> **Compliance summary:** measure against the **CIS Benchmark** with `docker-bench-security`, and bake linting, scanning, signing, and policy enforcement into CI/CD so security is automatic and auditable.

---

## 8. Security Checklist

A reusable pre-ship checklist — the practical distillation of today. Run through it for any image/container going to production.

**Image**
- [ ] Minimal base image (distroless/alpine/slim), pinned by **digest**.
- [ ] Multi-stage build — no build tools in the final image.
- [ ] Runs as a **non-root** user (`USER`).
- [ ] No secrets in layers, history, `ENV`, or `ARG`.
- [ ] `.dockerignore` excludes `.git`, `.env`, credentials.
- [ ] Scanned with Trivy/Scout — no unaddressed HIGH/CRITICAL CVEs.
- [ ] Image is **signed** (Cosign); SBOM generated.

**Container / runtime**
- [ ] `--cap-drop ALL`, adding back only what's required.
- [ ] `--security-opt no-new-privileges`.
- [ ] `--read-only` root filesystem (+ `--tmpfs` for scratch) where feasible.
- [ ] Memory and CPU **limits** set.
- [ ] **Not** `--privileged`; Docker socket **not** mounted.
- [ ] Only necessary ports published; DB/cache internal-only; bind sensitive services to localhost.

**Host / pipeline**
- [ ] Host OS, kernel, and Docker engine patched.
- [ ] `docker` group membership treated as root; rootless mode where possible.
- [ ] `docker-bench-security` run; `[WARN]`s reviewed.
- [ ] CI/CD gates: lint → scan → sign → policy-enforce.
- [ ] Central logging and (ideally) runtime detection (Falco).

---

## 9. Hands-On Labs

> **Do these in order, type don't paste, predict outputs first.** These labs turn a fat, root-running image into a hardened, scanned, minimal one — the industry-standard image-hardening demo.

### Lab 1 — Scan a fat image and see the CVEs

Trivy is the easiest way to start. Run it as a container against a deliberately heavy image:

```bash
docker pull python:3.12          # the FULL image, not slim
docker run --rm aquasec/trivy image python:3.12 | head -50
```

Look at the CVE summary near the top — the full `python:3.12` image typically reports **hundreds** of vulnerabilities, many from OS packages you don't even use.

✅ **What you learned:** big general-purpose images carry a large CVE burden — most of it unnecessary attack surface.

---

### Lab 2 — Slim the base and re-scan

```bash
docker run --rm aquasec/trivy image python:3.12-slim | head -30
```

Compare the CVE counts. Just switching from `python:3.12` to `python:3.12-slim` typically cuts vulnerabilities dramatically — same Python, far less baggage.

✅ **What you learned:** base-image choice alone is a major security lever. Smaller = fewer CVEs.

---

### Lab 3 — Prove root is the default, then fix it

Show that a normal container runs as root:

```bash
docker run --rm python:3.12-slim whoami        # → root
docker run --rm --user 1001:1001 python:3.12-slim whoami   # → (uid without a name, but NOT root)
```

Now bake non-root into an image. `Dockerfile.nonroot`:
```dockerfile
FROM python:3.12-slim
RUN useradd -m -u 1001 appuser
USER appuser
CMD ["python", "-c", "import getpass; print('running as', getpass.getuser())"]
```
```bash
docker build -f Dockerfile.nonroot -t demo:nonroot .
docker run --rm demo:nonroot           # → running as appuser
```

✅ **What you learned:** containers run as root unless you say otherwise — and how to make them run as a non-root user both at runtime and in the Dockerfile.

---

### Lab 4 — Build a hardened multi-stage distroless image

This combines Day 3's multi-stage build with today's hardening. Reuse the `hello.c` from Day 3 Lab 4. `Dockerfile.hard`:

```dockerfile
FROM gcc:13 AS builder
WORKDIR /src
COPY hello.c .
RUN gcc -static -o hello hello.c

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /src/hello /hello
USER nonroot:nonroot
ENTRYPOINT ["/hello"]
```
```bash
docker build -f Dockerfile.hard -t hello:hard .
docker run --rm hello:hard              # → Hello from a tiny image!
docker images | grep hello              # compare sizes
```

Now prove there's **no shell** to attack:
```bash
docker run --rm -it hello:hard sh       # FAILS — distroless has no shell!
```

✅ **What you learned:** a distroless, non-root, multi-stage image runs your program but gives an attacker nothing to work with — no shell, no tools.

---

### Lab 5 — Compare CVEs: fat vs hardened

```bash
docker run --rm aquasec/trivy image hello:hard
```

A static binary on distroless typically reports **zero or a handful** of CVEs, versus the hundreds in Lab 1. Put the two numbers side by side in your notes — that contrast *is* the demo.

✅ **What you learned:** hardening isn't abstract — it's a measurable, often dramatic drop in vulnerabilities.

---

### Lab 6 — Runtime least-privilege flags

Run a container with the full defensive stack and watch it still work:

```bash
docker run -d --name secure \
  --user 1001:1001 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --read-only --tmpfs /tmp \
  --memory 256m --cpus 0.5 \
  -p 8080:80 \
  nginxinc/nginx-unprivileged:alpine
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080   # 200
docker rm -f secure
```

(We use the *unprivileged* nginx image because the standard one wants root to bind port 80 — itself a lesson in choosing hardened images.)

✅ **What you learned:** how to stack least-privilege runtime flags, and that a well-built image runs fine under them.

---

### Lab 7 — Demonstrate the read-only filesystem

```bash
docker run --rm --read-only alpine sh -c "echo test > /file"   # FAILS — read-only
docker run --rm --read-only --tmpfs /tmp alpine sh -c "echo test > /tmp/file && echo OK"   # OK
```

✅ **What you learned:** `--read-only` blocks an attacker from writing to the container filesystem, while `--tmpfs` gives the app the small writable area it legitimately needs.

---

### Lab 8 — Keep a secret out of a layer (BuildKit)

Show the wrong way vs the right way. First, the leak — `Dockerfile.leak`:
```dockerfile
FROM alpine
ENV API_KEY=super-secret-123
RUN echo "building..."
```
```bash
docker build -f Dockerfile.leak -t demo:leak .
docker history --no-trunc demo:leak | grep -i secret   # the secret is visible in history!
```

Now the right way with a build secret — `Dockerfile.secret`:
```dockerfile
FROM alpine
RUN --mount=type=secret,id=apikey \
    cat /run/secrets/apikey > /dev/null && echo "used secret safely"
```
```bash
echo "super-secret-123" > key.txt
docker build -f Dockerfile.secret --secret id=apikey,src=key.txt -t demo:secret .
docker history --no-trunc demo:secret | grep -i secret   # nothing — not in any layer
rm key.txt
```

✅ **What you learned:** secrets in `ENV`/layers are permanently exposed in image history; BuildKit `--secret` mounts them only for one `RUN` and never persists them.

---

### Lab 9 — Audit your host with docker-bench-security

```bash
docker run --rm --net host --pid host --userns host --cap-add audit_control \
  -v /etc:/etc:ro \
  -v /var/lib:/var/lib:ro \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  docker/docker-bench-security 2>/dev/null | grep -E "\[WARN\]" | head -20
```

Read the `[WARN]` lines — each maps to a CIS Benchmark recommendation for your machine.

✅ **What you learned:** how to measure your setup against the industry-standard benchmark and get a concrete to-fix list. (On Docker Desktop for Mac some checks won't apply because of the hidden Linux VM — that's expected.)

---

### Lab 10 — Clean up

```bash
docker rmi demo:nonroot demo:leak demo:secret hello:hard 2>/dev/null; true
docker image prune -f
docker system df
```

---

## 10. Day 5 Checklist

Tick these to complete the week. Redo the matching lab for anything shaky.

- [ ] I can explain why the **shared kernel** makes container isolation thinner than a VM, and what a **container escape** is.
- [ ] I can state the three guiding principles: **least privilege, defense in depth, minimize attack surface**.
- [ ] I understand host-level risks: `docker` group = root, the daemon **socket**, and the value of **rootless mode**.
- [ ] I can list the container least-privilege flags: **non-root, `--cap-drop ALL`, `no-new-privileges`, `--read-only`, resource limits**, and why **`--privileged` is dangerous**.
- [ ] I hardened an image with **multi-stage + distroless + non-root** and proved it has **no shell**.
- [ ] I pinned an image by **digest** and know why (integrity + reproducibility).
- [ ] I **scanned** images with Trivy and saw the CVE count drop from a fat base to a hardened one.
- [ ] I kept a **secret out of image layers** using BuildKit `--secret`, and saw how `ENV` leaks into history.
- [ ] I understand **image signing** (Cosign) and **SBOMs** for supply-chain trust.
- [ ] I know the runtime layers: **seccomp/AppArmor/SELinux** and behavioral detection (**Falco**).
- [ ] I ran **docker-bench-security** and read the `[WARN]`s against the **CIS Benchmark**.
- [ ] I can describe **DevSecOps CI/CD gates**: lint → scan → sign → policy-enforce.
- [ ] I have a reusable **security checklist** (section 8) for shipping images.

---

### The week in review — you're ready for Monday

Look how far you've come from Day 1:

- **Day 1** — containers vs VMs, the lifecycle, your first `docker run`. *That shared-kernel fact became today's central threat.*
- **Day 2** — images, layers, copy-on-write, registries, digests. *Layers explained why secrets leak permanently; digests became a trust control.*
- **Day 3** — Dockerfiles, multi-stage builds, volumes, the `USER` instruction. *Multi-stage and non-root became core hardening steps.*
- **Day 4** — networking, user-defined bridges, Compose, network segmentation. *Segmentation and "publish only the front door" became runtime security.*
- **Day 5** — threat modeling, host/container/image hardening, trust, runtime defense, compliance. *Everything converged into a security discipline.*

You went from zero Docker knowledge to building hardened, scanned, non-root, minimal images and reasoning about them the way a DevSecOps engineer does. When the instructor-led lectures resume Monday, you'll be following along from a position of genuine understanding — not catching up, but ready.

> **Final tip:** In your `docker-notes.md`, write the before/after CVE numbers from Labs 1 and 5, and copy the security checklist from section 8. Those are the two things you'll actually reach for again at work.