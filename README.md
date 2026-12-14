# Dext benchmarks

*[Versione italiana](README.it.md)*

How a REST server built on [Dext](https://github.com/dotpas/dext) (Delphi, by Cesar Romero) compares with
Rust, Go, .NET, Node and Spring Boot: the same machine, the same database, the same four tests. First run on
5-6 November 2026, with Dext 1.0.1 and the changes we proposed for its HTTP.sys and IOCP socket engines; second
run on 11 December 2026, after those changes were merged into Dext main. Each run was measured without security
and with a JWT check on every request.

> **What the "Dext" rows measure.** Our test server is **DextBridge** (our data-access library on ZeosLib)
> running on Dext. The numbers are Dext + DextBridge + ZeosLib, not Dext alone. The other servers are written
> with the usual libraries of their platform, without an ORM. The sources of the test servers are not in this
> repository; they are available on request.

## 11 December 2026: the fixes are in Dext main

Between 8 and 11 November the changes we proposed were merged into Dext main
([#279](https://github.com/dotpas/dext/pull/279), [#280](https://github.com/dotpas/dext/pull/280),
[#281](https://github.com/dotpas/dext/pull/281), [#282](https://github.com/dotpas/dext/pull/282), and with them
[#284](https://github.com/dotpas/dext/pull/284), [#285](https://github.com/dotpas/dext/pull/285),
[#289](https://github.com/dotpas/dext/pull/289)). On 11 December 2026 we ran the whole benchmark again, with the same
rules, on Dext main (commit `c87ff1c6` of 18 November 2026) and DextBridge of that day. The same binary ran twice:
with the HTTP.sys engine (with the option of #281, `WithSkipIocpOnSuccess`, turned on) and with the IOCP socket
engine. Dext 1.0.1, the two November builds with the fixes and all the other servers were measured again in the
same run, so the numbers of this section compare with each other, not with the November tables.

### In short

- **Select 1 record and Select 50 records**: Dext with the IOCP socket engine has the most requests per second
  in every case, without and with security, at 50 and at 200 connections (Dext main, or the November build with
  sockets, which is within 2% of it). At 50 connections Dext main with sockets is 6% and 5% ahead of Rust without
  security, 11% ahead with the JWT check. With HTTP.sys, Dext main is 7% and 2% behind Rust without security; with
  the JWT check it is 3% behind on Select 1 and 2% ahead on Select 50.
- **What was merged performs like the November builds**: on Select 1 without security Dext main gives 33,507
  requests per second with sockets and 29,373 with HTTP.sys, the November builds 33,460 and 30,685. Differences of a
  few percent are within the noise of this machine.
- **Insert 100 records**: between 1,974 and 2,336 batches per second for everybody except Node and Spring Boot;
  PostgreSQL is the limit, the differences are within the noise.
- **Ping (no database)**: without security Node with 6 processes, Rust, Go and .NET are ahead and Dext is at
  92,000-96,000 requests per second; with the JWT check .NET and Rust (about 100,000) are ahead of Dext main with
  sockets (96,456) and Go (96,177).
- **CPU per request** (Select 1 record, without security): Rust 88 µs, Dext main with sockets 101, Go 110,
  .NET 111, Dext main with HTTP.sys 117 (for HTTP.sys part of the work runs in the Windows kernel and is not
  counted, see [How to read the numbers](#how-to-read-the-numbers)).
- **Memory** (working set): Dext main 71-72 MB with sockets and 83-93 MB with HTTP.sys, Dext 1.0.1 up to 226 MB;
  Rust 15, Go 45-46, .NET 119-122.
- **The machine** was about 5% slower than in November, and its speed moved by about 7% during the run (CPU
  calibration before, in the middle and after: in [`data/`](data/)). The alternated order of the rounds spreads
  that over every server.
- **How the socket engine was run**: Dext main does not offer yet a public option to choose the socket engine on
  Windows (a factory for `UseServerFactory` is planned, see
  [Discussion #283](https://github.com/dotpas/dext/discussions/283)), so our test server swaps the engine of the
  native server itself. Dext calls the socket engine experimental until it has connection timeouts and TLS: a
  server exposed to the internet needs HTTP.sys or a TLS-terminating proxy in front of it today.
- **Errors**: only Spring Boot, 141 without security and 43 with the JWT check, all in Insert 100 at 200
  connections.

### Results

All numbers: median of three rounds, best value of each column in **bold**. Server CPU and memory are
measured on the server process (all processes for Node with 6). The raw data are in [`data/`](data/).

#### 11 December, without security


**Ping (no database)** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext main (IOCP sockets) | 94,814 (2.0) | 96,632 (4.0) |
| Dext main (HTTP.sys) | 92,482 (2.0) | 87,949 (4.1) |
| Dext 1.0.1 (HTTP.sys) | 93,655 (2.0) | 88,881 (4.0) |
| November build with the fixes (IOCP sockets) | 96,268 (2.0) | 94,695 (4.0) |
| November build with the fixes (HTTP.sys) | 92,827 (2.0) | 89,121 (4.0) |
| Rust 1.99 · axum | 112,020 (1.4) | 83,968 (5.2) |
| Go 1.27 · net/http | 106,640 (2.2) | 116,267 (3.7) |
| .NET 10 · Kestrel | 100,812 (2.0) | 98,562 (4.0) |
| Node 24 · Fastify, 6 processes | **121,232 (2.0)** | **121,036 (5.4)** |
| Node 24 · Fastify, 1 process | 21,070 (5.8) | 18,452 (32.3) |
| Spring Boot 4.1 · Java 21 | 86,070 (1.9) | 81,434 (6.0) |

**Select 1 record** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext main (IOCP sockets) | **33,507 (2.4)** | 32,631 (7.6) |
| Dext main (HTTP.sys) | 29,373 (2.8) | 29,883 (8.2) |
| Dext 1.0.1 (HTTP.sys) | 30,119 (2.9) | 30,004 (8.5) |
| November build with the fixes (IOCP sockets) | 33,460 (2.3) | **33,321 (7.7)** |
| November build with the fixes (HTTP.sys) | 30,685 (2.6) | 29,080 (8.6) |
| Rust 1.99 · axum | 31,489 (2.5) | 30,686 (7.8) |
| Go 1.27 · net/http | 30,620 (4.0) | 29,877 (10.0) |
| .NET 10 · Kestrel | 21,132 (7.4) | 20,988 (17.9) |
| Node 24 · Fastify, 6 processes | 14,523 (10.7) | 14,371 (39.8) |
| Node 24 · Fastify, 1 process | 6,281 (16.6) | 5,886 (59.2) |
| Spring Boot 4.1 · Java 21 | 22,083 (5.9) | 23,162 (15.3) |

**Select 50 records** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext main (IOCP sockets) | **16,358 (4.4)** | **16,452 (15.9)** |
| Dext main (HTTP.sys) | 15,271 (4.8) | 15,410 (16.1) |
| Dext 1.0.1 (HTTP.sys) | 15,626 (4.9) | 15,518 (15.7) |
| November build with the fixes (IOCP sockets) | 16,212 (5.2) | 16,135 (16.5) |
| November build with the fixes (HTTP.sys) | 15,347 (5.6) | 15,214 (16.6) |
| Rust 1.99 · axum | 15,523 (5.0) | 15,417 (16.1) |
| Go 1.27 · net/http | 11,956 (8.2) | 12,199 (21.1) |
| .NET 10 · Kestrel | 14,553 (9.8) | 14,246 (27.4) |
| Node 24 · Fastify, 6 processes | 7,637 (19.1) | 7,608 (56.9) |
| Node 24 · Fastify, 1 process | 2,075 (52.0) | 2,027 (153.9) |
| Spring Boot 4.1 · Java 21 | 12,176 (10.2) | 11,951 (30.6) |

**Insert 100 records** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext main (IOCP sockets) | 2,232 (66.3) | 2,262 (184.4) |
| Dext main (HTTP.sys) | 2,257 (69.4) | 2,297 (171.7) |
| Dext 1.0.1 (HTTP.sys) | 2,257 (74.2) | 2,278 (192.2) |
| November build with the fixes (IOCP sockets) | 2,265 (62.9) | 2,310 (179.8) |
| November build with the fixes (HTTP.sys) | **2,316 (56.3)** | **2,328 (183.8)** |
| Rust 1.99 · axum | 2,176 (72.6) | 2,243 (200.3) |
| Go 1.27 · net/http | 2,242 (62.1) | 2,280 (206.3) |
| .NET 10 · Kestrel | 2,082 (72.1) | 2,079 (285.2) |
| Node 24 · Fastify, 6 processes | 1,885 (77.2) | 2,004 (273.1) |
| Node 24 · Fastify, 1 process | 1,176 (66.7) | 1,200 (234.5) |
| Spring Boot 4.1 · Java 21 | 1,856 (170.2) | 1,936 (1105.6) |

**CPU per request, µs, 50 connections (server user + kernel; PostgreSQL)**

| server | Ping (no database) | Select 1 record | Select 50 records | Insert 100 records |
|---|---:|---:|---:|---:|
| Dext main (IOCP sockets) | 17 + 17 | 55 + 46; 78 | 115 + 53; 187 | 379 + 151; 1,089 |
| Dext main (HTTP.sys) | 16 + 34 | 57 + 60; 79 | 117 + 72; 194 | 389 + 171; 1,091 |
| Dext 1.0.1 (HTTP.sys) | 17 + 34 | 54 + 59; 79 | 113 + 69; 191 | 370 + 156; 1,059 |
| November build with the fixes (IOCP sockets) | 18 + 18 | 53 + 43; 78 | 115 + 52; 189 | 379 + 137; 1,086 |
| November build with the fixes (HTTP.sys) | 17 + 34 | 53 + 58; 79 | 115 + 73; 191 | 371 + 162; 1,114 |
| Rust 1.99 · axum | 11 + 17 | 41 + 47; 74 | 140 + 57; 178 | 364 + 133; 1,191 |
| Go 1.27 · net/http | 27 + 21 | 56 + 54; 78 | 200 + 75; 192 | 625 + 277; 985 |
| .NET 10 · Kestrel | 29 + 25 | 67 + 44; 164 | 121 + 46; 229 | 375 + 150; 1,302 |
| Node 24 · Fastify, 6 processes | 30 + 15 | 176 + 55; 157 | 472 + 63; 220 | 795 + 150; 1,261 |
| Node 24 · Fastify, 1 process | 29 + 18 | 114 + 42; 277 | 418 + 53; 564 | 737 + 118; 1,713 |
| Spring Boot 4.1 · Java 21 | 23 + 37 | 103 + 69; 87 | 198 + 75; 216 | 881 + 252; 1,505 |

**Memory, MB, highest value over all tests (working set / private bytes)**

| server | working set | private bytes |
|---|---:|---:|
| Dext main (IOCP sockets) | 71 | 166 |
| Dext main (HTTP.sys) | 93 | 200 |
| Dext 1.0.1 (HTTP.sys) | 226 | 365 |
| November build with the fixes (IOCP sockets) | 105 | 172 |
| November build with the fixes (HTTP.sys) | 89 | 177 |
| Rust 1.99 · axum | 15 | 10 |
| Go 1.27 · net/http | 45 | 78 |
| .NET 10 · Kestrel | 119 | 76 |
| Node 24 · Fastify, 6 processes | 1,000 | 1,218 |
| Node 24 · Fastify, 1 process | 226 | 250 |
| Spring Boot 4.1 · Java 21 | 727 | 783 |

Errors (non-2xx or timeouts), all rounds: Spring Boot 4.1 · Java 21 141


#### 11 December, with a JWT check on every request


**Ping (no database)** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext main (IOCP sockets) | 96,456 (2.0) | 95,329 (4.0) |
| Dext main (HTTP.sys) | 92,660 (2.0) | 91,759 (4.0) |
| Dext 1.0.1 (HTTP.sys) | 87,080 (2.0) | 85,765 (4.0) |
| November build with the fixes (IOCP sockets) | 95,409 (2.0) | 93,531 (4.0) |
| November build with the fixes (HTTP.sys) | 90,369 (2.0) | 89,036 (4.0) |
| Rust 1.99 · axum | 100,333 (1.4) | 80,019 (5.5) |
| Go 1.27 · net/http | 96,177 (2.3) | **107,555 (4.0)** |
| .NET 10 · Kestrel | **100,572 (2.0)** | 100,933 (4.0) |
| Node 24 · Fastify, 6 processes | 33,881 (3.9) | 33,722 (19.8) |
| Node 24 · Fastify, 1 process | 5,547 (18.8) | 5,614 (68.3) |
| Spring Boot 4.1 · Java 21 | 78,814 (2.0) | 70,934 (6.5) |

**Select 1 record** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext main (IOCP sockets) | **32,741 (2.4)** | **32,753 (7.9)** |
| Dext main (HTTP.sys) | 28,584 (2.9) | 28,898 (9.2) |
| Dext 1.0.1 (HTTP.sys) | 28,776 (2.7) | 28,278 (8.7) |
| November build with the fixes (IOCP sockets) | 31,915 (2.4) | 30,966 (8.3) |
| November build with the fixes (HTTP.sys) | 29,308 (2.7) | 28,218 (9.0) |
| Rust 1.99 · axum | 29,563 (2.6) | 28,839 (8.4) |
| Go 1.27 · net/http | 27,644 (4.3) | 27,303 (10.8) |
| .NET 10 · Kestrel | 19,661 (6.6) | 20,491 (20.2) |
| Node 24 · Fastify, 6 processes | 10,125 (15.6) | 10,416 (54.0) |
| Node 24 · Fastify, 1 process | 3,002 (37.8) | 2,928 (110.1) |
| Spring Boot 4.1 · Java 21 | 21,199 (5.8) | 21,008 (16.7) |

**Select 50 records** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext main (IOCP sockets) | 16,368 (4.8) | **16,361 (15.0)** |
| Dext main (HTTP.sys) | 15,076 (5.2) | 15,448 (16.8) |
| Dext 1.0.1 (HTTP.sys) | 15,375 (4.8) | 15,489 (16.1) |
| November build with the fixes (IOCP sockets) | **16,504 (4.9)** | 15,947 (16.4) |
| November build with the fixes (HTTP.sys) | 15,372 (4.9) | 15,394 (16.3) |
| Rust 1.99 · axum | 14,763 (5.2) | 15,078 (16.4) |
| Go 1.27 · net/http | 11,654 (8.4) | 11,689 (21.4) |
| .NET 10 · Kestrel | 14,024 (11.8) | 13,880 (29.0) |
| Node 24 · Fastify, 6 processes | 6,017 (25.8) | 6,466 (87.6) |
| Node 24 · Fastify, 1 process | 1,578 (64.7) | 1,472 (189.4) |
| Spring Boot 4.1 · Java 21 | 11,403 (10.0) | 11,199 (32.2) |

**Insert 100 records** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext main (IOCP sockets) | 2,174 (65.9) | 2,331 (171.8) |
| Dext main (HTTP.sys) | 2,123 (65.2) | 2,182 (224.5) |
| Dext 1.0.1 (HTTP.sys) | 2,284 (70.4) | 2,295 (193.1) |
| November build with the fixes (IOCP sockets) | 2,186 (72.9) | 2,307 (178.6) |
| November build with the fixes (HTTP.sys) | **2,336 (68.8)** | **2,348 (182.7)** |
| Rust 1.99 · axum | 2,069 (68.0) | 2,176 (229.0) |
| Go 1.27 · net/http | 1,974 (66.3) | 2,161 (256.0) |
| .NET 10 · Kestrel | 2,108 (65.9) | 2,057 (229.3) |
| Node 24 · Fastify, 6 processes | 1,860 (80.5) | 2,020 (230.4) |
| Node 24 · Fastify, 1 process | 779 (102.1) | 902 (304.6) |
| Spring Boot 4.1 · Java 21 | 1,880 (170.3) | 1,861 (1004.1) |

**CPU per request, µs, 50 connections (server user + kernel; PostgreSQL)**

| server | Ping (no database) | Select 1 record | Select 50 records | Insert 100 records |
|---|---:|---:|---:|---:|
| Dext main (IOCP sockets) | 21 + 18 | 57 + 45; 76 | 120 + 51; 188 | 392 + 149; 1,164 |
| Dext main (HTTP.sys) | 19 + 33 | 62 + 60; 77 | 120 + 75; 190 | 388 + 173; 1,202 |
| Dext 1.0.1 (HTTP.sys) | 21 + 35 | 60 + 60; 80 | 120 + 73; 187 | 374 + 171; 1,120 |
| November build with the fixes (IOCP sockets) | 22 + 19 | 58 + 46; 77 | 124 + 51; 183 | 372 + 142; 1,128 |
| November build with the fixes (HTTP.sys) | 20 + 33 | 60 + 58; 78 | 123 + 73; 184 | 372 + 160; 1,061 |
| Rust 1.99 · axum | 18 + 17 | 53 + 47; 73 | 150 + 58; 184 | 425 + 148; 1,290 |
| Go 1.27 · net/http | 35 + 20 | 69 + 56; 80 | 214 + 78; 186 | 711 + 307; 1,091 |
| .NET 10 · Kestrel | 31 + 24 | 74 + 44; 165 | 131 + 48; 225 | 404 + 142; 1,386 |
| Node 24 · Fastify, 6 processes | 152 + 24 | 324 + 64; 173 | 628 + 80; 28 | 950 + 155; 452 |
| Node 24 · Fastify, 1 process | 151 + 28 | 275 + 57; 394 | 575 + 69; 615 | 1,162 + 134; 2,059 |
| Spring Boot 4.1 · Java 21 | 43 + 36 | 112 + 72; 89 | 224 + 79; 216 | 893 + 247; 1,549 |

**Memory, MB, highest value over all tests (working set / private bytes)**

| server | working set | private bytes |
|---|---:|---:|
| Dext main (IOCP sockets) | 72 | 167 |
| Dext main (HTTP.sys) | 83 | 193 |
| Dext 1.0.1 (HTTP.sys) | 211 | 345 |
| November build with the fixes (IOCP sockets) | 104 | 175 |
| November build with the fixes (HTTP.sys) | 82 | 198 |
| Rust 1.99 · axum | 15 | 10 |
| Go 1.27 · net/http | 46 | 79 |
| .NET 10 · Kestrel | 122 | 78 |
| Node 24 · Fastify, 6 processes | 957 | 1,131 |
| Node 24 · Fastify, 1 process | 217 | 242 |
| Spring Boot 4.1 · Java 21 | 757 | 827 |

Errors (non-2xx or timeouts), all rounds: Spring Boot 4.1 · Java 21 43

## 5-6 November 2026: the first run

The run published on 6 November, before the changes were merged: Dext 1.0.1 as released, and Dext 1.0.1 with the
changes we proposed (the rows "with proposed fixes").

### In short

- **Select 1 record and Select 50 records** (one query, JSON out): Dext with the socket engine has the most
  requests per second, without and with security. The nearest other server is Rust: 4-6% behind without
  security, 7-13% with the JWT check (where Dext keeps the verified token in a cache, see below). The others
  follow at a distance.
- **Insert 100 records**: everybody is between ~1,900 and ~2,430 batches per second (Node aside). Here the limit is PostgreSQL itself: on this machine it commits about 2,150 batches of 100 rows per
  second when driven by its own benchmark tool. The differences between servers are within the noise.
- **Ping (no database)**: without security Node with 6 processes, Rust (at 50 connections) and Go are ahead,
  and Dext is at 91,000-101,000 requests per second; with the JWT check Dext with sockets (101,000-104,000) is
  level with .NET, and with Go at 50 connections; Rust at 50 connections (111,000) and Go at 200 (124,000) are
  ahead. This test measures latency more than CPU, and on this
  machine it moves by up to ±20% depending on the moment (see [How to read the numbers](#how-to-read-the-numbers)).
- **Memory**: Dext with the proposed fixes uses 82-107 MB of RAM (working set), Dext 1.0.1 as released
  211-220 MB; Rust 15, Go 44, .NET 122, Node and Spring more. The private bytes of Dext are higher than its
  working set, and we explain why below.
- **CPU per request** (Select 1 record, without security): Rust about 84 µs, Dext with sockets 91, .NET 96,
  Go 102.

### Results

All numbers: median of three rounds, best value of each column in **bold**. Server CPU and memory are
measured on the server process (all processes for Node with 6). The raw data are in [`data/`](data/).

#### Without security


**Ping (no database)** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 100,361 (2.0) | 101,231 (4.0) |
| Dext + proposed fixes (HTTP.sys) | 95,449 (2.0) | 100,933 (4.0) |
| Dext + proposed fixes (IOCP sockets) | 91,568 (2.0) | 96,515 (4.0) |
| Rust 1.99 · axum | 124,236 (1.4) | 45,769 (9.3) |
| Go 1.27 · net/http | 118,038 (2.0) | 131,275 (3.2) |
| .NET 10 · Kestrel | 108,701 (2.0) | 93,962 (4.0) |
| Node 24 · Fastify, 6 processes | **127,580 (2.0)** | **136,410 (2.8)** |
| Node 24 · Fastify, 1 process | 22,465 (5.2) | 22,235 (21.1) |
| Spring Boot 4.1 · Java 21 | 93,728 (1.8) | 96,749 (5.0) |

**Select 1 record** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 31,550 (2.5) | 31,224 (7.8) |
| Dext + proposed fixes (HTTP.sys) | 31,370 (2.8) | 32,038 (7.7) |
| Dext + proposed fixes (IOCP sockets) | **35,302 (2.2)** | **35,097 (6.9)** |
| Rust 1.99 · axum | 33,229 (2.4) | 33,727 (7.0) |
| Go 1.27 · net/http | 32,501 (3.6) | 32,868 (9.1) |
| .NET 10 · Kestrel | 24,120 (5.3) | 24,045 (17.5) |
| Node 24 · Fastify, 6 processes | 17,358 (10.3) | 16,795 (51.5) |
| Node 24 · Fastify, 1 process | 6,664 (17.6) | 6,158 (62.5) |
| Spring Boot 4.1 · Java 21 | 24,778 (5.1) | 25,032 (14.5) |

**Select 50 records** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 16,823 (4.3) | 17,064 (14.6) |
| Dext + proposed fixes (HTTP.sys) | 17,232 (4.1) | 16,831 (14.7) |
| Dext + proposed fixes (IOCP sockets) | **17,719 (4.5)** | **17,655 (14.0)** |
| Rust 1.99 · axum | 16,643 (4.7) | 16,865 (13.9) |
| Go 1.27 · net/http | 12,778 (7.6) | 12,998 (19.8) |
| .NET 10 · Kestrel | 16,060 (7.4) | 15,579 (20.4) |
| Node 24 · Fastify, 6 processes | 8,425 (23.1) | 7,823 (53.6) |
| Node 24 · Fastify, 1 process | 2,203 (52.7) | 2,006 (152.7) |
| Spring Boot 4.1 · Java 21 | 13,052 (9.7) | 12,814 (28.6) |

**Insert 100 records** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | **2,394 (56.8)** | **2,425 (211.6)** |
| Dext + proposed fixes (HTTP.sys) | 2,299 (65.0) | 2,220 (197.7) |
| Dext + proposed fixes (IOCP sockets) | 2,308 (73.3) | 2,273 (193.1) |
| Rust 1.99 · axum | 2,156 (80.6) | 2,353 (197.7) |
| Go 1.27 · net/http | 2,317 (74.4) | 2,364 (252.7) |
| .NET 10 · Kestrel | 2,274 (62.6) | 2,000 (248.8) |
| Node 24 · Fastify, 6 processes | 2,048 (84.2) | 1,871 (368.1) |
| Node 24 · Fastify, 1 process | 813 (87.4) | 822 (321.2) |
| Spring Boot 4.1 · Java 21 | 2,098 (124.9) | 2,053 (859.3) |

**CPU per request, µs, 50 connections (server user + kernel; PostgreSQL)**

| server | Ping (no database) | Select 1 record | Select 50 records | Insert 100 records |
|---|---:|---:|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 16 + 32 | 54 + 57; 74 | 106 + 65; 173 | 362 + 167; 1,046 |
| Dext + proposed fixes (HTTP.sys) | 17 + 34 | 51 + 57; 76 | 105 + 65; 175 | 353 + 149; 1,037 |
| Dext + proposed fixes (IOCP sockets) | 18 + 18 | 49 + 42; 72 | 105 + 49; 178 | 380 + 154; 1,056 |
| Rust 1.99 · axum | 11 + 17 | 39 + 44; 68 | 130 + 55; 168 | 337 + 117; 1,030 |
| Go 1.27 · net/http | 25 + 21 | 52 + 50; 73 | 183 + 75; 174 | 585 + 263; 921 |
| .NET 10 · Kestrel | 28 + 24 | 57 + 39; 150 | 112 + 42; 212 | 338 + 132; 1,188 |
| Node 24 · Fastify, 6 processes | 27 + 14 | 138 + 44; 143 | 426 + 55; 174 | 670 + 155; 1,231 |
| Node 24 · Fastify, 1 process | 28 + 16 | 113 + 39; 293 | 408 + 42; 559 | 1,048 + 155; 2,555 |
| Spring Boot 4.1 · Java 21 | 22 + 37 | 86 + 68; 81 | 175 + 70; 201 | 812 + 249; 1,449 |

**Memory, MB, highest value over all tests (working set / private bytes)**

| server | working set | private bytes |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 220 | 359 |
| Dext + proposed fixes (HTTP.sys) | 85 | 191 |
| Dext + proposed fixes (IOCP sockets) | 104 | 170 |
| Rust 1.99 · axum | 15 | 11 |
| Go 1.27 · net/http | 44 | 77 |
| .NET 10 · Kestrel | 122 | 79 |
| Node 24 · Fastify, 6 processes | 935 | 1,158 |
| Node 24 · Fastify, 1 process | 218 | 241 |
| Spring Boot 4.1 · Java 21 | 694 | 743 |

Errors (non-2xx or timeouts), all rounds: Spring Boot 4.1 · Java 21 19


#### With a JWT check on every request


**Ping (no database)** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 84,786 (2.0) | 82,288 (4.0) |
| Dext + proposed fixes (HTTP.sys) | 94,876 (2.0) | 86,477 (4.0) |
| Dext + proposed fixes (IOCP sockets) | 101,540 (2.0) | 104,373 (4.0) |
| Rust 1.99 · axum | **111,049 (1.3)** | 45,360 (9.8) |
| Go 1.27 · net/http | 104,615 (2.1) | **123,746 (3.6)** |
| .NET 10 · Kestrel | 105,666 (2.0) | 108,087 (4.0) |
| Node 24 · Fastify, 6 processes | 36,867 (3.0) | 37,089 (17.9) |
| Node 24 · Fastify, 1 process | 5,941 (19.3) | 5,780 (70.0) |
| Spring Boot 4.1 · Java 21 | 83,073 (2.0) | 89,388 (5.5) |

**Select 1 record** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 30,433 (2.6) | 29,291 (8.6) |
| Dext + proposed fixes (HTTP.sys) | 31,476 (3.0) | 31,720 (8.2) |
| Dext + proposed fixes (IOCP sockets) | **35,055 (2.2)** | **34,200 (7.0)** |
| Rust 1.99 · axum | 30,566 (2.6) | 31,275 (7.5) |
| Go 1.27 · net/http | 29,346 (4.1) | 29,477 (10.3) |
| .NET 10 · Kestrel | 21,669 (6.1) | 21,518 (17.6) |
| Node 24 · Fastify, 6 processes | 10,749 (13.0) | 10,742 (41.3) |
| Node 24 · Fastify, 1 process | 3,256 (36.7) | 3,057 (112.6) |
| Spring Boot 4.1 · Java 21 | 23,836 (5.2) | 22,743 (15.9) |

**Select 50 records** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 16,402 (4.8) | 16,122 (15.3) |
| Dext + proposed fixes (HTTP.sys) | 16,157 (4.5) | 15,961 (15.4) |
| Dext + proposed fixes (IOCP sockets) | **17,788 (4.1)** | **17,524 (14.5)** |
| Rust 1.99 · axum | 16,379 (4.7) | 16,229 (14.4) |
| Go 1.27 · net/http | 12,729 (7.6) | 13,002 (19.4) |
| .NET 10 · Kestrel | 15,135 (8.9) | 14,759 (26.7) |
| Node 24 · Fastify, 6 processes | 6,729 (25.2) | 7,162 (67.6) |
| Node 24 · Fastify, 1 process | 1,579 (65.6) | 1,543 (179.8) |
| Spring Boot 4.1 · Java 21 | 12,537 (9.2) | 12,414 (29.6) |

**Insert 100 records** — requests/s, median of 3 rounds (p99 latency in ms)

| server | 50 connections | 200 connections |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 2,357 (60.7) | 2,219 (290.9) |
| Dext + proposed fixes (HTTP.sys) | **2,384 (62.8)** | 2,264 (204.7) |
| Dext + proposed fixes (IOCP sockets) | 2,234 (64.7) | 2,268 (204.8) |
| Rust 1.99 · axum | 2,183 (63.5) | **2,298 (222.5)** |
| Go 1.27 · net/http | 2,366 (61.3) | 2,284 (209.5) |
| .NET 10 · Kestrel | 2,319 (56.2) | 2,265 (191.5) |
| Node 24 · Fastify, 6 processes | 1,097 (105.6) | 2,042 (253.2) |
| Node 24 · Fastify, 1 process | 654 (104.9) | 679 (348.5) |
| Spring Boot 4.1 · Java 21 | 2,001 (136.2) | 1,895 (1023.2) |

**CPU per request, µs, 50 connections (server user + kernel; PostgreSQL)**

| server | Ping (no database) | Select 1 record | Select 50 records | Insert 100 records |
|---|---:|---:|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 21 + 34 | 56 + 58; 76 | 114 + 67; 181 | 364 + 146; 1,081 |
| Dext + proposed fixes (HTTP.sys) | 19 + 33 | 55 + 57; 76 | 113 + 69; 180 | 361 + 168; 1,056 |
| Dext + proposed fixes (IOCP sockets) | 20 + 17 | 53 + 42; 71 | 113 + 48; 174 | 370 + 141; 1,118 |
| Rust 1.99 · axum | 18 + 17 | 51 + 44; 71 | 136 + 52; 170 | 350 + 116; 1,043 |
| Go 1.27 · net/http | 33 + 20 | 64 + 54; 74 | 198 + 73; 179 | 581 + 277; 908 |
| .NET 10 · Kestrel | 32 + 26 | 69 + 39; 154 | 122 + 45; 216 | 360 + 124; 1,096 |
| Node 24 · Fastify, 6 processes | 137 + 22 | 299 + 63; 166 | 575 + 70; 220 | 1,061 + 176; n/a |
| Node 24 · Fastify, 1 process | 148 + 20 | 257 + 49; 406 | 547 + 70; 588 | 1,418 + 190; 2,778 |
| Spring Boot 4.1 · Java 21 | 31 + 35 | 99 + 65; 78 | 194 + 72; 199 | 830 + 237; 1,358 |

**Memory, MB, highest value over all tests (working set / private bytes)**

| server | working set | private bytes |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 211 | 359 |
| Dext + proposed fixes (HTTP.sys) | 82 | 201 |
| Dext + proposed fixes (IOCP sockets) | 107 | 173 |
| Rust 1.99 · axum | 15 | 10 |
| Go 1.27 · net/http | 44 | 78 |
| .NET 10 · Kestrel | 123 | 79 |
| Node 24 · Fastify, 6 processes | 1,021 | 1,217 |
| Node 24 · Fastify, 1 process | 212 | 238 |
| Spring Boot 4.1 · Java 21 | 716 | 787 |

Errors (non-2xx or timeouts), all rounds: Spring Boot 4.1 · Java 21 26

## How to read the numbers

- **One machine, in the cloud.** Every value is a median of three rounds run at different times. On this
  virtual machine some minutes are slower than others for every server: in our checks the same Dext binary
  gave 68,000 or 101,000 requests per second on Ping ten minutes apart, and an HTTP.sys server went from
  about 95,000 to 74,000 within two minutes. Differences of a few percent are not meaningful; the spread of each
  value over the three rounds is in the raw data.
- **Ping** sends 50 or 200 connections against a reply of a few bytes: at 100,000 requests per second each
  round trip lasts half a millisecond, and no server uses all its CPU. The test measures latency, which is
  why it is the most sensitive to the moment. The load generator has two vCPUs and probably does not go much
  beyond 130,000 requests per second. Rust at 200 connections stays at 38,000-46,000 in every round; we did
  not investigate and report it as measured.
- **Insert 100 records** is limited by PostgreSQL (one synchronous commit per batch, about 1.5 ms on this
  disk). Saving CPU in the server does not raise this number.
- **CPU per request** is the CPU of the server process during the test, divided by the successful requests,
  split into user and kernel time, plus the CPU of PostgreSQL. ⚠️ For the two Dext HTTP.sys rows part of the
  work of HTTP.sys runs in the Windows kernel outside the server process (in the "System" process) and is
  not counted: they look cheaper than they are. The socket engine, Kestrel, Rust, Go, Node and Java do their
  network work inside the process.
- **Memory** is read at the end of each test; the table shows the highest value. The **working set** is the
  RAM the process occupies; the **private bytes** are the memory Windows has committed to the process, used
  or not. For Dext the gap is the memory manager (mimalloc): each worker thread that serves requests gets its
  own memory segment, and mimalloc commits more than it touches. In our measurement after the Insert test,
  of 187 MB of private bytes 176 MB were committed by mimalloc, 23 MB of them touched, and 16 MB were live
  objects. Dext runs 32 worker threads because a worker waits while the database answers; with 8 workers the
  memory halves but Insert loses 40%.
- **The JWT check**: every server verifies an HS256 token in a middleware before every endpoint
  (constant-time signature check, `alg` must be `HS256`, `exp` must be in the future; otherwise 401). Dext uses
  `RequireJwt` of DextBridge. One difference: DextBridge keeps a verified token in a cache, as it does by
  default in production, so after the first request it does not compute the signature again; the others
  compute it on every request. On this machine the token check adds about 2 µs of CPU per request to Dext.
  (In production DextBridge also checks that every endpoint is declared, its "closed by default" access
  control: about 3 µs more per request. It is not in these numbers, because the others have nothing like it.)
- **Errors**: only Spring Boot had errors (non-2xx answers or timeouts): in November 3 to 13 per round out of
  about 30,000 requests, all in Insert 100 at 200 connections (in December see above).
- **Node with 6 processes, Insert 100 with the JWT check, 50 connections** (November): in two rounds out of three it
  made half the usual batches (1,097 and 873 instead of ~2,000), and the PostgreSQL CPU of those tests comes
  out negative, i.e. database connections closed while the test ran. The likely cause: node-postgres closes a
  pool connection idle for more than 10 s (its default `idleTimeoutMillis`), and the table clean-up before
  every Insert test leaves the pool idle long enough; Node then reopens connections under load. We kept the
  defaults of every platform, so we report it as measured.

## The rules (the same for everyone)

- **The machine**: a cloud virtual machine (QEMU/KVM) with 8 vCPUs (Intel Xeon, Cascade Lake), 16 GB of
  RAM, Windows Server 2025 (build 26100), "High performance" power plan. The server under test and PostgreSQL
  run on vCPUs 0-5, the load generator on vCPUs 6-7 (processor affinity, set right after the server starts,
  the same way for everyone).
- **The load generator**: [bombardier](https://github.com/codesenberg/bombardier) 1.2.6, on the same machine.
- **The database**: PostgreSQL 17.11 on the same machine, default configuration (128 MB of shared buffers,
  synchronous commit), connections over localhost. One table, `clienti` (customers), 100,000 rows:

  ```sql
  CREATE TABLE clienti (
    id              BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    ragione_sociale VARCHAR(80)  NOT NULL,   -- company name
    citta           VARCHAR(40)  NOT NULL,   -- city
    email           VARCHAR(80),
    saldo           NUMERIC(12,2) NOT NULL DEFAULT 0,   -- balance
    creato          TIMESTAMP    NOT NULL    -- created
  );
  ```

  Before every Insert test the inserted rows are deleted, then `VACUUM ANALYZE` and `CHECKPOINT`: every
  server starts from the same table.
- **Connections to the database**: a pool of **16** for every server. Node with 6 processes splits it: 2 per
  process, 12 in all.
- **The four tests**, the same work for everyone:

  | test | endpoint | what it does |
  |---|---|---|
  | **Ping (no database)** | `GET /ping` | answers `{"ok":true}`: the cost of HTTP alone |
  | **Select 1 record** | `GET /clienti/42` | reads one row by primary key (6 columns) and returns it as JSON |
  | **Select 50 records** | `GET /clienti?pagina=3` | reads a page of 50 rows (`ORDER BY id LIMIT 50 OFFSET 100`) and returns it as JSON |
  | **Insert 100 records** | `POST /clienti/batch` | receives 100 rows in JSON and inserts them in one transaction |

  For Insert, Dext, Rust, Go, .NET and Node send **one** statement with arrays
  (`INSERT ... SELECT * FROM unnest($1, ..., $5)`); Spring Boot uses JDBC batching (`batchUpdate` with
  `reWriteBatchedInserts=true`), the documented way on its platform.
- **Each test**: 5 s of warm-up at 50 connections, then 15 s at **50** and 15 s at **200** connections.
- **Three rounds**, in alternated order (forward, reverse, forward): no server always runs first or last.
  A CPU calibration of the machine (a fixed job with 1, 4 and 8 processes) before and after each run (and in
  the middle, in December) shows how much its speed moves (in [`data/`](data/)): in November it stayed the same,
  in December it moved by about 7%.
- **Everyone at their best, no tricks**: release builds, the production settings each platform documents,
  nothing tuned for this benchmark.

## Who runs

| row in the tables | versions | how it runs |
|---|---|---|
| **Dext 1.0.1 (HTTP.sys)** | Dext 1.0.1 (tag `v1.0.1`), DextBridge, ZeosLib 8.0.1-beta, mimalloc 2.5.2, Delphi 12 (compiler 36.0), Win64 release | HTTP.sys, 32 worker threads, 8 receives posted |
| **Dext + proposed fixes (HTTP.sys)** | the same, Dext 1.0.1 plus the changes listed below | HTTP.sys, 32 worker threads, 8 receives posted |
| **Dext + proposed fixes (IOCP sockets)** | the same binary as the previous row | the IOCP socket engine of Dext, 32 worker threads |
| **Dext main (HTTP.sys)** (December) | Dext main `c87ff1c6` (18 November 2026), DextBridge of 11 December, ZeosLib 8.0.1-beta, mimalloc 2.5.2, Delphi 12, Win64 release | HTTP.sys with `WithSkipIocpOnSuccess`, 32 worker threads, 8 receives posted |
| **Dext main (IOCP sockets)** (December) | the same binary as the previous row | the IOCP socket engine of Dext, 32 worker threads |
| **Rust 1.99 · axum** | rustc 1.99.1, axum 0.8.9, tokio 1.54.1, tokio-postgres 0.7.18, deadpool-postgres 0.14.2, serde_json 1.0.154 | one process, multi-thread runtime, LTO, `prepare_cached` |
| **Go 1.27 · net/http** | Go 1.27.0, pgx 5.11.0 (pgxpool) | one process, standard `net/http` and `encoding/json` |
| **.NET 10 · Kestrel** | .NET SDK 10.0.403, ASP.NET Core 10 (minimal API, slim builder), Npgsql 10.0.3 | one process, Kestrel, server GC, ReadyToRun, tiered PGO |
| **Node 24 · Fastify, 1 / 6 processes** | Node 24.20.0, Fastify 5.12.5, pg 8.23.1 | one process, or a cluster of 6 |
| **Spring Boot 4.1 · Java 21** | Spring Boot 4.1.1 (Spring MVC 7.0.9, Tomcat 11.0.24, Jackson 3.1.5), HikariCP 7.0.2, PostgreSQL JDBC 42.7.13, OpenJDK 21.0.12 | one process, `JdbcTemplate` |

The two Dext rows "with proposed fixes" use **the same DextBridge library** as the Dext 1.0.1 row; only Dext
changes. Each server prepares its statements the way its driver does by default: DextBridge/ZeosLib, Rust
(`prepare_cached`) and Go (pgx statement cache) keep them prepared; the PostgreSQL JDBC driver prepares them on
the server after 5 executions; Npgsql (without `Max Auto Prepare`) and node-postgres do not prepare them. This
is visible in the PostgreSQL CPU per request.

## What we changed in Dext, and why

We sent every change to Dext as an issue or a pull request on dotpas/dext, opened on 6 November 2026 and merged
into Dext main on 8 and 11 November 2026: [#278](https://github.com/dotpas/dext/issues/278), [#279](https://github.com/dotpas/dext/pull/279), [#280](https://github.com/dotpas/dext/pull/280), [#281](https://github.com/dotpas/dext/pull/281), [#282](https://github.com/dotpas/dext/pull/282).

On top of Dext 1.0.1, in the rows "with proposed fixes":

- **a use-after-free in the HTTP.sys engine**: a context read its engine from a request or response that had
  already been recycled or freed, and the worker thread ended silently. Fixed (the context keeps its own
  reference). Issue [#278](https://github.com/dotpas/dext/issues/278), pull request [#279](https://github.com/dotpas/dext/pull/279);
- **the memory of the HTTP.sys engine**: each pooled context allocated a 64 KB body buffer up front, and each
  thread kept up to 64 contexts. Now the buffer is allocated only when a body must be received apart, and
  each thread keeps 32 contexts (about 280 MB of private memory became about 104 MB in our measurements). Pull
  request [#280](https://github.com/dotpas/dext/pull/280);
- **HTTP.sys sends that complete at once** finish inline (`FILE_SKIP_COMPLETION_PORT_ON_SUCCESS`): one worker
  wake-up less per request. Pull request [#281](https://github.com/dotpas/dext/pull/281);
- **the IOCP socket engine**, which Dext 1.0.1 already has but does not use for HTTP by default (pull request
  [#282](https://github.com/dotpas/dext/pull/282)):
  - robustness for a server facing the network: limits on header and body size (431, 413), malformed
    requests (400), `Transfer-Encoding` it does not support (501), HTTP versions (505), `Connection: close`
    and HTTP/1.0, `Expect: 100-continue`, `SO_UPDATE_ACCEPT_CONTEXT` on accepted sockets; 26 tests;
  - speed: sends that complete at once finish inline, the body is sent by reference without a copy, the
    receive buffer and the request/response objects are reused per connection;
  - the `Date` header, which HTTP/1.1 requires.

To run the socket engine on Windows our test server chooses it with an environment variable: Dext 1.0.1 has no
option for it. The build we measured also has three small changes that are not in the pull requests and made no
measurable difference: requests and responses freed outside their pool lock, the two references of a context
released together after a send, and a `try/except` that records an exception escaping the HTTP.sys worker loop
(there were none).

Not in these numbers, measured separately: a hook that lets a worker thread idle for a second ask the memory
manager to trim its own heap. After a load it halves the private memory at rest, with no measurable cost.

## Raw data

The [`data/`](data/) folder holds every measurement: one line per server, round, test and number of
connections.

| file | content |
|---|---|
| `2026-11-05_no-auth.csv` | the run without security (5 November) |
| `2026-11-06_jwt.csv` | the run with the JWT check on every request (6 November) |
| `2026-11-0{5,6}_calibration_{before,after}.csv` | the CPU calibration of the machine before and after each run (ms for a fixed job with 1, 4 and 8 processes) |
| `2026-12-11_no-auth.csv` | the December run without security (11 December) |
| `2026-12-11_jwt.csv` | the December run with the JWT check on every request (11 December) |
| `2026-12-11_calibration_{before,middle,after}.csv` | the CPU calibration before, in the middle and after the December run |

Columns of the runs: `utc` (end of the test), `server`, `round`, `test`, `connections`, `requests_per_s`,
`latency_p50_ms`, `latency_p99_ms`, `responses_2xx`, `errors`, `cpu_server_s`, `cpu_postgres_s` (CPU seconds
during the 15 s), `working_set_mb`, `private_mb` (at the end of the test), `startup_s` (until the port
accepts connections), `cpu_server_user_s`, `cpu_server_kernel_s`.

## What this benchmark is not

- one machine, one operating system (Windows), one database (PostgreSQL), small payloads;
- the load generator runs on the same machine;
- not a substitute for measuring your own application.

We also measured Dext with Firebird (embedded and server); those numbers are not here because the other
servers were not run on Firebird.
