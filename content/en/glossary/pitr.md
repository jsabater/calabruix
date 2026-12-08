---
title: "Point-In-Time Recovery"
date: 2026-12-08
---

Point-In-Time Recovery (PITR) is a database restore technique that recovers the state of the data at a specific moment, for example just before an accidental deletion. It starts from a physical backup of the database and replays, in order, the transaction logs (in PostgreSQL, the WAL files) archived since then up to the desired moment.
