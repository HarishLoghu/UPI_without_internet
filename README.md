# UPI Offline Mesh — Demo

> **Built and documented by [Harish Loghu](https://github.com/HarishLoghu)**

A Spring Boot backend that demonstrates **offline UPI payments routed through a Bluetooth-style mesh network**.

Imagine you're in a basement, stadium, or rural area with **zero internet connectivity**. You need to send ₹500 to your friend. Normal UPI fails. This project solves that:

- Your phone **encrypts** the payment (strangers can't read it)
- The packet **hops device-to-device** through nearby phones via Bluetooth mesh
- When *any* phone walks outside and gets 4G, it **silently uploads** the packet to this backend
- The backend **decrypts, deduplicates, and settles** the payment

This repo is the **Spring Boot server side** of that system, plus a full **software simulator** of the mesh — so you can demo the entire flow on a single laptop without any real Bluetooth hardware.

---

## 👨‍💻 About This Project

I built and studied this project to deeply understand how fintech systems handle real-world challenges:

- **Hybrid Encryption** (RSA + AES-GCM) — how payments stay private through untrusted relay devices
- **Idempotency** — how the same payment arriving from 5 different phones settles exactly once
- **Gossip Protocol** — how packets spread through a mesh network without a central coordinator
- **ACID Transactions** — how @Transactional ensures money is never lost between debit and credit
- **Optimistic Locking** — how @Version prevents concurrent threads from corrupting account balances

---

## Table of Contents

1. [What This Demo Proves](#what-this-demo-proves)
2. [How to Run It](#how-to-run-it)
3. [The Demo Flow (Step by Step)](#the-demo-flow-step-by-step)
4. [Architecture](#architecture)
5. [The Three Hard Problems and How They're Solved](#the-three-hard-problems-and-how-theyre-solved)
6. [File-by-File Walkthrough](#file-by-file-walkthrough)
7. [Key Concepts Explained](#key-concepts-explained)
8. [API Reference](#api-reference)
9. [Tests](#tests)
10. [Production Considerations](#production-considerations)

---

## What This Demo Proves

The system demonstrates three things working end to end:

1. **A payment can travel through untrusted intermediaries** without any relay device being able to read or tamper with it — via Hybrid RSA + AES-GCM encryption.
2. **Even if the same payment arrives simultaneously from multiple bridge nodes, it settles exactly once** — via atomic idempotency using `ConcurrentHashMap.putIfAbsent` on the ciphertext's SHA-256 hash.
3. **A tampered or replayed packet is rejected** before it touches the ledger — AES-GCM authentication detects any byte-level modification.

---

## How to Run It

### Prerequisites

- **JDK 17 or newer** on your PATH. Check with `java -version`.
- **Maven 3.6+** installed. Check with `mvn -version`.
- No database, no Redis, no external dependencies. Just Java + Maven.

### Run on Windows

```cmd
cd UPI_without_internet
mvn spring-boot:run
```

### Run on Mac/Linux

```bash
mvn spring-boot:run
```

The first run downloads dependencies (~80 MB). Subsequent runs start in seconds.

### Open the Dashboard

Once you see `Started UpiMeshApplication in X.XXX seconds`, open:

**[http://localhost:8080](http://localhost:8080)**

You'll see a dark dashboard with 4 control buttons to drive the full demo.

---

## The Demo Flow (Step by Step)

### Step 1 — Inject a Payment into the Mesh

Fill in: Sender (Alice), Receiver (Bob), Amount (₹500), PIN → Click **"📤 Inject into Mesh"**

**What happens on the backend:**
- Builds a `PaymentInstruction` with a unique nonce and current timestamp
- Generates a fresh AES-256 key
- Encrypts the JSON with AES-GCM (authenticated encryption)
- Encrypts the AES key with the server's RSA-2048 public key
- Packs into a `MeshPacket` with TTL = 5
- Hands to `phone-alice` (an offline virtual device)

### Step 2 — Run Gossip Rounds

Click **"🔄 Run Gossip Round"** twice.

Each round: every device broadcasts all its packets to every other device. TTL decrements per hop.

- After Round 1: all 5 virtual phones hold the packet (TTL=4)
- After Round 2: still all phones, TTL lower

In a real system, this happens organically as people walk near each other.

### Step 3 — Bridge Node Uploads

Click **"📡 Bridges Upload to Backend"**

`phone-bridge` is the only device with `hasInternet=true`. This simulates that phone walking outside and getting 4G. It POSTs every packet to `/api/bridge/ingest`.

**Backend pipeline:**
1. SHA-256 hash the ciphertext
2. `IdempotencyService.claim(hash)` — atomic `putIfAbsent`
3. RSA-decrypt to recover the AES key
4. AES-GCM decrypt to recover the `PaymentInstruction`
5. Freshness check — reject if `signedAt` is older than 24 hours
6. `@Transactional` debit sender, credit receiver

Watch the **Account Balances** and **Transaction Ledger** update live.

### Step 4 — Prove Idempotency

Click **"📡 Bridges Upload"** again. The same packet arrives again.

```
SHA-256 hash → already in idempotency cache → REJECTED as duplicate ❌
```

Alice's balance does NOT change. Money is never debited twice. ✅

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                  SENDER PHONE (offline)                       │
│  PaymentInstruction { sender, receiver, amount, pinHash,      │
│                       nonce, signedAt }                       │
│              │                                                │
│              ▼  Hybrid Encrypt (RSA + AES-GCM)               │
│   MeshPacket { packetId, ttl=5, ciphertext }                  │
└─────────────────────────────┬────────────────────────────────┘
                              │ Bluetooth gossip (simulated)
                              ▼
    ┌──────────┐  hop   ┌──────────┐  hop   ┌──────────┐
    │ alice    │───────▶│ stranger │───────▶│  bridge  │◀── walks outside
    └──────────┘        └──────────┘        └────┬─────┘     gets 4G
                                                 │
                                                 ▼ HTTPS POST
┌──────────────────────────────────────────────────────────────┐
│                  SPRING BOOT BACKEND                          │
│                                                               │
│  /api/bridge/ingest                                           │
│       │                                                       │
│       ▼                                                       │
│  1. SHA-256 hash ciphertext                                   │
│  2. IdempotencyService.claim(hash)  ← ConcurrentHashMap       │
│  3. RSA decrypt → get AES key                                 │
│  4. AES-GCM decrypt → PaymentInstruction                      │
│  5. Freshness check (signedAt within 24h)                     │
│  6. @Transactional debit + credit                             │
└──────────────────────────────────────────────────────────────┘
```

---

## The Three Hard Problems and How They're Solved

### Problem 1: Privacy Through Untrusted Relays

Relay phones carry the payment but must NOT be able to read or modify it.

**Solution: Hybrid Encryption**

```
Fresh AES-256 key generated per packet
Payment JSON  ──AES-GCM──▶  ciphertext  (authenticated — tampering detected)
AES key       ──RSA-OAEP──▶  encryptedKey
Packet = [encryptedKey (256B)] + [IV (12B)] + [ciphertext]
```

- RSA alone can't encrypt large payloads (~214 byte max for 2048-bit)
- AES alone has the key exchange problem
- Combined: AES encrypts payload, RSA secures the AES key
- Same pattern used by TLS, Signal, PGP, WhatsApp

### Problem 2: Idempotency — Settle Exactly Once

Multiple bridge nodes may deliver the same packet simultaneously.

**Solution: Atomic compare-and-set on ciphertext hash**

```java
// ConcurrentHashMap.putIfAbsent = atomic check-and-insert
// Returns null  → first time → PROCESS ✅
// Returns value → duplicate  → REJECT  ❌
return seen.putIfAbsent(sha256(ciphertext), Instant.now()) == null;
```

Why hash the **ciphertext** and not the `packetId`?
- Relay phones can forge `packetId` (it's just an outer field)
- The ciphertext is AES-GCM authenticated — any modification throws an exception
- Same payment = same ciphertext = same hash. Always.

In production: replace `ConcurrentHashMap` with **Redis SETNX + TTL** for distributed idempotency.

### Problem 3: Atomicity — No Money Lost in Transit

A crash between debit and credit must not destroy funds.

**Solution: `@Transactional` + `@Version` optimistic locking**

```java
@Transactional  // All-or-nothing: both save or both roll back
public Transaction settle(PaymentInstruction instruction) {
    sender.setBalance(sender.getBalance().subtract(amount));    // DEBIT
    receiver.setBalance(receiver.getBalance().add(amount));     // CREDIT
    accounts.save(sender);    // If this crashes → entire transaction rolls back
    accounts.save(receiver);
}
```

`@Version` on `Account` provides optimistic locking as a second safety layer — if two threads somehow slip past idempotency, the second update throws `OptimisticLockException` instead of silently corrupting the balance.

---

## File-by-File Walkthrough

```
src/main/java/com/demo/upimesh/
│
├── UpiMeshApplication.java          → Spring Boot entry point
│
├── config/
│   └── AppConfig.java               → Enables @Scheduled for idempotency eviction
│
├── crypto/
│   ├── ServerKeyHolder.java         → Generates RSA-2048 keypair on startup (@PostConstruct)
│   └── HybridCryptoService.java     → encrypt(), decrypt(), hashCiphertext()
│
├── model/
│   ├── PaymentInstruction.java      → The secret payment payload (inside ciphertext)
│   ├── MeshPacket.java              → The outer envelope that hops between phones
│   ├── Account.java                 → Bank account with @Version optimistic lock
│   ├── AccountRepository.java       → JPA repository
│   ├── Transaction.java             → Immutable ledger entry
│   └── TransactionRepository.java   → JPA repository
│
├── service/
│   ├── MeshSimulatorService.java    → 5 virtual devices, gossip rounds, bridge flush
│   ├── VirtualDevice.java           → Single phone node: deviceId, hasInternet, packets
│   ├── BridgeIngestionService.java  → Full pipeline: hash→idempotency→decrypt→settle
│   ├── IdempotencyService.java      → ConcurrentHashMap.putIfAbsent + scheduled eviction
│   ├── SettlementService.java       → @Transactional debit/credit
│   └── DemoService.java             → Seeds 4 demo accounts on startup
│
└── controller/
    ├── DashboardController.java     → Serves the Thymeleaf dashboard at GET /
    └── ApiController.java           → REST endpoints for the dashboard buttons
```

---

## Key Concepts Explained

### Hybrid Encryption (RSA + AES-GCM)

| Algorithm | Type | Purpose | Limit |
|---|---|---|---|
| AES-256-GCM | Symmetric | Encrypt payload + authenticate | Any size |
| RSA-2048-OAEP | Asymmetric | Encrypt the AES key | ~214 bytes max |

AES-GCM adds a 16-byte authentication tag. Any single-bit modification to the ciphertext causes decryption to throw — making relay tampering impossible.

### Gossip Protocol + TTL

Each virtual device broadcasts all packets to all others every gossip round. TTL starts at 5 and decrements each hop. At TTL=0 the packet is dropped.

Real-world use: Apache Cassandra uses gossip for cluster membership. DynamoDB uses it for anti-entropy replication.

### Idempotency

An operation is idempotent if doing it 100 times has the same effect as doing it once. `ConcurrentHashMap.putIfAbsent` is the atomic primitive that makes this work — even with 1000 concurrent threads, exactly one wins.

### ACID Transactions

`@Transactional` gives us **Atomicity** — the A in ACID. Debit + credit are one unit. Either both commit or both roll back. The H2 in-memory database supports full ACID semantics.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Dashboard HTML |
| GET | `/api/state` | Full mesh + ledger state (polled by dashboard) |
| GET | `/api/server-key` | RSA public key (base64) |
| POST | `/api/mesh/inject` | Create and inject a payment into the mesh |
| POST | `/api/mesh/gossip` | Run one gossip round |
| POST | `/api/mesh/flush` | Bridge nodes upload all packets to backend |
| POST | `/api/mesh/reset` | Reset mesh to initial state |
| GET | `/h2-console` | H2 database web console |

---

## Tests

Run all tests:
```cmd
mvn test
```

The key test is `IdempotencyConcurrencyTest`:

```java
// Fires 3 threads simultaneously at BridgeIngestionService.ingest()
// with the same packet. Asserts exactly 1 settles, 2 are rejected.
mvn test -Dtest=IdempotencyConcurrencyTest
```

This is the most important test — it proves the idempotency engine is correct under concurrent load.

---

## Production Considerations

| This Demo | Production Replacement |
|---|---|
| H2 in-memory database | PostgreSQL / MySQL |
| ConcurrentHashMap | Redis SETNX + TTL |
| RSA key in memory | AWS KMS / HashiCorp Vault (HSM) |
| Simulated Bluetooth | Android BLE Mesh / Google Nearby Connections API |
| Single server instance | Horizontally scaled with load balancer |
| No auth on endpoints | OAuth2 / JWT authentication |

The server-side logic (encryption, idempotency, settlement) is production-grade.
The mesh simulator is intentionally simplified for demo purposes.

---

## Tech Stack

- **Java 17**
- **Spring Boot 3.3.5** — REST API, dependency injection, auto-configuration
- **Spring Data JPA** — Repository pattern, @Transactional, @Version
- **H2 Database** — In-memory, zero setup
- **Thymeleaf** — Server-side HTML dashboard
- **Java Cryptography Architecture (JCA)** — RSA-OAEP, AES-256-GCM, SHA-256

---

*Built and documented by [Harish Loghu](https://github.com/HarishLoghu)*
