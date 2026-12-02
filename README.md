# 🏛️ SovereignDB (`sovereign-db-dist`) — Official Distribution & Verification Hub

> **High-Speed Bare-Metal NVMe SQLite WAL Engine, Hybrid Logical Clocks & Merkle-DAG Replication**  
> *Zero cloud dependencies • Pure safe Rust • Musl static standalone binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.3.0-brightgreen.svg)](https://github.com/rmediatech/sovereign-db-dist/releases/tag/v0.3.0)
[![Sovereign Lineage: 4E428019A109578B](https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg)](https://rmediatech.com)
[![Standard: SOVEREIGN-SIBLING-01](https://img.shields.io/badge/standard-SOVEREIGN--SIBLING--01-green.svg)](https://rmediatech.com)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![Reality Crucible](https://img.shields.io/badge/Reality%20Crucible-16%2F16%20Passed%20(100%25)-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20(Musl%20Static)-blue.svg)](#)
[![Arch](https://img.shields.io/badge/Arch-x86__64%20%7C%20aarch64-blueviolet.svg)](#)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Security Standard](https://img.shields.io/badge/security-AGY--RULE--SOVEREIGN-green.svg)](https://rmediatech.com)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/sovereign_db_emblem.svg" alt="SovereignDB Mathematical Emblem" width="180" />
</p>

---

## 🏛️ Overview

**SovereignDB** is an enterprise-grade, zero-cloud bare-metal persistence and replication engine engineered in 100% safe Rust. Designed to liberate developers from managed cloud database feudalism (Supabase, AWS RDS, Neon) and egress tolls, SovereignDB operates directly on dedicated NVMe storage with microsecond query evaluation and mathematical anti-double-spend guarantees.

### Core Capabilities
* **$0/Month Zero-SaaS Bare-Metal Engine**: Operates directly on local NVMe SSDs with 256MB direct memory mapping (`PRAGMA mmap_size = 256MB`), eliminating remote network hops and subscription taxes.
* **Mathematical Anti-Double-Spend Concurrency**: Enforces atomic conditional updates (`UPDATE ... WHERE balance >= :cost`), eliminating race condition double-spending under concurrent multi-node workloads.
* **Hybrid Logical Clocks (HLC) & Merkle-DAG Replication**: Combines monotonic physical time with Lamport logical counters and Merkle-DAG WAL delta streaming for convergent multi-node replica synchronization.
* **Cryptographic Merkle Provenance**: State transitions emit structured 5W1H micro-provenance records anchored directly to cryptographic hash chains via `sovereign-ledger`.
* **Single Standalone Static Binary**: Statically linked against Musl libc, self-contained, with $<20\text{MB}$ memory footprint.

---

## 📦 Binary Verification & Download

Verified standalone binaries are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Architecture | Checksum (SHA-256) | Vault Download |
| :--- | :--- | :--- | :--- |
| **Linux (Static Musl)** | `x86_64` | `034e455170f976113a77e2f6b983997af2f3c8c32519efaa132487abe3a0be25` | [Download (8.8 MB)](https://rmediatech.com/bin/sovereign-db) |

### 1-Click Stream Download & Installation
```bash
# 1-Click Stream Install
curl -sSL https://rmediatech.com/install/sovereign-db | sh

# Or Direct Binary Download
curl -sSL https://rmediatech.com/bin/sovereign-db -o sovereign-db
chmod +x sovereign-db
```

### Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)
All releases are cryptographically sealed by `Rick Walker (Sovereign Release Signing Key) <rick@rmediatech.com>` (Key ID: `4E428019A109578B`):

```bash
# Import Public Key
curl -sSL https://rmediatech.com/SOVEREIGN_RELEASE_KEY.asc | gpg --import

# Verify Detached OpenPGP Signature
curl -sSL https://rmediatech.com/signatures/sovereign-db -o sovereign-db.asc
gpg --verify sovereign-db.asc sovereign-db
```

---

## 🚀 Quickstart

```bash
# Start sovereign database engine with local WAL database
sovereign-db --db /var/lib/sovereign-db/data.db

# Perform hot online backup and WAL checkpoint truncation
sovereign-db checkpoint --truncate

# Inspect replication status and HLC vector clocks
sovereign-db replication status
```

---

## 🏛️ Mythological Lineage: Djed (جد) & The Unyielding Pillar of Osiris

* **The Nilotic Foundation Pillar**: In ancient Nilotic civilization, the **Djed** pillar represented the immutable backbone and eternal stability of Osiris. It symbolized endurance, continuous structural integrity, and the sacred promise that whatever is built upon this foundation will never collapse or sink.
* **Sovereign Architectural Role**: In our software fleet, **`sovereign-db`** serves as the rock-solid persistence spine. Operating directly on encrypted NVMe SSDs with zero-cloud autonomy, it eliminates cloud SaaS lock-in, ensures atomic SQLite WAL consistency, and executes microsecond queries with zero external dependencies.

---

## 🤝 Universal Sovereign Sibling Bloodline (`SOVEREIGN-SIBLING-01`)

Every compiled `sovereign-db` binary embeds the immutable Sovereign Lineage Watermark (`4E428019A109578B`) and canary token preimage. When sibling daemons (`vigil`, `optic`, `phylax`, `propylea`, `vox`, `conduit`) access the database over local UDS or private mesh channels:

* **Authenticated Sibling Concurrency**: Sibling processes execute a constant-time HMAC-SHA256 handshake ($\le 60$s anti-replay window) unlocking unthrottled concurrent read connections and atomic transaction isolation.
* **Fleet Governance**: Governed locally and across nodes via [`sovereign-sibling`](../sovereign-sibling) and the `sibling` CLI for instant node authorization, quarantine, or revocation.

---

## 🧪 The Tri-Dimensional Reality Crucible (`SOVEREIGN-REALITY-3D-01`)

> *"A crucible is where raw metal enters the white-hot furnace to burn away every single impurity until only pure, unbreakable gold remains."*

We permanently reject superficial mocks. `sovereign-db` is tempered across a **Tri-Dimensional Reality Crucible**:

1. **Dimension 1: The Golden Path & High-Throughput NVMe Conformance**:
   - Microsecond query evaluation with 256MB direct memory mapping (`PRAGMA mmap_size = 256MB`) directly on NVMe storage.
   - Smooth, non-blocking concurrent reads with zero lock contention.
2. **Dimension 2: The Adversarial Red Crucible (Anti-Double-Spend & Corruption Defense)**:
   - Evaluated against live weaponized concurrency races: atomic conditional updates (`UPDATE ... WHERE balance >= :cost`) mathematically preventing double-spending.
   - Hostile SQL injection payloads are strictly neutralized by compiled parameterized prepared statements.
3. **Dimension 3: Ambient Environmental Chaos & Storage Physics**:
   - Resilient against dirty power loss and SIGKILL aborts via SQLite WAL atomic commits and automatic checkpoint recovery with zero data loss.

```bash
# Verify cryptographic provenance canary via Aletheia
$ aletheia scan /path/to/sovereign-db

# Verify detached OpenPGP signature
$ gpg --verify sovereign-db.asc sovereign-db
```

---

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by Rick Walker (`4E428019A109578B`).
