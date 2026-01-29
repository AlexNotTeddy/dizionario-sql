# 📘 Dizionario SQL

Riferimento SQL interattivo strutturato come albero di conoscenza: **tronco** (blocchi fondamentali della query) + **16 mondi** tematici (stringhe, date, numeri, join, window functions, DDL, DML, ecc.). Contenuti in **italiano**. Ogni argomento include esempi SQL, spiegazioni, note opzionali e link a sezioni correlate.

Il progetto riproduce un flusso di apprendimento strutturato:  
**tronco** → **mondi** → **web app** con navigazione, ricerca full-text, tema chiaro/scuro, “Vedi anche” e “Visti di recente”.

---

## 🎯 Obiettivi

- Fornire un riferimento SQL organizzato per tema (tronco + mondi).
- Consentire navigazione, ricerca e consultazione rapida da browser.
- Mantenere contenuti in Markdown (portabili, modificabili) e renderli come web app.

---

## 🛠️ Tecniche e strumenti

- **HTML, CSS, JavaScript** (vanilla, nessun framework)
- **Marked.js** — conversione Markdown → HTML
- **Prism.js** — syntax highlighting SQL (tema dark/light)
- **Fetch API** — caricamento dinamico dei file `.md` al click
- **localStorage** — persistenza tema (chiaro/scuro) e “Visti di recente”
- **Server locale** — Python `http.server` o `npx serve` (necessario per `fetch` dei `.md`; vedi [README_WEB.md](README_WEB.md))

---

## 📂 Struttura del repository

```
dizionario-sql/
├── Images/
│   └── screenshot.png
├── index.html
├── README.md
├── README_WEB.md
├── Indice.md
├── 00_TRONCO.md
├── 01_MONDO_DELLE_STRINGHE.md
├── 02_MONDO_DELLE_DATE_E_TEMPI.md
├── 03_MONDO_DEI_NUMERI.md
├── 04_MONDO_DELLE_AGGREGAZIONI.md
├── 05_MONDO_DEI_JOIN_E_RELAZIONI.md
├── 06_MONDO_DELLE_SUBQUERY_E_LOGICA_COMPLESSA.md
├── 07_MONDO_DELLE_WINDOW_FUNCTIONS.md
├── 08_MONDO_DELLA_MODELLAZIONE_DATI_(DDL).md
├── 09_MONDO_DEL_CONTROLLO_DATI_(DML).md
├── 10_MONDO_DELLE_PERMISSIONI_E_INFRASTRUTTURA.md
├── 11_MONDO_DELLE_PERFORMANCE_E_OTTIMIZZAZIONE.md
├── 12_MONDO_DELLE_CONDIZIONI_E_LOGICA.md
├── 13_MONDO_DEI_TIPI_DI_DATI_SPECIALI.md
├── 14_MONDO_GEOSPATIAL_E_MATRICIALE.md
├── 15_MONDO_DI_UTILITÀ_VARIE.md
└── .gitignore
```

---

## 🧾 File principali

| File | Descrizione |
|------|-------------|
| **index.html** | Single-page app: layout, sidebar, ricerca, tema, fetch dei `.md`, rendering con Marked, highlight SQL con Prism, “Vedi anche”, “Visti di recente”, pulsante Copia sui blocchi SQL. |
| **00_TRONCO.md** | Blocchi fondamentali: `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`/`OFFSET`, `DISTINCT`, `UNION`, `INTERSECT`/`EXCEPT`, `EXPLAIN`, `WITH`/CTE, `INTO`. |
| **01–15_MONDO_*.md** | Mondi tematici: stringhe, date, numeri, aggregazioni, join, subquery, window functions, DDL, DML, permessi, performance, condizioni, tipi speciali, geospatial, utilità. Ogni file usa `<!-- related: id\|Titolo, ... -->` per “Vedi anche”. |
| **Indice.md** | Indice di tutti gli argomenti con link alle sezioni. |
| **README_WEB.md** | Istruzioni dettagliate per avviare la pagina (Python, Node, Live Server) e perché serve un server locale (same-origin policy). |

---

## 🖼️ Screenshot

![Dizionario SQL - interfaccia](Images/screenshot.png)

---

## 📥 Come visualizzare l’app

La pagina carica i `.md` via `fetch`. Da `file://` il browser blocca il caricamento; serve un **server locale**.

**Python:**
```bash
cd /path/to/dizionario-sql
python -m http.server 8000
```
Su Windows, se `python` non è trovato: `py -m http.server 8000`.

**Node.js:**
```bash
npx serve . -p 8000
```
(dalla cartella del progetto)

Poi apri **http://localhost:8000** nel browser. Per dettagli (PowerShell, `py` vs `python`, same-origin): [README_WEB.md](README_WEB.md).

---

## 🎓 Cosa ho imparato

- Strutturare una **single-page app** senza framework (fetch, rendering on demand).
- Usare **Markdown** come sorgente dei contenuti e **Marked** per renderizzarli in HTML.
- Implementare **ricerca full-text** su tutti i contenuti (tokenizer, indice, dropdown).
- Gestire **tema chiaro/scuro** e preferenze in **localStorage**.
- Servire l’app da **server locale** (Python/Node) e capire perché `file://` non basta (same-origin policy).

---

## 📎 Contatti

**LinkedIn:** [https://www.linkedin.com/in/fokou-alex-679014212/](https://www.linkedin.com/in/fokou-alex-679014212/)  
**Email:** teddyalex.fokou@mail.polimi.it
