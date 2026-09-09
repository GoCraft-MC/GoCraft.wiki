# GoCraft Wiki

A native-Go Minecraft server built from scratch around an **edition-agnostic core**.

> **Java Edition 1.21.4** · **Bedrock Edition 1.26.45** · **Cross-play** · **No JVM**

> ⚠️ GoCraft is early experimental software. It is **not production-ready** and should not be exposed as a public server. Expect breaking changes during development.

---

## What is GoCraft?

GoCraft is a native Go implementation of a Minecraft server written from scratch. It is **not** a Paper fork, does **not** use the JVM, and is **not** a drop-in replacement for any existing server software.

Both Java and Bedrock clients connect to the **same** server, share the **same** world and entities, and see each other in real time — with **no external proxy** required.

Unlike proxy translators such as Geyser, GoCraft is not a protocol converter. Both the Java and Bedrock adapters read from one canonical game core and each produce their own native wire format. See [[Architecture]].

---

## Compatibility

| Client | Status |
| --- | --- |
| Minecraft: Java Edition 1.21.4 (protocol 769) | Active development target |
| Minecraft: Bedrock Edition 1.26.45 (protocol 2169) | Beta — full cross-play support |
| Other versions | Not supported |

---

## Highlights

- **No JVM** — pure Go, single binary, low memory footprint
- **Java + Bedrock cross-play** — both editions share the same canonical world and entity simulation
- **Custom items** — define items in YAML; GoCraft auto-generates Java resource packs and Bedrock behavior packs at startup
- **Permission editor** — browser-based group editor via bytebin relay, no inbound port needed
- **MiniMessage** — gradients, hex colors, and glyphs in chat, prefixes, and item names
- **Resource packs** — push `.mcpack`, `.zip`, and `.mcaddon` files to Bedrock clients; serve Java packs automatically
- **Native Go plugins** — isolated processes with owned events, commands, scheduling, and configuration
- **Persistent world** — Anvil region files, autosaves, atomic writes, memory-mode option
- **Data-driven** — block states, item IDs, entity types, biomes, and packet IDs loaded from versioned JSON at startup

---

## Documentation map

| Page | What it covers |
| --- | --- |
| [[Getting Started]] | Clone, build, run, and connect a client |
| [[Configuration]] | Full `server.yml` reference and environment overrides |
| [[Commands]] | Every built-in command and its permission node |
| [[Permissions]] | Group-based permissions and the browser editor |
| [[Bedrock and Cross-Play]] | Bedrock setup, shared features, packs, limitations |
| [[Custom Items]] | Cross-edition custom item system |
| [[Native Go Plugins]] | Plugin lifecycle, events, commands, packaging |
| [[Architecture]] | Core design, adapter pattern, block identity |
| [[Project Structure]] | Directory-by-directory tour of the codebase |
| [[Contributing]] | Rules for keeping the core edition-neutral |
| [[FAQ]] | Common questions |

---

## Development status

| Milestone | Status |
| --- | --- |
| 1–3 — Handshake, login, configuration | Complete |
| 4–5 — World, chunk streaming, movement | Complete |
| 6–7 — Multiplayer sync, chat | Complete |
| 8–10 — Block interaction, persistence, inventory | Complete |
| 11–13 — Entity system, commands, data-driven registries | Complete |
| 14 — Bedrock adapter | Beta |
| Custom items (Java + Bedrock) | In progress |
| 15 — Go plugin API | Experimental |

---

## Community & license

- Discord: <https://discord.gg/Her3JEWWdj>
- License: **GNU General Public License v3.0 (GPL-3.0)**
- Copyright © 2026 Oreo Studios — [oreostudios.fr](https://oreostudios.fr)

Minecraft is a trademark of Microsoft. GoCraft is an independent project and is not affiliated with or endorsed by Mojang Studios or Microsoft.
