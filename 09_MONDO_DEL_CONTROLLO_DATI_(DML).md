```markdown

# MONDO DEL CONTROLLO DATI (DML) — Dizionario SQL

[INTRODUZIONE]  
Il mondo DML (Data Manipulation Language) riguarda tutte le operazioni che consentono di **manipolare i dati presenti nelle tabelle** di un database. Qui troverai le principali keyword per inserire, aggiornare, cancellare e gestire dati in modo efficiente, con esempi concreti e note pratiche.

```

<!-- related: 06|Subquery e logica, 08|DDL, 15|Utilità varie -->

<details>
<summary>🔸 INSERT INTO … VALUES / SELECT</summary>

```sql
-- Esempio 1: Inserimento singolo record
INSERT INTO clienti (nome, cognome, email) 
VALUES ('Mario', 'Rossi', 'mario.rossi@example.com');

-- Esempio 2: Inserimento multiplo
INSERT INTO clienti (nome, cognome, email) 
VALUES 
  ('Luca', 'Bianchi', 'luca.bianchi@example.com'),
  ('Anna', 'Verdi', 'anna.verdi@example.com');

-- Esempio 3: Inserimento da SELECT
INSERT INTO clienti_attivi (id, nome, email)
SELECT id, nome, email
FROM clienti
WHERE stato = 'attivo';
```

Spiegazione: INSERT INTO permette di aggiungere nuovi record a una tabella. Può inserire singoli valori, più righe in batch, o derivare i dati da una query SELECT esistente.

Link mondi: MONDO DELLE SUBQUERY & LOGICA COMPLESSA (per INSERT da SELECT)

Note opzionali: Alcuni DB supportano `INSERT ALL` o `INSERT IGNORE`; attenzione ai vincoli di chiave primaria e alle regole di integrità referenziale.

</details>

<details>
<summary>🔸 UPDATE … SET … WHERE</summary>

```sql
-- Esempio 1: Aggiornamento singolo record
UPDATE clienti
SET email = 'm.rossi@example.com'
WHERE id = 1;

-- Esempio 2: Aggiornamento multiplo
UPDATE clienti
SET stato = 'attivo'
WHERE ultimo_accesso > '2025-01-01';

-- Esempio 3: Aggiornamento combinato con subquery
UPDATE clienti
SET status = 'VIP'
WHERE id IN (
  SELECT cliente_id 
  FROM ordini
  GROUP BY cliente_id
  HAVING COUNT(*) > 10
);
```

Spiegazione: UPDATE modifica i dati esistenti in una tabella. È fondamentale usare la clausola WHERE per limitare l’aggiornamento ai record desiderati, evitando modifiche globali indesiderate.

Link mondi: MONDO DELLE SUBQUERY & LOGICA COMPLESSA (per condizioni complesse)

Note opzionali: Alcuni DB supportano `UPDATE ... FROM` per join diretti; fare sempre backup prima di grandi aggiornamenti.

</details>

<details>
<summary>🔸 DELETE FROM … WHERE</summary>

```sql
-- Esempio 1: Cancellazione singolo record
DELETE FROM clienti
WHERE id = 1;

-- Esempio 2: Cancellazione multipla
DELETE FROM clienti
WHERE stato = 'inattivo';

-- Esempio 3: Cancellazione basata su subquery
DELETE FROM ordini
WHERE cliente_id IN (
  SELECT id
  FROM clienti
  WHERE stato = 'inattivo'
);
```

Spiegazione: DELETE rimuove record da una tabella. La clausola WHERE è essenziale per evitare la cancellazione totale della tabella.

Link mondi: MONDO DELLE SUBQUERY & LOGICA COMPLESSA

Note opzionali: Alcuni DB supportano `TRUNCATE` come alternativa più veloce quando si vogliono eliminare tutti i dati.

</details>

<details>
<summary>🔸 MERGE / UPSERT</summary>

```sql
-- Esempio 1: MERGE semplice (SQL Server / Oracle)
MERGE INTO clienti AS target
USING nuovi_clienti AS source
ON target.id = source.id
WHEN MATCHED THEN
  UPDATE SET target.email = source.email
WHEN NOT MATCHED THEN
  INSERT (id, nome, email)
  VALUES (source.id, source.nome, source.email);

-- Esempio 2: MERGE con condizioni multiple
MERGE INTO inventario AS i
USING forniture AS f
ON i.prodotto_id = f.prodotto_id
WHEN MATCHED AND f.quantita > 0 THEN
  UPDATE SET i.scorta = i.scorta + f.quantita
WHEN NOT MATCHED THEN
  INSERT (prodotto_id, scorta)
  VALUES (f.prodotto_id, f.quantita);
```

Spiegazione: MERGE o UPSERT combina inserimento e aggiornamento in un’unica istruzione. Utile per sincronizzare tabelle o evitare duplicati.

Link mondi: MONDO DEL CONTROLLO DATI (DML)

Note opzionali: La sintassi varia tra DBMS; PostgreSQL usa `INSERT ... ON CONFLICT`, MySQL `INSERT ... ON DUPLICATE KEY UPDATE`.

</details>

<details>
<summary>🔸 REPLACE INTO</summary>

```sql
-- Esempio 1: MySQL REPLACE
REPLACE INTO clienti (id, nome, email)
VALUES (1, 'Mario', 'm.rossi@example.com');

-- Esempio 2: REPLACE che inserisce nuovo record
REPLACE INTO clienti (id, nome, email)
VALUES (10, 'Giulia', 'giulia@example.com');
```

Spiegazione: REPLACE INTO cancella il record esistente con la stessa chiave primaria e inserisce quello nuovo. Simile a MERGE ma più drastico perché elimina prima di inserire.

Link mondi: MONDO DEL CONTROLLO DATI (DML)

Note opzionali: Disponibile principalmente in MySQL; attenzione agli effetti collaterali su trigger e relazioni referenziali.

</details>

<details>
<summary>🔸 TRUNCATE TABLE</summary>

```sql
-- Esempio 1: Pulizia completa della tabella
TRUNCATE TABLE clienti;

-- Esempio 2: Truncate con reset dell'identità (SQL Server)
TRUNCATE TABLE ordini RESTART IDENTITY;
```

Spiegazione: TRUNCATE rimuove **tutti i record** di una tabella in modo rapido, senza generare log di cancellazione per ogni riga.

Link mondi: MONDO DEL CONTROLLO DATI (DML)

Note opzionali: Non può essere usato se ci sono vincoli di chiave esterna attivi; più veloce di DELETE senza WHERE.

</details>
