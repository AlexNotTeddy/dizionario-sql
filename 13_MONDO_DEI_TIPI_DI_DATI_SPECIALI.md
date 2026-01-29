```markdown

# MONDO DEI TIPI DI DATI SPECIALI — Dizionario SQL

[INTRODUZIONE]  
Questo mondo contiene tutte le keyword e funzioni SQL relative ai tipi di dati speciali come JSON, ARRAY, XML, BOOLEAN e UUID. Include creazione, estrazione, aggregazione e manipolazioni specifiche per questi tipi di dati. Strutturato in toggle annidati compatibile con GitHub, Obsidian, VS Code e Notion.

```

<!-- related: 01|Stringhe, 04|Aggregazioni, 09|DML, 11|Performance -->

<details>
<summary>🔹 JSON</summary>

<details>
<summary>🔸 JSON</summary>

```sql
-- Creazione di una colonna JSON
CREATE TABLE orders (
    id INT,
    data JSON
);
```

Spiegazione: JSON permette di memorizzare dati semi-strutturati in colonne. Utile quando il modello dati è flessibile o variabile.

Link mondi: MONDO DELLE STRINGHE (per manipolazioni testuali).

Note opzionali: Supportato nativamente in MySQL ≥ 5.7 e PostgreSQL (JSONB).

</details>

<details>
<summary>🔸 JSON_EXTRACT()</summary>

```sql
-- Estrazione di un campo JSON (MySQL / PostgreSQL JSONB)
SELECT JSON_EXTRACT(data, '$.customer.name') AS customer_name
FROM orders;
```

Spiegazione: JSON_EXTRACT legge valori specifici da un oggetto JSON usando path. Essenziale per filtri o estrazioni puntuali.

Link mondi: MONDO DELLE STRINGHE (per concatenazioni o manipolazioni).

Note opzionali: PostgreSQL usa -> o ->> per navigazione JSONB.

</details>

<details>
<summary>🔸 JSON_ARRAYAGG()</summary>

```sql
-- Aggregazione JSON
SELECT JSON_ARRAYAGG(data) AS all_orders
FROM orders;
```

Spiegazione: JSON_ARRAYAGG aggrega più righe in un array JSON. Utile per creare risultati annidati o report.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: Sintassi leggermente diversa tra MySQL e PostgreSQL (JSON_AGG).

</details>

</details> <!-- fine JSON -->

---

<details>
<summary>🔹 ARRAY</summary>

<details>
<summary>🔸 ARRAY</summary>

```sql
-- Creazione di un array (PostgreSQL)
SELECT ARRAY[1,2,3,4] AS numbers;
```

Spiegazione: ARRAY memorizza insiemi di valori all’interno di una singola colonna. Utile per dati multipli correlati.

Link mondi: MONDO DELLE AGGREGAZIONI (per aggregazioni).

Note opzionali: ARRAY nativo in PostgreSQL e Oracle; workaround richiesto in altri DB.

</details>

<details>
<summary>🔸 ARRAY_AGG()</summary>

```sql
-- Aggregazione valori in array
SELECT ARRAY_AGG(customer_id) AS customers
FROM orders
GROUP BY order_date;
```

Spiegazione: ARRAY_AGG aggrega valori di una colonna in un array durante query con GROUP BY.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: Compatibile PostgreSQL e Oracle; MySQL utilizza JSON_ARRAYAGG come alternativa.

</details>

</details> <!-- fine ARRAY -->

---

<details>
<summary>🔹 XML</summary>

<details>
<summary>🔸 XMLTYPE</summary>

```sql
-- Creazione colonna XMLTYPE (Oracle)
CREATE TABLE orders_xml (
    id NUMBER,
    data XMLTYPE
);
```

Spiegazione: XMLTYPE memorizza dati XML in modo nativo. Permette query strutturate su contenuti XML complessi.

Link mondi: MONDO DELLE STRINGHE (per manipolazioni di tag).

Note opzionali: Funzione principalmente disponibile in Oracle.

</details>

<details>
<summary>🔸 XMLTABLE</summary>

```sql
-- Estrazione dati XML con XMLTABLE
SELECT x.customer_id, x.total
FROM orders_xml o,
     XMLTABLE('/order'
       PASSING o.data
       COLUMNS customer_id NUMBER PATH 'customer/id',
               total NUMBER PATH 'total') x;
```

Spiegazione: XMLTABLE trasforma dati XML in righe e colonne SQL, consentendo query relazionali su dati semi-strutturati.

Link mondi: MONDO DELLE STRINGHE (per parsing di contenuti XML).

Note opzionali: Sintassi Oracle; altri DB hanno funzioni simili ma non identiche.

</details>

</details> <!-- fine XML -->

---

<details>
<summary>🔹 Booleani e bit</summary>

<details>
<summary>🔸 BOOLEAN</summary>

```sql
-- Creazione colonna BOOLEAN
CREATE TABLE users (
    id INT,
    is_active BOOLEAN
);
```

Spiegazione: BOOLEAN memorizza TRUE/FALSE. Utile per flag o condizioni logiche.

Link mondi: MONDO TRONCO → WHERE.

Note opzionali: PostgreSQL supporta BOOLEAN nativo; MySQL usa TINYINT(1).

</details>

<details>
<summary>🔸 BIT</summary>

```sql
-- Creazione colonna BIT (MySQL)
CREATE TABLE flags (
    id INT,
    flag BIT(1)
);
```

Spiegazione: BIT memorizza valori binari. Utile per flag compressi o rappresentazioni binarie compatte.

Link mondi: MONDO TRONCO → WHERE.

Note opzionali: Differenza tra BIT e BOOLEAN dipende dal DBMS.

</details>

</details> <!-- fine Booleani -->

---

<details>
<summary>🔹 UUID</summary>

<details>
<summary>🔸 UUID()</summary>

```sql
-- Generazione UUID (PostgreSQL)
SELECT UUID_GENERATE_V4() AS uuid;

-- Inserimento in tabella
INSERT INTO orders (id, customer_id, order_uuid)
VALUES (1, 100, UUID_GENERATE_V4());

-- Uso in WHERE per ricerca univoca
SELECT * FROM orders WHERE order_uuid = '550e8400-e29b-41d4-a716-446655440000';
```

Spiegazione: UUID genera identificatori unici universali, utili per chiavi primarie distribuite o sincronizzazioni.

Link mondi: MONDO TRONCO → INSERT, MONDO DELLE PERFORMANCE & OTTIMIZZAZIONE → CREATE INDEX.

Note opzionali: PostgreSQL richiede estensione `uuid-ossp`. Altri DB hanno funzioni native diverse.

</details>

</details> <!-- fine UUID -->
