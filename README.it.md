# Dext benchmarks

*[English version](README.md)*

Come si confronta un server REST costruito su [Dext](https://github.com/dotpas/dext) (Delphi, di Cesar
Romero) con Rust, Go, .NET, Node e Spring Boot: la stessa macchina, lo stesso database, le stesse quattro
prove. Prima tornata il 5-6 novembre 2026, con Dext 1.0.1 e le modifiche che proponevamo per i suoi motori
HTTP.sys e a socket IOCP; seconda tornata l'11 dicembre 2026, dopo che quelle modifiche sono entrate in Dext main.
Ogni tornata è stata misurata senza sicurezza e con la verifica di un JWT a ogni richiesta.

> **Cosa misurano le righe "Dext".** Il nostro server di prova è **DextBridge** (la nostra libreria di accesso
> ai dati su ZeosLib) che gira su Dext. I numeri sono Dext + DextBridge + ZeosLib, non Dext da solo. Gli altri
> server sono scritti con le librerie consuete della loro piattaforma, senza ORM. I sorgenti dei server di
> prova non sono in questo repository; sono disponibili su richiesta.

## 11 dicembre 2026: le correzioni sono in Dext main

Fra l'8 e l'11 novembre le modifiche che avevamo proposto sono entrate in Dext main
([#279](https://github.com/dotpas/dext/pull/279), [#280](https://github.com/dotpas/dext/pull/280),
[#281](https://github.com/dotpas/dext/pull/281), [#282](https://github.com/dotpas/dext/pull/282), e con loro
[#284](https://github.com/dotpas/dext/pull/284), [#285](https://github.com/dotpas/dext/pull/285),
[#289](https://github.com/dotpas/dext/pull/289)). L'11 dicembre 2026 abbiamo rifatto tutta la prova, con le
stesse regole, su Dext main (commit `c87ff1c6` del 18 novembre 2026) con DextBridge di quel giorno. Lo stesso
binario ha girato due volte: col motore HTTP.sys (con l'opzione della #281, `WithSkipIocpOnSuccess`, accesa) e col
motore a socket IOCP. Dext 1.0.1, le due build di novembre con le correzioni e tutti gli altri server sono stati
rimisurati nella stessa tornata: i numeri di questa sezione si confrontano fra loro, non con le tabelle di
novembre.

### In breve

- **Select 1 record e Select 50 record**: Dext col motore a socket IOCP fa più richieste al secondo di tutti in
  ogni caso, senza e con la sicurezza, a 50 e a 200 connessioni (Dext main, oppure la build di novembre coi
  socket, che gli sta entro il 2%). A 50 connessioni Dext main coi socket è avanti a Rust del 6% e del 5% senza
  sicurezza, dell'11% con la verifica del JWT. Con HTTP.sys Dext main è dietro a Rust del 7% e del 2% senza
  sicurezza; con la verifica del JWT è dietro del 3% su Select 1 e avanti del 2% su Select 50.
- **Il codice entrato va come le build di novembre**: su Select 1 senza sicurezza Dext main fa 33.507 richieste
  al secondo coi socket e 29.373 con HTTP.sys, le build di novembre 33.460 e 30.685. Differenze di pochi punti
  percentuali stanno nel rumore di questa macchina.
- **Insert 100 record**: fra 1.974 e 2.336 lotti al secondo per tutti tranne Node e Spring Boot; il limite è
  PostgreSQL, le differenze stanno nel rumore.
- **Ping (senza database)**: senza sicurezza davanti Node con 6 processi, Rust, Go e .NET, e Dext fa
  92.000-96.000 richieste al secondo; con la verifica del JWT .NET e Rust (circa 100.000) sono davanti a Dext main
  coi socket (96.456) e a Go (96.177).
- **CPU per richiesta** (Select 1 record, senza sicurezza): Rust 88 µs, Dext main coi socket 101, Go 110,
  .NET 111, Dext main con HTTP.sys 117 (per HTTP.sys una parte del lavoro gira nel kernel di Windows e non è
  contata, vedi [Come leggere i numeri](#come-leggere-i-numeri)).
- **Memoria** (working set): Dext main 71-72 MB coi socket e 83-93 MB con HTTP.sys, Dext 1.0.1 fino a 226 MB;
  Rust 15, Go 45-46, .NET 119-122.
- **La macchina** era circa il 5% più lenta che a novembre, e la sua velocità si è spostata di circa il 7%
  durante la tornata (calibrazione della CPU prima, in mezzo e dopo: in [`data/`](data/)). L'ordine alternato dei
  giri distribuisce la variazione su tutti i server.
- **Come è stato fatto girare il motore a socket**: Dext main non offre ancora un'opzione pubblica per scegliere
  il motore a socket su Windows (è prevista una factory per `UseServerFactory`, vedi la
  [Discussion #283](https://github.com/dotpas/dext/discussions/283)), quindi il nostro server di prova sostituisce
  da sé il motore del server nativo. Dext chiama il motore a socket sperimentale finché non ha i timeout delle
  connessioni e il TLS: oggi un server esposto in Internet ha bisogno di HTTP.sys o di un proxy che faccia il TLS
  davanti.
- **Errori**: solo Spring Boot, 141 senza sicurezza e 43 con la verifica del JWT, tutti su Insert 100 a 200
  connessioni.

### Risultati

Tutti i numeri: mediana dei tre giri, il valore migliore di ogni colonna in **grassetto**. CPU e memoria sono
misurate sul processo del server (tutti i processi per Node a 6). I dati grezzi sono in [`data/`](data/).

#### 11 dicembre, senza sicurezza


**Ping (senza database)** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext main (socket IOCP) | 94.814 (2,0) | 96.632 (4,0) |
| Dext main (HTTP.sys) | 92.482 (2,0) | 87.949 (4,1) |
| Dext 1.0.1 (HTTP.sys) | 93.655 (2,0) | 88.881 (4,0) |
| build di novembre con le correzioni (socket IOCP) | 96.268 (2,0) | 94.695 (4,0) |
| build di novembre con le correzioni (HTTP.sys) | 92.827 (2,0) | 89.121 (4,0) |
| Rust 1.99 · axum | 112.020 (1,4) | 83.968 (5,2) |
| Go 1.27 · net/http | 106.640 (2,2) | 116.267 (3,7) |
| .NET 10 · Kestrel | 100.812 (2,0) | 98.562 (4,0) |
| Node 24 · Fastify, 6 processi | **121.232 (2,0)** | **121.036 (5,4)** |
| Node 24 · Fastify, 1 processo | 21.070 (5,8) | 18.452 (32,3) |
| Spring Boot 4.1 · Java 21 | 86.070 (1,9) | 81.434 (6,0) |

**Select 1 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext main (socket IOCP) | **33.507 (2,4)** | 32.631 (7,6) |
| Dext main (HTTP.sys) | 29.373 (2,8) | 29.883 (8,2) |
| Dext 1.0.1 (HTTP.sys) | 30.119 (2,9) | 30.004 (8,5) |
| build di novembre con le correzioni (socket IOCP) | 33.460 (2,3) | **33.321 (7,7)** |
| build di novembre con le correzioni (HTTP.sys) | 30.685 (2,6) | 29.080 (8,6) |
| Rust 1.99 · axum | 31.489 (2,5) | 30.686 (7,8) |
| Go 1.27 · net/http | 30.620 (4,0) | 29.877 (10,0) |
| .NET 10 · Kestrel | 21.132 (7,4) | 20.988 (17,9) |
| Node 24 · Fastify, 6 processi | 14.523 (10,7) | 14.371 (39,8) |
| Node 24 · Fastify, 1 processo | 6.281 (16,6) | 5.886 (59,2) |
| Spring Boot 4.1 · Java 21 | 22.083 (5,9) | 23.162 (15,3) |

**Select 50 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext main (socket IOCP) | **16.358 (4,4)** | **16.452 (15,9)** |
| Dext main (HTTP.sys) | 15.271 (4,8) | 15.410 (16,1) |
| Dext 1.0.1 (HTTP.sys) | 15.626 (4,9) | 15.518 (15,7) |
| build di novembre con le correzioni (socket IOCP) | 16.212 (5,2) | 16.135 (16,5) |
| build di novembre con le correzioni (HTTP.sys) | 15.347 (5,6) | 15.214 (16,6) |
| Rust 1.99 · axum | 15.523 (5,0) | 15.417 (16,1) |
| Go 1.27 · net/http | 11.956 (8,2) | 12.199 (21,1) |
| .NET 10 · Kestrel | 14.553 (9,8) | 14.246 (27,4) |
| Node 24 · Fastify, 6 processi | 7.637 (19,1) | 7.608 (56,9) |
| Node 24 · Fastify, 1 processo | 2.075 (52,0) | 2.027 (153,9) |
| Spring Boot 4.1 · Java 21 | 12.176 (10,2) | 11.951 (30,6) |

**Insert 100 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext main (socket IOCP) | 2.232 (66,3) | 2.262 (184,4) |
| Dext main (HTTP.sys) | 2.257 (69,4) | 2.297 (171,7) |
| Dext 1.0.1 (HTTP.sys) | 2.257 (74,2) | 2.278 (192,2) |
| build di novembre con le correzioni (socket IOCP) | 2.265 (62,9) | 2.310 (179,8) |
| build di novembre con le correzioni (HTTP.sys) | **2.316 (56,3)** | **2.328 (183,8)** |
| Rust 1.99 · axum | 2.176 (72,6) | 2.243 (200,3) |
| Go 1.27 · net/http | 2.242 (62,1) | 2.280 (206,3) |
| .NET 10 · Kestrel | 2.082 (72,1) | 2.079 (285,2) |
| Node 24 · Fastify, 6 processi | 1.885 (77,2) | 2.004 (273,1) |
| Node 24 · Fastify, 1 processo | 1.176 (66,7) | 1.200 (234,5) |
| Spring Boot 4.1 · Java 21 | 1.856 (170,2) | 1.936 (1105,6) |

**CPU per richiesta, µs, 50 connessioni (server utente + kernel; PostgreSQL)**

| server | Ping (senza database) | Select 1 record | Select 50 record | Insert 100 record |
|---|---:|---:|---:|---:|
| Dext main (socket IOCP) | 17 + 17 | 55 + 46; 78 | 115 + 53; 187 | 379 + 151; 1.089 |
| Dext main (HTTP.sys) | 16 + 34 | 57 + 60; 79 | 117 + 72; 194 | 389 + 171; 1.091 |
| Dext 1.0.1 (HTTP.sys) | 17 + 34 | 54 + 59; 79 | 113 + 69; 191 | 370 + 156; 1.059 |
| build di novembre con le correzioni (socket IOCP) | 18 + 18 | 53 + 43; 78 | 115 + 52; 189 | 379 + 137; 1.086 |
| build di novembre con le correzioni (HTTP.sys) | 17 + 34 | 53 + 58; 79 | 115 + 73; 191 | 371 + 162; 1.114 |
| Rust 1.99 · axum | 11 + 17 | 41 + 47; 74 | 140 + 57; 178 | 364 + 133; 1.191 |
| Go 1.27 · net/http | 27 + 21 | 56 + 54; 78 | 200 + 75; 192 | 625 + 277; 985 |
| .NET 10 · Kestrel | 29 + 25 | 67 + 44; 164 | 121 + 46; 229 | 375 + 150; 1.302 |
| Node 24 · Fastify, 6 processi | 30 + 15 | 176 + 55; 157 | 472 + 63; 220 | 795 + 150; 1.261 |
| Node 24 · Fastify, 1 processo | 29 + 18 | 114 + 42; 277 | 418 + 53; 564 | 737 + 118; 1.713 |
| Spring Boot 4.1 · Java 21 | 23 + 37 | 103 + 69; 87 | 198 + 75; 216 | 881 + 252; 1.505 |

**Memoria, MB, il valore piu' alto fra tutte le prove (working set / memoria privata)**

| server | working set | privata |
|---|---:|---:|
| Dext main (socket IOCP) | 71 | 166 |
| Dext main (HTTP.sys) | 93 | 200 |
| Dext 1.0.1 (HTTP.sys) | 226 | 365 |
| build di novembre con le correzioni (socket IOCP) | 105 | 172 |
| build di novembre con le correzioni (HTTP.sys) | 89 | 177 |
| Rust 1.99 · axum | 15 | 10 |
| Go 1.27 · net/http | 45 | 78 |
| .NET 10 · Kestrel | 119 | 76 |
| Node 24 · Fastify, 6 processi | 1.000 | 1.218 |
| Node 24 · Fastify, 1 processo | 226 | 250 |
| Spring Boot 4.1 · Java 21 | 727 | 783 |

Errori (non 2xx o tempo scaduto), tutti i giri: Spring Boot 4.1 · Java 21 141


#### 11 dicembre, con la verifica di un JWT a ogni richiesta


**Ping (senza database)** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext main (socket IOCP) | 96.456 (2,0) | 95.329 (4,0) |
| Dext main (HTTP.sys) | 92.660 (2,0) | 91.759 (4,0) |
| Dext 1.0.1 (HTTP.sys) | 87.080 (2,0) | 85.765 (4,0) |
| build di novembre con le correzioni (socket IOCP) | 95.409 (2,0) | 93.531 (4,0) |
| build di novembre con le correzioni (HTTP.sys) | 90.369 (2,0) | 89.036 (4,0) |
| Rust 1.99 · axum | 100.333 (1,4) | 80.019 (5,5) |
| Go 1.27 · net/http | 96.177 (2,3) | **107.555 (4,0)** |
| .NET 10 · Kestrel | **100.572 (2,0)** | 100.933 (4,0) |
| Node 24 · Fastify, 6 processi | 33.881 (3,9) | 33.722 (19,8) |
| Node 24 · Fastify, 1 processo | 5.547 (18,8) | 5.614 (68,3) |
| Spring Boot 4.1 · Java 21 | 78.814 (2,0) | 70.934 (6,5) |

**Select 1 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext main (socket IOCP) | **32.741 (2,4)** | **32.753 (7,9)** |
| Dext main (HTTP.sys) | 28.584 (2,9) | 28.898 (9,2) |
| Dext 1.0.1 (HTTP.sys) | 28.776 (2,7) | 28.278 (8,7) |
| build di novembre con le correzioni (socket IOCP) | 31.915 (2,4) | 30.966 (8,3) |
| build di novembre con le correzioni (HTTP.sys) | 29.308 (2,7) | 28.218 (9,0) |
| Rust 1.99 · axum | 29.563 (2,6) | 28.839 (8,4) |
| Go 1.27 · net/http | 27.644 (4,3) | 27.303 (10,8) |
| .NET 10 · Kestrel | 19.661 (6,6) | 20.491 (20,2) |
| Node 24 · Fastify, 6 processi | 10.125 (15,6) | 10.416 (54,0) |
| Node 24 · Fastify, 1 processo | 3.002 (37,8) | 2.928 (110,1) |
| Spring Boot 4.1 · Java 21 | 21.199 (5,8) | 21.008 (16,7) |

**Select 50 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext main (socket IOCP) | 16.368 (4,8) | **16.361 (15,0)** |
| Dext main (HTTP.sys) | 15.076 (5,2) | 15.448 (16,8) |
| Dext 1.0.1 (HTTP.sys) | 15.375 (4,8) | 15.489 (16,1) |
| build di novembre con le correzioni (socket IOCP) | **16.504 (4,9)** | 15.947 (16,4) |
| build di novembre con le correzioni (HTTP.sys) | 15.372 (4,9) | 15.394 (16,3) |
| Rust 1.99 · axum | 14.763 (5,2) | 15.078 (16,4) |
| Go 1.27 · net/http | 11.654 (8,4) | 11.689 (21,4) |
| .NET 10 · Kestrel | 14.024 (11,8) | 13.880 (29,0) |
| Node 24 · Fastify, 6 processi | 6.017 (25,8) | 6.466 (87,6) |
| Node 24 · Fastify, 1 processo | 1.578 (64,7) | 1.472 (189,4) |
| Spring Boot 4.1 · Java 21 | 11.403 (10,0) | 11.199 (32,2) |

**Insert 100 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext main (socket IOCP) | 2.174 (65,9) | 2.331 (171,8) |
| Dext main (HTTP.sys) | 2.123 (65,2) | 2.182 (224,5) |
| Dext 1.0.1 (HTTP.sys) | 2.284 (70,4) | 2.295 (193,1) |
| build di novembre con le correzioni (socket IOCP) | 2.186 (72,9) | 2.307 (178,6) |
| build di novembre con le correzioni (HTTP.sys) | **2.336 (68,8)** | **2.348 (182,7)** |
| Rust 1.99 · axum | 2.069 (68,0) | 2.176 (229,0) |
| Go 1.27 · net/http | 1.974 (66,3) | 2.161 (256,0) |
| .NET 10 · Kestrel | 2.108 (65,9) | 2.057 (229,3) |
| Node 24 · Fastify, 6 processi | 1.860 (80,5) | 2.020 (230,4) |
| Node 24 · Fastify, 1 processo | 779 (102,1) | 902 (304,6) |
| Spring Boot 4.1 · Java 21 | 1.880 (170,3) | 1.861 (1004,1) |

**CPU per richiesta, µs, 50 connessioni (server utente + kernel; PostgreSQL)**

| server | Ping (senza database) | Select 1 record | Select 50 record | Insert 100 record |
|---|---:|---:|---:|---:|
| Dext main (socket IOCP) | 21 + 18 | 57 + 45; 76 | 120 + 51; 188 | 392 + 149; 1.164 |
| Dext main (HTTP.sys) | 19 + 33 | 62 + 60; 77 | 120 + 75; 190 | 388 + 173; 1.202 |
| Dext 1.0.1 (HTTP.sys) | 21 + 35 | 60 + 60; 80 | 120 + 73; 187 | 374 + 171; 1.120 |
| build di novembre con le correzioni (socket IOCP) | 22 + 19 | 58 + 46; 77 | 124 + 51; 183 | 372 + 142; 1.128 |
| build di novembre con le correzioni (HTTP.sys) | 20 + 33 | 60 + 58; 78 | 123 + 73; 184 | 372 + 160; 1.061 |
| Rust 1.99 · axum | 18 + 17 | 53 + 47; 73 | 150 + 58; 184 | 425 + 148; 1.290 |
| Go 1.27 · net/http | 35 + 20 | 69 + 56; 80 | 214 + 78; 186 | 711 + 307; 1.091 |
| .NET 10 · Kestrel | 31 + 24 | 74 + 44; 165 | 131 + 48; 225 | 404 + 142; 1.386 |
| Node 24 · Fastify, 6 processi | 152 + 24 | 324 + 64; 173 | 628 + 80; 28 | 950 + 155; 452 |
| Node 24 · Fastify, 1 processo | 151 + 28 | 275 + 57; 394 | 575 + 69; 615 | 1.162 + 134; 2.059 |
| Spring Boot 4.1 · Java 21 | 43 + 36 | 112 + 72; 89 | 224 + 79; 216 | 893 + 247; 1.549 |

**Memoria, MB, il valore piu' alto fra tutte le prove (working set / memoria privata)**

| server | working set | privata |
|---|---:|---:|
| Dext main (socket IOCP) | 72 | 167 |
| Dext main (HTTP.sys) | 83 | 193 |
| Dext 1.0.1 (HTTP.sys) | 211 | 345 |
| build di novembre con le correzioni (socket IOCP) | 104 | 175 |
| build di novembre con le correzioni (HTTP.sys) | 82 | 198 |
| Rust 1.99 · axum | 15 | 10 |
| Go 1.27 · net/http | 46 | 79 |
| .NET 10 · Kestrel | 122 | 78 |
| Node 24 · Fastify, 6 processi | 957 | 1.131 |
| Node 24 · Fastify, 1 processo | 217 | 242 |
| Spring Boot 4.1 · Java 21 | 757 | 827 |

Errori (non 2xx o tempo scaduto), tutti i giri: Spring Boot 4.1 · Java 21 43

## 5-6 novembre 2026: la prima tornata

La tornata pubblicata il 6 novembre, prima che le modifiche entrassero: Dext 1.0.1 com'è stato pubblicato, e Dext
1.0.1 con le modifiche che proponevamo (le righe "con le correzioni proposte").

### In breve

- **Select 1 record e Select 50 record** (una query, JSON in uscita): Dext col motore a socket fa più
  richieste al secondo di tutti, senza e con la sicurezza. Fra gli altri server il più vicino è Rust: 4-6% dietro senza
  sicurezza, 7-13% con la verifica del JWT (dove Dext tiene in cache il token già verificato, vedi sotto). Gli
  altri seguono a distanza.
- **Insert 100 record**: tutti fra ~1.900 e ~2.430 lotti al secondo (a parte Node). Qui il
  limite è PostgreSQL stesso: su questa macchina, guidato dal suo strumento di prova, conferma circa 2.150
  lotti da 100 righe al secondo. Le differenze fra i server stanno dentro il rumore.
- **Ping (senza database)**: senza sicurezza davanti Node con 6 processi, Rust (a 50 connessioni) e Go, e Dext
  fa 91.000-101.000 richieste al secondo; con la verifica del JWT Dext coi socket (101.000-104.000) è pari a
  .NET, e a Go a 50 connessioni; davanti Rust a 50 connessioni (111.000) e Go a 200 (124.000). Questa prova misura la latenza più della CPU, e su
  questa macchina si sposta fino a ±20% a seconda del momento (vedi [Come leggere i numeri](#come-leggere-i-numeri)).
- **Memoria**: Dext con le correzioni proposte occupa 82-107 MB di RAM (working set), Dext 1.0.1 com'è
  211-220 MB; Rust 15, Go 44, .NET 122, Node e Spring di più. La memoria privata di Dext è più alta del suo
  working set, e più sotto spieghiamo perché.
- **CPU per richiesta** (Select 1 record, senza sicurezza): Rust circa 84 µs, Dext coi socket 91, .NET 96,
  Go 102.

### Risultati

Tutti i numeri: mediana dei tre giri, il valore migliore di ogni colonna in **grassetto**. CPU e memoria sono
misurate sul processo del server (tutti i processi per Node a 6). I dati grezzi sono in [`data/`](data/).

#### Senza sicurezza


**Ping (senza database)** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 100.361 (2,0) | 101.231 (4,0) |
| Dext + correzioni proposte (HTTP.sys) | 95.449 (2,0) | 100.933 (4,0) |
| Dext + correzioni proposte (socket IOCP) | 91.568 (2,0) | 96.515 (4,0) |
| Rust 1.99 · axum | 124.236 (1,4) | 45.769 (9,3) |
| Go 1.27 · net/http | 118.038 (2,0) | 131.275 (3,2) |
| .NET 10 · Kestrel | 108.701 (2,0) | 93.962 (4,0) |
| Node 24 · Fastify, 6 processi | **127.580 (2,0)** | **136.410 (2,8)** |
| Node 24 · Fastify, 1 processo | 22.465 (5,2) | 22.235 (21,1) |
| Spring Boot 4.1 · Java 21 | 93.728 (1,8) | 96.749 (5,0) |

**Select 1 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 31.550 (2,5) | 31.224 (7,8) |
| Dext + correzioni proposte (HTTP.sys) | 31.370 (2,8) | 32.038 (7,7) |
| Dext + correzioni proposte (socket IOCP) | **35.302 (2,2)** | **35.097 (6,9)** |
| Rust 1.99 · axum | 33.229 (2,4) | 33.727 (7,0) |
| Go 1.27 · net/http | 32.501 (3,6) | 32.868 (9,1) |
| .NET 10 · Kestrel | 24.120 (5,3) | 24.045 (17,5) |
| Node 24 · Fastify, 6 processi | 17.358 (10,3) | 16.795 (51,5) |
| Node 24 · Fastify, 1 processo | 6.664 (17,6) | 6.158 (62,5) |
| Spring Boot 4.1 · Java 21 | 24.778 (5,1) | 25.032 (14,5) |

**Select 50 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 16.823 (4,3) | 17.064 (14,6) |
| Dext + correzioni proposte (HTTP.sys) | 17.232 (4,1) | 16.831 (14,7) |
| Dext + correzioni proposte (socket IOCP) | **17.719 (4,5)** | **17.655 (14,0)** |
| Rust 1.99 · axum | 16.643 (4,7) | 16.865 (13,9) |
| Go 1.27 · net/http | 12.778 (7,6) | 12.998 (19,8) |
| .NET 10 · Kestrel | 16.060 (7,4) | 15.579 (20,4) |
| Node 24 · Fastify, 6 processi | 8.425 (23,1) | 7.823 (53,6) |
| Node 24 · Fastify, 1 processo | 2.203 (52,7) | 2.006 (152,7) |
| Spring Boot 4.1 · Java 21 | 13.052 (9,7) | 12.814 (28,6) |

**Insert 100 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | **2.394 (56,8)** | **2.425 (211,6)** |
| Dext + correzioni proposte (HTTP.sys) | 2.299 (65,0) | 2.220 (197,7) |
| Dext + correzioni proposte (socket IOCP) | 2.308 (73,3) | 2.273 (193,1) |
| Rust 1.99 · axum | 2.156 (80,6) | 2.353 (197,7) |
| Go 1.27 · net/http | 2.317 (74,4) | 2.364 (252,7) |
| .NET 10 · Kestrel | 2.274 (62,6) | 2.000 (248,8) |
| Node 24 · Fastify, 6 processi | 2.048 (84,2) | 1.871 (368,1) |
| Node 24 · Fastify, 1 processo | 813 (87,4) | 822 (321,2) |
| Spring Boot 4.1 · Java 21 | 2.098 (124,9) | 2.053 (859,3) |

**CPU per richiesta, µs, 50 connessioni (server utente + kernel; PostgreSQL)**

| server | Ping (senza database) | Select 1 record | Select 50 record | Insert 100 record |
|---|---:|---:|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 16 + 32 | 54 + 57; 74 | 106 + 65; 173 | 362 + 167; 1.046 |
| Dext + correzioni proposte (HTTP.sys) | 17 + 34 | 51 + 57; 76 | 105 + 65; 175 | 353 + 149; 1.037 |
| Dext + correzioni proposte (socket IOCP) | 18 + 18 | 49 + 42; 72 | 105 + 49; 178 | 380 + 154; 1.056 |
| Rust 1.99 · axum | 11 + 17 | 39 + 44; 68 | 130 + 55; 168 | 337 + 117; 1.030 |
| Go 1.27 · net/http | 25 + 21 | 52 + 50; 73 | 183 + 75; 174 | 585 + 263; 921 |
| .NET 10 · Kestrel | 28 + 24 | 57 + 39; 150 | 112 + 42; 212 | 338 + 132; 1.188 |
| Node 24 · Fastify, 6 processi | 27 + 14 | 138 + 44; 143 | 426 + 55; 174 | 670 + 155; 1.231 |
| Node 24 · Fastify, 1 processo | 28 + 16 | 113 + 39; 293 | 408 + 42; 559 | 1.048 + 155; 2.555 |
| Spring Boot 4.1 · Java 21 | 22 + 37 | 86 + 68; 81 | 175 + 70; 201 | 812 + 249; 1.449 |

**Memoria, MB, il valore piu' alto fra tutte le prove (working set / memoria privata)**

| server | working set | privata |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 220 | 359 |
| Dext + correzioni proposte (HTTP.sys) | 85 | 191 |
| Dext + correzioni proposte (socket IOCP) | 104 | 170 |
| Rust 1.99 · axum | 15 | 11 |
| Go 1.27 · net/http | 44 | 77 |
| .NET 10 · Kestrel | 122 | 79 |
| Node 24 · Fastify, 6 processi | 935 | 1.158 |
| Node 24 · Fastify, 1 processo | 218 | 241 |
| Spring Boot 4.1 · Java 21 | 694 | 743 |

Errori (non 2xx o tempo scaduto), tutti i giri: Spring Boot 4.1 · Java 21 19


#### Con la verifica di un JWT a ogni richiesta


**Ping (senza database)** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 84.786 (2,0) | 82.288 (4,0) |
| Dext + correzioni proposte (HTTP.sys) | 94.876 (2,0) | 86.477 (4,0) |
| Dext + correzioni proposte (socket IOCP) | 101.540 (2,0) | 104.373 (4,0) |
| Rust 1.99 · axum | **111.049 (1,3)** | 45.360 (9,8) |
| Go 1.27 · net/http | 104.615 (2,1) | **123.746 (3,6)** |
| .NET 10 · Kestrel | 105.666 (2,0) | 108.087 (4,0) |
| Node 24 · Fastify, 6 processi | 36.867 (3,0) | 37.089 (17,9) |
| Node 24 · Fastify, 1 processo | 5.941 (19,3) | 5.780 (70,0) |
| Spring Boot 4.1 · Java 21 | 83.073 (2,0) | 89.388 (5,5) |

**Select 1 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 30.433 (2,6) | 29.291 (8,6) |
| Dext + correzioni proposte (HTTP.sys) | 31.476 (3,0) | 31.720 (8,2) |
| Dext + correzioni proposte (socket IOCP) | **35.055 (2,2)** | **34.200 (7,0)** |
| Rust 1.99 · axum | 30.566 (2,6) | 31.275 (7,5) |
| Go 1.27 · net/http | 29.346 (4,1) | 29.477 (10,3) |
| .NET 10 · Kestrel | 21.669 (6,1) | 21.518 (17,6) |
| Node 24 · Fastify, 6 processi | 10.749 (13,0) | 10.742 (41,3) |
| Node 24 · Fastify, 1 processo | 3.256 (36,7) | 3.057 (112,6) |
| Spring Boot 4.1 · Java 21 | 23.836 (5,2) | 22.743 (15,9) |

**Select 50 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 16.402 (4,8) | 16.122 (15,3) |
| Dext + correzioni proposte (HTTP.sys) | 16.157 (4,5) | 15.961 (15,4) |
| Dext + correzioni proposte (socket IOCP) | **17.788 (4,1)** | **17.524 (14,5)** |
| Rust 1.99 · axum | 16.379 (4,7) | 16.229 (14,4) |
| Go 1.27 · net/http | 12.729 (7,6) | 13.002 (19,4) |
| .NET 10 · Kestrel | 15.135 (8,9) | 14.759 (26,7) |
| Node 24 · Fastify, 6 processi | 6.729 (25,2) | 7.162 (67,6) |
| Node 24 · Fastify, 1 processo | 1.579 (65,6) | 1.543 (179,8) |
| Spring Boot 4.1 · Java 21 | 12.537 (9,2) | 12.414 (29,6) |

**Insert 100 record** — richieste/s, mediana dei 3 giri (latenza p99 in ms)

| server | 50 connessioni | 200 connessioni |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 2.357 (60,7) | 2.219 (290,9) |
| Dext + correzioni proposte (HTTP.sys) | **2.384 (62,8)** | 2.264 (204,7) |
| Dext + correzioni proposte (socket IOCP) | 2.234 (64,7) | 2.268 (204,8) |
| Rust 1.99 · axum | 2.183 (63,5) | **2.298 (222,5)** |
| Go 1.27 · net/http | 2.366 (61,3) | 2.284 (209,5) |
| .NET 10 · Kestrel | 2.319 (56,2) | 2.265 (191,5) |
| Node 24 · Fastify, 6 processi | 1.097 (105,6) | 2.042 (253,2) |
| Node 24 · Fastify, 1 processo | 654 (104,9) | 679 (348,5) |
| Spring Boot 4.1 · Java 21 | 2.001 (136,2) | 1.895 (1023,2) |

**CPU per richiesta, µs, 50 connessioni (server utente + kernel; PostgreSQL)**

| server | Ping (senza database) | Select 1 record | Select 50 record | Insert 100 record |
|---|---:|---:|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 21 + 34 | 56 + 58; 76 | 114 + 67; 181 | 364 + 146; 1.081 |
| Dext + correzioni proposte (HTTP.sys) | 19 + 33 | 55 + 57; 76 | 113 + 69; 180 | 361 + 168; 1.056 |
| Dext + correzioni proposte (socket IOCP) | 20 + 17 | 53 + 42; 71 | 113 + 48; 174 | 370 + 141; 1.118 |
| Rust 1.99 · axum | 18 + 17 | 51 + 44; 71 | 136 + 52; 170 | 350 + 116; 1.043 |
| Go 1.27 · net/http | 33 + 20 | 64 + 54; 74 | 198 + 73; 179 | 581 + 277; 908 |
| .NET 10 · Kestrel | 32 + 26 | 69 + 39; 154 | 122 + 45; 216 | 360 + 124; 1.096 |
| Node 24 · Fastify, 6 processi | 137 + 22 | 299 + 63; 166 | 575 + 70; 220 | 1.061 + 176; n/a |
| Node 24 · Fastify, 1 processo | 148 + 20 | 257 + 49; 406 | 547 + 70; 588 | 1.418 + 190; 2.778 |
| Spring Boot 4.1 · Java 21 | 31 + 35 | 99 + 65; 78 | 194 + 72; 199 | 830 + 237; 1.358 |

**Memoria, MB, il valore piu' alto fra tutte le prove (working set / memoria privata)**

| server | working set | privata |
|---|---:|---:|
| Dext 1.0.1 (HTTP.sys) | 211 | 359 |
| Dext + correzioni proposte (HTTP.sys) | 82 | 201 |
| Dext + correzioni proposte (socket IOCP) | 107 | 173 |
| Rust 1.99 · axum | 15 | 10 |
| Go 1.27 · net/http | 44 | 78 |
| .NET 10 · Kestrel | 123 | 79 |
| Node 24 · Fastify, 6 processi | 1.021 | 1.217 |
| Node 24 · Fastify, 1 processo | 212 | 238 |
| Spring Boot 4.1 · Java 21 | 716 | 787 |

Errori (non 2xx o tempo scaduto), tutti i giri: Spring Boot 4.1 · Java 21 26

## Come leggere i numeri

- **Una macchina sola, nel cloud.** Ogni valore è la mediana di tre giri fatti in momenti diversi. Su questa
  macchina virtuale certi minuti sono più lenti di altri per tutti i server: nelle nostre verifiche lo stesso
  binario di Dext ha fatto 68.000 o 101.000 richieste al secondo sul Ping a dieci minuti di distanza, e un
  server HTTP.sys è passato da circa 95.000 a 74.000 nel giro di due minuti. Differenze di pochi punti
  percentuali non significano niente; quanto ogni valore varia nei tre giri si vede nei dati grezzi.
- **Il Ping** manda 50 o 200 connessioni contro una risposta di pochi byte: a 100.000 richieste al secondo
  ogni andata e ritorno dura mezzo millisecondo, e nessun server usa tutta la sua CPU. La prova misura la
  latenza, ed è per questo la più sensibile al momento. Il generatore di carico ha due vCPU e probabilmente
  non va molto oltre le 130.000 richieste al secondo. Rust a 200 connessioni resta a 38.000-46.000 in tutti i
  giri; non l'abbiamo indagato e lo riportiamo come misurato.
- **Insert 100 record** è limitato da PostgreSQL (una conferma sincrona per lotto, circa 1,5 ms su questo
  disco). Risparmiare CPU nel server non alza questo numero.
- **La CPU per richiesta** è la CPU del processo del server durante la prova, divisa per le richieste
  riuscite, separata in utente e kernel, più la CPU di PostgreSQL. ⚠️ Per le due righe di Dext su HTTP.sys una
  parte del lavoro di HTTP.sys gira nel kernel di Windows fuori dal processo del server (nel processo
  "System") e non è contata: sembrano più leggere di quanto sono. Il motore a socket, Kestrel, Rust, Go, Node
  e Java fanno il lavoro di rete dentro il processo.
- **La memoria** si legge alla fine di ogni prova; la tabella riporta il valore più alto. Il **working set** è
  la RAM che il processo occupa; la **memoria privata** è quella che Windows ha impegnato per il processo,
  usata o no. Per Dext la differenza è il gestore di memoria (mimalloc): ogni thread che serve richieste
  riceve un suo segmento di memoria, e mimalloc ne impegna più di quanta ne tocca. Nella nostra misura dopo
  la prova di Insert, su 187 MB di memoria privata 176 MB erano impegnati da mimalloc, 23 MB toccati, e 16 MB
  erano oggetti vivi. Dext usa 32 thread di lavoro perché un thread aspetta mentre il database risponde; con 8
  la memoria si dimezza ma Insert perde il 40%.
- **La verifica del JWT**: ogni server verifica un token HS256 in un middleware prima di ogni endpoint (firma
  confrontata a tempo costante, `alg` deve essere `HS256`, `exp` nel futuro; altrimenti 401). Dext usa
  `RequireJwt` di DextBridge. Una differenza: DextBridge tiene in una cache il token già verificato, come fa di
  default in produzione, quindi dopo la prima richiesta non ricalcola la firma; gli altri la ricalcolano a ogni
  richiesta. Su questa macchina la verifica del token aggiunge a Dext circa 2 µs di CPU per richiesta. (In
  produzione DextBridge controlla anche che ogni endpoint sia dichiarato, il suo controllo d'accesso "chiuso di
  default": circa 3 µs in più per richiesta. Non è in questi numeri, perché gli altri non hanno niente di
  simile.)
- **Errori**: solo Spring Boot ha avuto errori (risposte non 2xx o tempo scaduto): a novembre da 3 a 13 per
  giro su circa 30.000 richieste, tutti su Insert 100 a 200 connessioni (per dicembre vedi sopra).
- **Node con 6 processi, Insert 100 col JWT, 50 connessioni** (novembre): in due giri su tre ha fatto la metà dei lotti
  soliti (1.097 e 873 invece di ~2.000), e la CPU di PostgreSQL di quelle prove esce negativa, cioè durante la
  prova si sono chiuse delle connessioni al database. La causa probabile: node-postgres chiude una connessione
  del pool ferma da più di 10 s (il suo `idleTimeoutMillis` di default), e la pulizia della tabella prima di
  ogni prova di Insert lascia il pool fermo abbastanza a lungo; Node riapre poi le connessioni sotto carico.
  Abbiamo tenuto i default di ogni piattaforma, quindi lo riportiamo come misurato.

## Le regole (le stesse per tutti)

- **La macchina**: una macchina virtuale nel cloud (QEMU/KVM) con 8 vCPU (Intel Xeon, Cascade Lake), 16 GB di
  RAM, Windows Server 2025 (build 26100), piano energetico "Prestazioni elevate". Il server in prova e
  PostgreSQL girano sulle vCPU 0-5, il generatore di carico sulle vCPU 6-7 (affinità dei processori, impostata
  subito dopo l'avvio del server, allo stesso modo per tutti).
- **Il generatore di carico**: [bombardier](https://github.com/codesenberg/bombardier) 1.2.6, sulla stessa
  macchina.
- **Il database**: PostgreSQL 17.11 sulla stessa macchina, configurazione di default (128 MB di shared
  buffers, conferma sincrona), connessioni su localhost. Una tabella, `clienti`, 100.000 righe:

  ```sql
  CREATE TABLE clienti (
    id              BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    ragione_sociale VARCHAR(80)  NOT NULL,
    citta           VARCHAR(40)  NOT NULL,
    email           VARCHAR(80),
    saldo           NUMERIC(12,2) NOT NULL DEFAULT 0,
    creato          TIMESTAMP    NOT NULL
  );
  ```

  Prima di ogni prova di Insert le righe inserite si cancellano, poi `VACUUM ANALYZE` e `CHECKPOINT`: ogni
  server parte dalla stessa tabella.
- **Connessioni al database**: un pool di **16** per ogni server. Node con 6 processi lo divide: 2 per
  processo, 12 in tutto.
- **Le quattro prove**, lo stesso lavoro per tutti:

  | prova | endpoint | cosa fa |
  |---|---|---|
  | **Ping (senza database)** | `GET /ping` | risponde `{"ok":true}`: il costo del solo HTTP |
  | **Select 1 record** | `GET /clienti/42` | legge una riga per chiave primaria (6 colonne) e la restituisce in JSON |
  | **Select 50 record** | `GET /clienti?pagina=3` | legge una pagina di 50 righe (`ORDER BY id LIMIT 50 OFFSET 100`) e la restituisce in JSON |
  | **Insert 100 record** | `POST /clienti/batch` | riceve 100 righe in JSON e le inserisce in una transazione |

  Per Insert, Dext, Rust, Go, .NET e Node mandano **una** istruzione con gli array
  (`INSERT ... SELECT * FROM unnest($1, ..., $5)`); Spring Boot usa il batch di JDBC (`batchUpdate` con
  `reWriteBatchedInserts=true`), il modo documentato sulla sua piattaforma.
- **Ogni prova**: 5 s di riscaldamento a 50 connessioni, poi 15 s a **50** e 15 s a **200** connessioni.
- **Tre giri**, in ordine alternato (avanti, indietro, avanti): nessun server gira sempre per primo o per
  ultimo. Una calibrazione della CPU della macchina (un lavoro fisso con 1, 4 e 8 processi) prima e dopo ogni
  tornata (e in mezzo, a dicembre) mostra quanto si sposta la sua velocità (in [`data/`](data/)): a novembre è
  rimasta la stessa, a dicembre si è spostata di circa il 7%.
- **Ognuno al meglio, senza trucchi**: build di rilascio, le impostazioni di produzione che ogni piattaforma
  documenta, niente di regolato apposta per questa prova.

## Chi gareggia

| riga nelle tabelle | versioni | come gira |
|---|---|---|
| **Dext 1.0.1 (HTTP.sys)** | Dext 1.0.1 (tag `v1.0.1`), DextBridge, ZeosLib 8.0.1-beta, mimalloc 2.5.2, Delphi 12 (compilatore 36.0), Win64 release | HTTP.sys, 32 thread di lavoro, 8 ricezioni in attesa |
| **Dext + correzioni proposte (HTTP.sys)** | lo stesso, Dext 1.0.1 più le modifiche elencate sotto | HTTP.sys, 32 thread di lavoro, 8 ricezioni in attesa |
| **Dext + correzioni proposte (socket IOCP)** | lo stesso binario della riga precedente | il motore a socket IOCP di Dext, 32 thread di lavoro |
| **Dext main (HTTP.sys)** (dicembre) | Dext main `c87ff1c6` (18 novembre 2026), DextBridge dell'11 dicembre, ZeosLib 8.0.1-beta, mimalloc 2.5.2, Delphi 12, Win64 release | HTTP.sys con `WithSkipIocpOnSuccess`, 32 thread di lavoro, 8 ricezioni in attesa |
| **Dext main (socket IOCP)** (dicembre) | lo stesso binario della riga precedente | il motore a socket IOCP di Dext, 32 thread di lavoro |
| **Rust 1.99 · axum** | rustc 1.99.1, axum 0.8.9, tokio 1.54.1, tokio-postgres 0.7.18, deadpool-postgres 0.14.2, serde_json 1.0.154 | un processo, runtime multi-thread, LTO, `prepare_cached` |
| **Go 1.27 · net/http** | Go 1.27.0, pgx 5.11.0 (pgxpool) | un processo, `net/http` e `encoding/json` della libreria standard |
| **.NET 10 · Kestrel** | .NET SDK 10.0.403, ASP.NET Core 10 (minimal API, slim builder), Npgsql 10.0.3 | un processo, Kestrel, GC del server, ReadyToRun, PGO a livelli |
| **Node 24 · Fastify, 1 / 6 processi** | Node 24.20.0, Fastify 5.12.5, pg 8.23.1 | un processo, o un cluster di 6 |
| **Spring Boot 4.1 · Java 21** | Spring Boot 4.1.1 (Spring MVC 7.0.9, Tomcat 11.0.24, Jackson 3.1.5), HikariCP 7.0.2, driver JDBC di PostgreSQL 42.7.13, OpenJDK 21.0.12 | un processo, `JdbcTemplate` |

Le due righe di Dext "con le correzioni proposte" usano **la stessa libreria DextBridge** della riga Dext
1.0.1; cambia solo Dext. Ogni server prepara le istruzioni come fa di default il suo driver:
DextBridge/ZeosLib, Rust (`prepare_cached`) e Go (la cache delle istruzioni di pgx) le tengono preparate; il
driver JDBC di PostgreSQL le prepara sul server dopo 5 esecuzioni; Npgsql (senza `Max Auto Prepare`) e
node-postgres non le preparano. Si vede nella CPU di PostgreSQL per richiesta.

## Cosa abbiamo cambiato in Dext, e perché

Ogni modifica è stata mandata a Dext come issue o pull request su dotpas/dext, aperte il 6 novembre 2026 ed
entrate in Dext main l'8 e l'11 novembre 2026: [#278](https://github.com/dotpas/dext/issues/278), [#279](https://github.com/dotpas/dext/pull/279), [#280](https://github.com/dotpas/dext/pull/280), [#281](https://github.com/dotpas/dext/pull/281), [#282](https://github.com/dotpas/dext/pull/282).

Sopra Dext 1.0.1, nelle righe "con le correzioni proposte":

- **una memoria liberata e poi usata nel motore HTTP.sys**: un contesto leggeva il suo motore da una richiesta
  o da una risposta già riciclata o liberata, e il thread di lavoro finiva in silenzio. Corretto (il contesto
  tiene un suo riferimento). Issue [#278](https://github.com/dotpas/dext/issues/278), pull request [#279](https://github.com/dotpas/dext/pull/279);
- **la memoria del motore HTTP.sys**: ogni contesto del pool allocava subito un buffer da 64 KB per il corpo,
  e ogni thread teneva fino a 64 contesti. Ora il buffer si alloca solo quando un corpo va ricevuto a parte, e
  ogni thread tiene 32 contesti (nelle nostre misure la memoria privata è passata da circa 280 a circa 104 MB).
  Pull request [#280](https://github.com/dotpas/dext/pull/280);
- **gli invii di HTTP.sys che finiscono subito** si chiudono sul posto (`FILE_SKIP_COMPLETION_PORT_ON_SUCCESS`):
  un risveglio in meno di un thread per richiesta. Pull request [#281](https://github.com/dotpas/dext/pull/281);
- **il motore a socket IOCP**, che Dext 1.0.1 ha già ma di default non usa per HTTP (pull request [#282](https://github.com/dotpas/dext/pull/282)):
  - robustezza per un server esposto alla rete: limiti sulla dimensione delle intestazioni e del corpo (431,
    413), richieste malformate (400), `Transfer-Encoding` non gestito (501), versioni di HTTP (505),
    `Connection: close` e HTTP/1.0, `Expect: 100-continue`, `SO_UPDATE_ACCEPT_CONTEXT` sui socket accettati;
    26 test;
  - velocità: gli invii che finiscono subito si chiudono sul posto, il corpo si invia per riferimento senza
    copiarlo, il buffer di ricezione e gli oggetti di richiesta e risposta si riusano per connessione;
  - l'intestazione `Date`, che HTTP/1.1 richiede.

Per usare il motore a socket su Windows il nostro server di prova lo sceglie con una variabile d'ambiente: Dext
1.0.1 non ha un'opzione per farlo. La build misurata ha anche tre piccole modifiche che non sono nelle pull
request e non hanno dato differenze misurabili: richieste e risposte liberate fuori dal lock del loro pool, i due
riferimenti di un contesto rilasciati insieme dopo un invio, e un `try/except` che registra un'eccezione uscita
dal ciclo dei thread di HTTP.sys (non ce ne sono state).

Non in questi numeri, misurato a parte: un aggancio con cui un thread di lavoro fermo da un secondo chiede al
gestore di memoria di ripulire il proprio heap. Dopo un carico dimezza la memoria privata a riposo, senza un
costo misurabile.

## Dati grezzi

La cartella [`data/`](data/) contiene tutte le misure: una riga per server, giro, prova e numero di
connessioni.

| file | contenuto |
|---|---|
| `2026-11-05_no-auth.csv` | la tornata senza sicurezza (5 novembre) |
| `2026-11-06_jwt.csv` | la tornata con la verifica del JWT a ogni richiesta (6 novembre) |
| `2026-11-0{5,6}_calibration_{before,after}.csv` | la calibrazione della CPU della macchina prima e dopo ogni tornata (ms per un lavoro fisso con 1, 4 e 8 processi) |
| `2026-12-11_no-auth.csv` | la tornata di dicembre senza sicurezza (11 dicembre) |
| `2026-12-11_jwt.csv` | la tornata di dicembre con la verifica del JWT a ogni richiesta (11 dicembre) |
| `2026-12-11_calibration_{before,middle,after}.csv` | la calibrazione della CPU prima, in mezzo e dopo la tornata di dicembre |

Le colonne delle tornate: `utc` (fine della prova), `server`, `round` (giro), `test` (prova),
`connections`, `requests_per_s`, `latency_p50_ms`, `latency_p99_ms`, `responses_2xx`, `errors`,
`cpu_server_s`, `cpu_postgres_s` (secondi di CPU nei 15 s), `working_set_mb`, `private_mb` (alla fine della
prova), `startup_s` (fino a quando la porta accetta connessioni), `cpu_server_user_s`, `cpu_server_kernel_s`.

## Cosa questa prova non è

- una macchina, un sistema operativo (Windows), un database (PostgreSQL), risposte piccole;
- il generatore di carico gira sulla stessa macchina;
- non sostituisce la misura della propria applicazione.

Abbiamo misurato Dext anche con Firebird (embedded e server); quei numeri non sono qui perché gli altri server
non sono stati provati su Firebird.
