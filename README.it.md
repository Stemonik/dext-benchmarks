# Dext benchmarks

*[English version](README.md)*

Come si confronta un server REST costruito su [Dext](https://github.com/dotpas/dext) (Delphi, di Cesar
Romero) con Rust, Go, .NET, Node e Spring Boot: la stessa macchina, lo stesso database, le stesse quattro
prove, eseguite il 5 novembre 2026 (senza sicurezza) e il 6 novembre 2026 (con la verifica di un JWT a ogni
richiesta). Abbiamo misurato Dext 1.0.1 com'è stato pubblicato, Dext con le modifiche
che proponiamo per il suo motore HTTP.sys, e Dext col suo motore a socket IOCP e le modifiche che proponiamo
per quello.

> **Cosa misurano le righe "Dext".** Il nostro server di prova è **DextBridge** (la nostra libreria di accesso
> ai dati su ZeosLib) che gira su Dext. I numeri sono Dext + DextBridge + ZeosLib, non Dext da solo. Gli altri
> server sono scritti con le librerie consuete della loro piattaforma, senza ORM. I sorgenti dei server di
> prova non sono in questo repository; sono disponibili su richiesta.

## In breve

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

## Risultati

Tutti i numeri: mediana dei tre giri, il valore migliore di ogni colonna in **grassetto**. CPU e memoria sono
misurate sul processo del server (tutti i processi per Node a 6). I dati grezzi sono in [`data/`](data/).

### Senza sicurezza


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


### Con la verifica di un JWT a ogni richiesta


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
- **Errori**: solo Spring Boot ha avuto errori (risposte non 2xx o tempo scaduto): da 3 a 13 per giro su
  circa 30.000 richieste, tutti su Insert 100 a 200 connessioni.
- **Node con 6 processi, Insert 100 col JWT, 50 connessioni**: in due giri su tre ha fatto la metà dei lotti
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
  tornata mostra la stessa velocità per tutto il tempo (in [`data/`](data/)).
- **Ognuno al meglio, senza trucchi**: build di rilascio, le impostazioni di produzione che ogni piattaforma
  documenta, niente di regolato apposta per questa prova.

## Chi gareggia

| riga nelle tabelle | versioni | come gira |
|---|---|---|
| **Dext 1.0.1 (HTTP.sys)** | Dext 1.0.1 (tag `v1.0.1`), DextBridge, ZeosLib 8.0.1-beta, mimalloc 2.5.2, Delphi 12 (compilatore 36.0), Win64 release | HTTP.sys, 32 thread di lavoro, 8 ricezioni in attesa |
| **Dext + correzioni proposte (HTTP.sys)** | lo stesso, Dext 1.0.1 più le modifiche elencate sotto | HTTP.sys, 32 thread di lavoro, 8 ricezioni in attesa |
| **Dext + correzioni proposte (socket IOCP)** | lo stesso binario della riga precedente | il motore a socket IOCP di Dext, 32 thread di lavoro |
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

Ogni modifica è stata mandata a Dext come issue o pull request su dotpas/dext, aperte il 6 novembre 2026 e non
ancora esaminate quando abbiamo scritto queste righe: [#278](https://github.com/dotpas/dext/issues/278), [#279](https://github.com/dotpas/dext/pull/279), [#280](https://github.com/dotpas/dext/pull/280), [#281](https://github.com/dotpas/dext/pull/281), [#282](https://github.com/dotpas/dext/pull/282).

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

Le colonne delle due tornate: `utc` (fine della prova), `server`, `round` (giro), `test` (prova),
`connections`, `requests_per_s`, `latency_p50_ms`, `latency_p99_ms`, `responses_2xx`, `errors`,
`cpu_server_s`, `cpu_postgres_s` (secondi di CPU nei 15 s), `working_set_mb`, `private_mb` (alla fine della
prova), `startup_s` (fino a quando la porta accetta connessioni), `cpu_server_user_s`, `cpu_server_kernel_s`.

## Cosa questa prova non è

- una macchina, un sistema operativo (Windows), un database (PostgreSQL), risposte piccole;
- il generatore di carico gira sulla stessa macchina;
- non sostituisce la misura della propria applicazione.

Abbiamo misurato Dext anche con Firebird (embedded e server); quei numeri non sono qui perché gli altri server
non sono stati provati su Firebird.
