# Dizionario SQL — Pagina web

Pagina web per imparare SQL usando i contenuti dei file 00–15 (TRONCO + Mondi).

## Come visualizzare la pagina

La pagina legge i contenuti dai file `.md` (00_TRONCO.md, 01_MONDO_DELLE_STRINGHE.md, ecc.) quando clicchi su un mondo nel menu.

**Perché non basta aprire index.html con doppio clic?**  
Se apri `index.html` direttamente dal disco (doppio clic o “Apri con browser”), l’indirizzo sarà tipo `file:///C:/.../index.html`. In questo caso il browser **blocca** la lettura degli altri file nella stessa cartella (è una regola di sicurezza). Quindi i mondi non si caricheranno e vedrai un messaggio di errore.

**Cosa fare:** avviare un **server locale** = un programma che “serve” la cartella come se fosse un sito su internet, ma solo sul tuo PC. L’indirizzo diventa `http://localhost:8000` e il browser permette alla pagina di caricare i file `.md`. I passi sono sotto.

### Opzione 1: Python

1. Apri il **terminale** (o PowerShell) sul PC.
2. Vai nella cartella **Mondi** (quella dove si trova `index.html`).  
   Esempio: `cd "C:\Users\TUO_UTENTE\Documents\...\Dizionario SQL\Mondi"` (sostituisci con il percorso reale della tua cartella Mondi).
3. Esegui uno di questi comandi (serve Python installato):
   ```bash
   python -m http.server 8000
   ```
   Su Windows, se `python` non viene trovato, prova:
   ```bash
   py -m http.server 8000
   ```
4. Se non dà errori, nel browser apri: **http://localhost:8000**  
   Dovresti vedere la pagina del Dizionario SQL. Per fermare il server: `Ctrl+C` nel terminale.

### Opzione 2: Node.js (npx)

```bash
npx serve Mondi -p 8000
```

Poi apri: **http://localhost:8000**

### Opzione 3: VS Code / Cursor

Estensione **Live Server**: tasto destro su `index.html` → "Open with Live Server".

---

Dopo aver avviato il server, usa il menu a sinistra per scegliere un mondo (00 TRONCO, 01 Stringhe, …). Il contenuto del file `.md` corrispondente viene caricato e mostrato con esempi SQL evidenziati.

---

## Perché succede così? (per spiegarlo ad altri)

### 1. Perché il browser blocca se apri index.html con doppio clic

Quando apri un file HTML dal disco, l’indirizzo è **`file:///C:/.../index.html`**. In questo contesto il browser applica una regola di sicurezza chiamata **same-origin policy**: una pagina non può leggere altri file sul disco tramite JavaScript (es. `fetch("00_TRONCO.md")`).  
Se lo permettesse, un sito malevolo potrebbe, in teoria, provare a leggere file sul tuo PC. Quindi il browser **blocca** quelle richieste e la nostra pagina non riesce a caricare i `.md`.

Se invece la pagina viene servita da un **server locale** (es. `http://localhost:8000`), l’origine è considerata “normale” (localhost) e il browser **consente** alle richieste verso lo stesso host (localhost). Ecco perché con un server locale tutto funziona.

**In sintesi:** `file://` = “pagina aperta da file” → il browser blocca il caricamento di altri file. `http://localhost:8000` = “pagina servita da un server” → il browser permette di caricare i file che il server espone.

---

### 2. Perché in PowerShell il comando con `&&` dà errore

In molti tutorial si vede:

```bash
cd "cartella" && python -m http.server 8000
```

**`&&`** significa: “esegui il secondo comando solo se il primo è andato a buon fine”. Funziona in **Bash** (Linux/Mac) e in **Cmd** (Windows) dalle versioni recenti, ma in **PowerShell** (la shell predefinita in Windows) **`&&` non è un operatore valido** in tutte le versioni. Per questo compare un errore tipo: *“Il token '&&' non è un separatore di istruzioni valido”*.

**Cosa usare in PowerShell:** separare i comandi con **`;`** (punto e virgola), oppure eseguirli uno per volta:

```powershell
Set-Location "C:\...\Mondi"; py -m http.server 8000
```

---

### 3. Perché “python” non viene trovato ma “py” sì (Windows)

Su Windows, dopo l’installazione di Python può capitare che:

- il comando **`python`** non sia nel **PATH** (la lista di cartelle dove il sistema cerca i programmi), quindi il terminale risponde *“Python non è stato trovato”*;
- sia invece disponibile il comando **`py`** (**Python Launcher for Windows**), che di solito viene aggiunto al PATH durante l’installazione e che a sua volta avvia Python.

Quindi: **`python -m http.server 8000`** fallisce (“comando non trovato”), mentre **`py -m http.server 8000`** funziona perché `py` è il launcher ufficiale su Windows e trova l’interprete Python installato.

**In sintesi:** su Windows, se `python` non viene riconosciuto, usare **`py`** al suo posto per avviare Python dal terminale.
