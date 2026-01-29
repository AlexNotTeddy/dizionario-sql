```markdown

# MONDO DI UTILITÀ VARIE — Dizionario SQL

[INTRODUZIONE]  
Il mondo di utilità varie raccoglie funzioni e keyword SQL che supportano operazioni di conversione, gestione dei valori null, informazioni sul database e sessione, e altre funzionalità ausiliarie. Queste sono utili per garantire compatibilità, coerenza dei dati e interrogazioni più intelligenti.

```

<!-- related: 01|Stringhe, 02|Date e tempi, 09|DML, 10|Permissions e infra -->

<details>
<summary>🔸 CAST()</summary>

```sql
-- Esempio 1: Convertire stringa in intero
SELECT CAST('123' AS INT);

-- Esempio 2: Convertire numero in stringa
SELECT CAST(456 AS VARCHAR(10));

-- Esempio 3: Utilizzo in calcoli
SELECT CAST(prezzo AS DECIMAL(10,2)) * 1.2 AS prezzo_finale
FROM prodotti;
```

Spiegazione: CAST() converte un valore da un tipo di dato a un altro. Utile per garantire compatibilità nei calcoli o nelle condizioni di join.

Link mondi: MONDO DEL CONTROLLO DATI (DML), MONDO DELLE STRINGHE

Note opzionali: Sintassi supportata in tutti i principali DB; alcune differenze in precisione numerica e lunghezza stringa.

</details>

<details>
<summary>🔸 CONVERT()</summary>

```sql
-- Esempio 1: Convertire data in stringa
SELECT CONVERT(VARCHAR, GETDATE(), 23);

-- Esempio 2: Convertire numero in stringa
SELECT CONVERT(VARCHAR(10), 789);

-- Esempio 3: Convertire stringa in decimale
SELECT CONVERT(DECIMAL(10,2), '123.45');
```

Spiegazione: CONVERT() è simile a CAST() ma con opzioni aggiuntive, come formati per le date. Utilizzato principalmente in SQL Server.

Link mondi: MONDO DEL CONTROLLO DATI (DML), MONDO DELLE DATE & TEMPI

Note opzionali: Sintassi specifica per SQL Server; MySQL e PostgreSQL usano CAST().

</details>

<details>
<summary>🔸 COALESCE()</summary>

```sql
-- Esempio 1: Sostituire NULL con valore di default
SELECT COALESCE(email, 'non_disponibile@example.com') FROM clienti;

-- Esempio 2: Scegliere primo valore non null tra più colonne
SELECT COALESCE(tel1, tel2, tel3, 'nessun_telefono') FROM contatti;

-- Esempio 3: Utilizzo in calcoli
SELECT prezzo * COALESCE(sconto, 1) AS prezzo_finale FROM ordini;
```

Spiegazione: COALESCE() restituisce il primo valore non NULL tra gli argomenti. Utile per evitare errori in calcoli o concatenazioni.

Link mondi: MONDO DEL CONTROLLO DATI (DML)

Note opzionali: Supportata da tutti i principali DB; preferibile a IFNULL() o ISNULL() per compatibilità SQL standard.

</details>

<details>
<summary>🔸 NULLIF()</summary>

```sql
-- Esempio 1: Restituisce NULL se i valori sono uguali
SELECT NULLIF(prezzo, 0) FROM ordini;

-- Esempio 2: Evitare divisione per zero
SELECT totale / NULLIF(qta,0) FROM ordini;

-- Esempio 3: Combinazione con COALESCE
SELECT COALESCE(NULLIF(sconto,0),1) FROM ordini;
```

Spiegazione: NULLIF() restituisce NULL se i due valori sono uguali, altrimenti il primo valore. Utile per evitare errori come divisione per zero.

Link mondi: MONDO DEL CONTROLLO DATI (DML)

Note opzionali: Supportata dalla maggior parte dei DB; spesso combinata con COALESCE per valori di default.

</details>

<details>
<summary>🔸 ISNULL()</summary>

```sql
-- Esempio 1: Sostituire NULL con valore di default (SQL Server)
SELECT ISNULL(email,'non_disponibile@example.com') FROM clienti;

-- Esempio 2: Utilizzo in calcoli
SELECT prezzo * ISNULL(sconto,1) AS prezzo_finale FROM ordini;
```

Spiegazione: ISNULL() verifica se un valore è NULL e lo sostituisce con un valore specificato. Simile a COALESCE(), ma accetta solo due argomenti.

Link mondi: MONDO DEL CONTROLLO DATI (DML)

Note opzionali: Funzione tipica di SQL Server; MySQL usa IFNULL(), PostgreSQL preferisce COALESCE().

</details>

<details>
<summary>🔸 IFNULL()</summary>

```sql
-- Esempio 1: Sostituire NULL con valore di default (MySQL)
SELECT IFNULL(email,'non_disponibile@example.com') FROM clienti;

-- Esempio 2: Calcolo con valore di default
SELECT prezzo * IFNULL(sconto,1) AS prezzo_finale FROM ordini;
```

Spiegazione: IFNULL() è l’equivalente MySQL di ISNULL(). Restituisce il secondo argomento se il primo è NULL.

Link mondi: MONDO DEL CONTROLLO DATI (DML)

Note opzionali: Specifica di MySQL; preferire COALESCE() per portabilità.

</details>

<details>
<summary>🔸 SESSION_USER()</summary>

```sql
-- Esempio 1: Restituisce l’utente della sessione corrente
SELECT SESSION_USER;

-- Esempio 2: Uso in auditing
INSERT INTO log_utenti (utente, azione) VALUES (SESSION_USER,'login');

-- Esempio 3: Confronto con CURRENT_USER
SELECT CASE WHEN SESSION_USER = CURRENT_USER THEN 'ok' ELSE 'diverso' END;
```

Spiegazione: SESSION_USER restituisce l’utente della sessione SQL corrente, utile per auditing e controlli di sicurezza.

Link mondi: MONDO DELLE SICUREZZE / UTENTI

Note opzionali: Differenze tra SESSION_USER e CURRENT_USER in alcuni DB; sempre testare in ambiente target.

</details>

<details>
<summary>🔸 CURRENT_USER()</summary>

```sql
-- Esempio 1: Restituisce l’utente con cui si esegue il comando
SELECT CURRENT_USER;

-- Esempio 2: Uso in auditing
INSERT INTO log_utenti (utente, azione) VALUES (CURRENT_USER,'modifica');

-- Esempio 3: Confronto con SESSION_USER
SELECT CASE WHEN CURRENT_USER = SESSION_USER THEN 'ok' ELSE 'diverso' END;
```

Spiegazione: CURRENT_USER restituisce l’utente effettivo usato per il controllo dei privilegi, utile per auditing e sicurezza.

Link mondi: MONDO DELLE SICUREZZE / UTENTI

Note opzionali: In alcuni DB SESSION_USER e CURRENT_USER possono differire, ad esempio con ruoli impersonati.

</details>

<details>
<summary>🔸 DATABASE()</summary>

```sql
-- Esempio 1: Restituisce il database corrente
SELECT DATABASE();

-- Esempio 2: Uso in script dinamici
SELECT CONCAT('Sei nel DB: ', DATABASE());

-- Esempio 3: Verifica prima di DROP TABLE
SELECT CASE WHEN DATABASE() = 'produzione' THEN 'attenzione!' ELSE 'ok' END;
```

Spiegazione: DATABASE() restituisce il nome del database corrente. Utile per script dinamici e controlli di sicurezza.

Link mondi: MONDO DELLE AMMINISTRAZIONI DB

Note opzionali: Funzione tipica MySQL; in SQL Server usare DB_NAME().

</details>

<details>
<summary>🔸 SCHEMA()</summary>

```sql
-- Esempio 1: Restituisce lo schema corrente
SELECT SCHEMA();

-- Esempio 2: Uso in query dinamiche
SELECT CONCAT('Schema corrente: ', SCHEMA());

-- Esempio 3: Controllo accesso tabelle
SELECT CASE WHEN SCHEMA() = 'dbo' THEN 'ok' ELSE 'verifica' END;
```

Spiegazione: SCHEMA() restituisce lo schema corrente del database. Utile per distinguere tra spazi di nomi diversi nelle tabelle.

Link mondi: MONDO DELLE AMMINISTRAZIONI DB

Note opzionali: Sintassi variabile tra DBMS; SQL Server usa SCHEMA_NAME().

</details>

<details>
<summary>🔸 VERSION()</summary>

```sql
-- Esempio 1: Restituisce la versione del DB
SELECT VERSION();

-- Esempio 2: Verifica compatibilità
SELECT CASE WHEN VERSION() LIKE '8.%' THEN 'ok' ELSE 'aggiornare' END;

-- Esempio 3: Uso in log
INSERT INTO log_sistema (info) VALUES (VERSION());
```

Spiegazione: VERSION() restituisce la versione del DBMS in uso. Utile per script compatibili e debugging.

Link mondi: MONDO DELLE AMMINISTRAZIONI DB

Note opzionali: Sintassi varia: MySQL usa VERSION(), SQL Server usa @@VERSION.

</details>

