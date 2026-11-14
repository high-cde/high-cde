# ZDOS1.3

Profilo GitHub dell'account **high-cde**, titolare **ZDOS1.3** (P.IVA 11040550961).

Licenza proprietaria [ZSEL-1.0](LICENSE), tutti i diritti riservati. Copyright (c) 2026 ZDOS1.3.

I repository di questo account sono **privati**. Questo file descrive l'ecosistema e i siti ospitati sul VPS; non è un indice di repository pubblici e non punta a GitHub Pages (attualmente non attive).

## Siti

- Landing: [https://x-zdos.it](https://x-zdos.it)
- Pagina $DSN: [https://x-zdos.it/dsn](https://x-zdos.it/dsn)
- ZSwap: [https://swap.x-zdos.it](https://swap.x-zdos.it)
- ZQuest: [https://quest.x-zdos.it](https://quest.x-zdos.it)

Profilo X: [@ZDOS_Core](https://x.com/ZDOS_Core)

## Componenti

- **ZDOS**: sistema operativo sperimentale (ISO live x86_64, avvio BIOS).
- **Æsir**: motore di policy e controllo di accesso su saldo $DSN.
- **ZLang**: linguaggio, compilatore e macchina virtuale.
- **zdesk**: dashboard di lavoro, con il tab Radar (sola lettura).
- **ZSwap** e **ZQuest**: interfacce sul VPS, agli indirizzi sopra.

## Token

**$DSN** è ufficiale su entrambe le catene:

- Polygon PoS (ERC-20, 18 decimali): `0xfc90516a1f736FaC557e09D8853dB80dA192c296`
- Solana (Token-2022, 6 decimali): `35w74RT77BPSYNpmzpvxmR9wu2ihpgzubKy4bkGHR3F4`

`EnxZzNG8ZarHt1Tez4ipu5yUnXj8rAbyAnXttxnMpump` è xZDOS pump.fun (legacy, non $DSN ufficiale).

**VELVET** ($OV) è un token community su Solana (Token-2022, 6 decimali): `2EN6Y1zM4yyt41gE2muzdJSAgRCAZiXqnmkgpbrspump`. Nessun rendimento, nessuna promessa finanziaria.

## Questo repository

Contiene documentazione e file sorgente `.zl` relativi al modulo `high-cde`, a una configurazione di mesh e a un manifest:

- [`mesh_route.zl`](mesh_route.zl) dichiara un nodo `high-cde`, un protocollo di routing e un valore di cifratura.
- [`sovereign_manifest.zl`](sovereign_manifest.zl) definisce il modulo `high-cde` e richiama `verify_zero_legacy()` e `connect_dsn_mesh()`.
- [`zlang_core/high-cde_engine.zl`](zlang_core/high-cde_engine.zl) definisce `execute_native_workflow()`, che richiama funzioni indicate come appartenenti a `zdos.kernel` e `zdos.dsn_ledger`.
- [`docs/wiki/`](docs/wiki/) raccoglie pagine su architettura, operazioni e roadmap.

Queste descrizioni riportano ciò che è dichiarato nei file; da sole non attestano che le funzioni, le dipendenze o i protocolli siano implementati o verificati in un ambiente eseguibile. Il repository non documenta una toolchain né test automatizzati per i file `.zl`.

## Licenza

I termini sono nel file [`LICENSE`](LICENSE) (ZSEL-1.0, ZDOS1.3). Consultarlo prima di usare, modificare o ridistribuire i contenuti.
