# CLAUDE.md

Guida per assistenti AI (Claude Code e affini) che lavorano su questo repository.
This file documents the codebase for AI assistants. Domain terminology is kept in
Italian because the project, its data, and its users are Italian.

## Cos'è questo progetto

**CAD-EDILIZIO** è una base di conoscenza (knowledge base) per un futuro
**CAD 2D edilizio**: uno strumento di disegno tecnico assistito da AI per la
progettazione di edifici residenziali secondo la normativa italiana.

Allo stato attuale il repository contiene **solo la knowledge base** dei
regolamenti edilizi e delle regole compositive — **non c'è ancora codice
applicativo** (niente front-end CAD, niente backend, niente build system).
Il cuore del progetto è il file `cad_rules.json`.

## Struttura del repository

```
.
├── README.md        # Descrizione sintetica del progetto
├── cad_rules.json   # Knowledge base: regole dimensionali e normative edilizie
└── CLAUDE.md        # Questo file
```

## `cad_rules.json` — il file principale

È un singolo documento JSON che codifica i **valori minimi di legge** e le
**dimensioni standard** della progettazione edilizia residenziale italiana.
Viene pensato per essere consumato da un assistente AI che valida e suggerisce
dimensioni durante il disegno.

### Convenzioni dei dati

- **Unità di misura**: millimetri (`mm`) salvo diversa indicazione esplicita.
  Le superfici sono in metri quadrati (`mq`), le distanze urbanistiche in metri (`m`).
  I suffissi nelle chiavi dichiarano l'unità: `_mm`, `_m`, `_mq`, `_percent`, `_gradi`, `_lux`.
- **Lingua**: tutte le chiavi e i contenuti sono in **italiano**. Mantenere questa convenzione.
- **Chiavi `_meta` e `_nota`**: i campi che iniziano con underscore sono
  metadati/commenti descrittivi, non valori da validare.
- **Valori = minimi di legge**: salvo diversa indicazione, i numeri sono i
  minimi normativi. Esistono campi `*_consigliato_*` per i valori raccomandati
  e campi `deroga_*` per le eccezioni ammesse (es. recupero sottotetti).

### Sezioni principali

| Sezione | Contenuto |
| --- | --- |
| `_meta` | Versione, riferimenti normativi, unità, note generali |
| `altezze_minime` | Altezze nette interne (locali abitabili/accessori, sottotetti, garage) |
| `superfici_minime` | Superfici e larghezze minime dei locali (soggiorno, cucine, camere, bagni, ecc.) |
| `aperture` | Porte e finestre: luci minime, standard, rapporto aeroilluminante |
| `dotazioni_minime_alloggio` | Requisiti minimi per numero di occupanti |
| `spessori_costruttivi` | Spessori tipici di muri, tramezze, solai |
| `accessibilita_DM236` | Requisiti di accessibilità (DM 236/89) |
| `distanze_urbanistiche` | Distanze minime da confini, fabbricati, strade |
| `comfort_ambientale` | Illuminazione, temperatura, ricambi d'aria |
| `suggerimenti_ai` | Istruzioni operative per l'assistente AI |

### Riferimenti normativi (in `_meta.riferimenti`)

- **DM 5 luglio 1975** — requisiti minimi delle abitazioni (altezze, superfici, aeroilluminazione)
- **DM 14 giugno 1989 n. 236** — accessibilità
- **DPR 380/2001** — Testo Unico Edilizia
- **UNI 10339** — impianti aeraulici
- **DM 1444/1968** — distanze urbanistiche
- Norme igienico-sanitarie regionali tipo

> ⚠️ I valori sono minimi nazionali. Il **Regolamento Edilizio comunale** e le
> **Leggi Regionali** possono prevalere: molte note nel file lo ricordano
> esplicitamente (es. sottotetti, distanze urbanistiche).

## Regole operative per l'assistente AI

La sezione `suggerimenti_ai.istruzioni` del JSON definisce il comportamento atteso.
In sintesi, quando assisti su progettazione/validazione di disegni:

- Verifica sempre che ogni locale rispetti **superficie** e **altezza** minime;
  segnala all'utente se un valore è sotto i minimi di legge.
- Default costruttivi: **muro esterno 450 mm**, **tramezza interna 120 mm**.
- Porte interne standard: **800×2000 mm** (luce netta).
- Finestre: superficie finestrata ≥ **1/8** della superficie del pavimento.
- Altezza minima locali abitabili: **2700 mm** (deroga recupero: 2400 mm).

## Come modificare la knowledge base

- Mantieni il JSON **valido** e formattato in modo coerente con lo stile esistente
  (indentazione a 2 spazi, chiavi in italiano snake_case).
- Verifica la sintassi prima di committare, ad esempio:
  ```bash
  python3 -m json.tool cad_rules.json > /dev/null && echo "JSON OK"
  ```
- Quando aggiungi un nuovo valore numerico, **includi il suffisso di unità** nella chiave.
- Quando un valore deriva da una norma specifica, **citala** in una chiave `_nota` o `nota`.
- Aggiorna `_meta.versione` per modifiche sostanziali e, se introduci una nuova
  fonte, aggiungila a `_meta.riferimenti`.

## Workflow di sviluppo (Git)

- Branch di default: `main`.
- Sviluppa sul branch di feature assegnato e apri PR verso `main`; **non** fare
  push diretto su `main` senza permesso esplicito.
- Repository GitHub: `eb-webdev/cad-edilizio`.
- Messaggi di commit: in italiano, descrittivi (coerenti con lo storico, es.
  `init: carica knowledge base regolamenti edilizi`).
- Non creare Pull Request a meno che non venga richiesto esplicitamente.

## Note per evoluzioni future

Quando verrà aggiunto codice applicativo (CAD front-end, backend, validatori),
aggiorna questo file con: comandi di build/test/lint, architettura dei moduli e
punto di integrazione con `cad_rules.json` (che resta la fonte unica di verità
per le regole dimensionali e normative).
