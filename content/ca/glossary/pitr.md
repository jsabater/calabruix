---
title: "Point-In-Time Recovery"
date: 2026-12-08
---

Point-In-Time Recovery (PITR) és una tècnica de restauració de bases de dades que permet recuperar l'estat de les dades en un instant concret, per exemple just abans d'un esborrat accidental. Es parteix d'una còpia física de la base de dades i s'hi reaprofiten, en ordre, els registres de transaccions (a PostgreSQL, els fitxers WAL) arxivats des d'aleshores fins a l'instant desitjat.
