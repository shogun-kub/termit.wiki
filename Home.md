# Termit

A private proxy mesh for a small group of people who each own a VPS.

Every participant runs **termit-uv** on their own Debian box: it turns the box into a disguised
VLESS-over-XHTTP endpoint with a generated decoy website, a self-renewing certificate and a host
firewall that stays off until somebody asks for it. Proxied traffic leaves through Cloudflare's WARP
network by default; the box's own traffic never does. One small **termit-mn** keeps the group honest:
it holds the membership list, probes every node from the outside, and hands each owner a single
subscription URL containing every healthy node, with a credential valid for exactly one pair of nodes.

The documentation lives **in the repository**, not here. This wiki is the map to it — every page below
is one link deep, and the page you land on has an English and a Russian version.

## Start here

| English | Русский | What it covers |
|---|---|---|
| [Quickstart](https://github.com/shogun-kub/termit/blob/main/docs/guide/quickstart.md) | [Быстрый старт](https://github.com/shogun-kub/termit/blob/main/docs/guide/ru/quickstart.md) | two machines to a working phone, the shortest path |
| [How Termit works](https://github.com/shogun-kub/termit/blob/main/docs/guide/overview.md) | [Как устроен Termit](https://github.com/shogun-kub/termit/blob/main/docs/guide/ru/overview.md) | the idea, the diagrams, what you need, the order of installation |
| [Using a node](https://github.com/shogun-kub/termit/blob/main/docs/guide/using-uv.md) | [Как пользоваться узлом](https://github.com/shogun-kub/termit/blob/main/docs/guide/ru/using-uv.md) | install, enrol, connect a phone, every command |
| [Running the server](https://github.com/shogun-kub/termit/blob/main/docs/guide/using-mn.md) | [Как запустить сервер](https://github.com/shogun-kub/termit/blob/main/docs/guide/ru/using-mn.md) | install, invite nodes, watch and manage them |
| [The interactive menu](https://github.com/shogun-kub/termit/blob/main/docs/guide/menu.md) | [Интерактивное меню](https://github.com/shogun-kub/termit/blob/main/docs/guide/ru/menu.md) | all of it from a numbered menu instead of flags |
| [Hardening a node](https://github.com/shogun-kub/termit/blob/main/docs/guide/hardening.md) | [Защита узла](https://github.com/shogun-kub/termit/blob/main/docs/guide/ru/hardening.md) | the host firewall, the ban engine and the blocklist, and the way back |
| [When something goes wrong](https://github.com/shogun-kub/termit/blob/main/docs/guide/troubleshooting.md) | [Если что-то пошло не так](https://github.com/shogun-kub/termit/blob/main/docs/guide/ru/troubleshooting.md) | the failures you are likely to meet, and what to do |

## Reference

These assume you are comfortable with TLS, ACME and systemd.

| Document | Contents |
|---|---|
| [Design](https://github.com/shogun-kub/termit/blob/main/docs/DESCRIPTION.md) | architecture, credential model, state machine, protocol, invariants, security |
| [Runbook](https://github.com/shogun-kub/termit/blob/main/docs/RUNBOOK.md) | triage, recovery playbooks, upgrade, backup and restore, uninstall — [Русский](https://github.com/shogun-kub/termit/blob/main/docs/RUNBOOK.ru.md) |
| [Operations](https://github.com/shogun-kub/termit/blob/main/docs/OPERATIONS.md) | what runs where, sizing, WARP, certificates, clients, monitoring |
| [Protocol](https://github.com/shogun-kub/termit/blob/main/docs/PROTOCOL.md) | the wire contract: endpoints, payloads, problem codes, subscription formats |
| [Threat model](https://github.com/shogun-kub/termit/blob/main/docs/THREAT_MODEL.md) | adversaries, mitigations, residual risk, what is deliberately not defended |
| [Implementation plan](https://github.com/shogun-kub/termit/blob/main/docs/IMPLEMENTATION_PLAN.md) | milestones, acceptance criteria, risks |
| [Questions](https://github.com/shogun-kub/termit/blob/main/docs/QUESTIONS.md) | decisions taken and questions still open |
| [Changelog](https://github.com/shogun-kub/termit/blob/main/CHANGELOG.md) | what each release changed — [Русский](https://github.com/shogun-kub/termit/blob/main/CHANGELOG.ru.md) |

## The short version

```bash
# on the server (Debian 13, ports 80/443 free, DNS pointing at it)
curl -fsSLO https://github.com/shogun-kub/termit/releases/latest/download/mn.sh
sh mn.sh --domain mn.example.com --email you@example.com
termit-mn invite create --note "node-a"              # prints the code once

# on the node (Debian 13, ports 80/443 free, DNS pointing at it)
curl -fsSLO https://github.com/shogun-kub/termit/releases/latest/download/uv.sh
sh uv.sh --wizard
```

Then `termit-uv status` prints the subscription URL to paste into a client, and `termit-mn status`
shows the mesh. The installer verifies the release against its `SHA256SUMS` and refuses anything it
cannot verify.

## What it is, and what it is not

**It is** a way for a handful of people to share several proxy paths without trusting a commercial
service: each node is owned by one person, credentials are per pair, and a blocked address costs one
path rather than the network.

**It is not** a commercial tunnel service, a reseller panel, or a mesh of strangers. Membership is by
invite, every node belongs to somebody the operator knows, and nothing is metered.

Deliberate choices worth knowing before you deploy:

- **The management server never carries traffic.** If it goes down, established connections keep
  working; only membership changes stop.
- **Only proxied traffic uses WARP.** SSH, the decoy site and certificate renewal always take the
  node's own path. Termit never touches host routing, and its firewall exists only after somebody
  types `termit-uv firewall on`.
- **A failed check is not a failed node.** A probe that cannot produce a verdict leaves the node's
  state alone; only a genuine negative result moves it out of the mesh.
- **No secrets in logs or metrics.** Logs carry node identifiers; `/metrics` is loopback-only and
  carries no inventory.

## Repository

- Source, issues and releases: <https://github.com/shogun-kub/termit>
- Newest release: [`v0.4.1`](https://github.com/shogun-kub/termit/releases/latest) — M1–M5 are
  implemented and verified on a three-machine acceptance lab; the release pipeline builds verified
  artifacts for linux/amd64 and linux/arm64.
- Licence: [AGPL-3.0](https://github.com/shogun-kub/termit/blob/main/LICENSE).
