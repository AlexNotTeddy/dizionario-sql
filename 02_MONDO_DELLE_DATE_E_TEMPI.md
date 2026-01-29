```markdown

# MONDO DELLE DATE & TEMPI — Dizionario SQL

[INTRODUZIONE]  
Questo mondo contiene tutte le funzioni SQL relative a creazione, parsing, estrazione, manipolazione e conversione di date, orari e timestamp. Strutturato in toggle annidati e compatibile con GitHub, Obsidian, VS Code, Notion.

```

<!-- related: 01|Stringhe, 03|Numeri, 04|Aggregazioni, 11|Performance -->

<details>
<summary>🔹 Creazione e parsing</summary>

<!-- DATE(), DATETIME(), TIMESTAMP() -->

<details>
<summary>🔸 DATE(), DATETIME(), TIMESTAMP()</summary>

```sql
-- Creazione di una semplice data
SELECT DATE('2024-05-10');

-- Creazione di un datetime (MySQL / PostgreSQL)
SELECT DATETIME('2024-05-10 14:30:00');

-- Creazione di un timestamp system-dependent
SELECT TIMESTAMP '2024-05-10 14:30:00';
```

Spiegazione: Queste funzioni creano valori di tipo data, datetime e timestamp in modo esplicito. Servono quando devi costruire date di riferimento, filtri temporali o funzioni basate su date fisse.

Link mondi: MONDO DELLE STRINGHE (per concatenare date), MONDO DELLE FUNZIONI NUMERICHE.

Note opzionali: TIMESTAMP come literal è più portabile rispetto alla funzione TIMESTAMP() che cambia significato tra DB.

</details>

<!-- STR_TO_DATE -->

<details>
<summary>🔸 STR_TO_DATE() (MySQL)</summary>

```sql
-- Parse di una stringa in data
SELECT STR_TO_DATE('10-05-2024', '%d-%m-%Y');

-- Parse datetime con orario
SELECT STR_TO_DATE('2024*05*10 14#30#00', '%Y*%m*%d %H#%i#%s');

-- Conversione dentro una query reale
SELECT STR_TO_DATE(order_date_str, '%Y/%m/%d') AS parsed
FROM orders;
```

Spiegazione: Converte una stringa in un valore date/datetime usando formati personalizzati. È il modo più flessibile per trattare input non formattati correttamente.

Link mondi: MONDO DELLE STRINGHE, MONDO DEL CLEANING.

Note opzionali: Solo MySQL. PostgreSQL usa TO_DATE / TO_TIMESTAMP.

</details>

<!-- TO_DATE / TO_TIMESTAMP -->

<details>
<summary>🔸 TO_DATE(), TO_TIMESTAMP() (PostgreSQL/Oracle)</summary>

```sql
-- Parse stringa → date
SELECT TO_DATE('2024-05-10', 'YYYY-MM-DD');

-- Parse con formato non standard
SELECT TO_DATE('10.05.2024', 'DD.MM.YYYY');

-- Parse datetime completo
SELECT TO_TIMESTAMP('2024-05-10 14:30:00', 'YYYY-MM-DD HH24:MI:SS');
```

Spiegazione: Versione PostgreSQL/Oracle del parsing delle stringhe in date e timestamp. Estremamente potente per import da CSV e cleaning.

Link mondi: MONDO DEL STORAGE CSV, MONDO DELLE STRINGHE.

Note opzionali: In Oracle è molto sensibile ai formati NLS.

</details>

</details>

---

<details>
<summary>🔹 Estrazione</summary>

<!-- YEAR etc -->

<details>
<summary>🔸 YEAR(), MONTH(), DAY(), HOUR(), MINUTE(), SECOND()</summary>

```sql
SELECT 
  YEAR(order_date) AS y,
  MONTH(order_date) AS m,
  DAY(order_date) AS d
FROM sales;

-- Estrazione oraria
SELECT HOUR(created_at), MINUTE(created_at)
FROM logs;

-- Filtrare ordini del Q1 usando MONTH()
SELECT *
FROM sales
WHERE MONTH(order_date) BETWEEN 1 AND 3;
```

Spiegazione: Estraggono componenti specifiche da una data o datetime. Utili per raggruppamenti, filtri e analisi stagionali.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: PostgreSQL preferisce EXTRACT() rispetto alle funzioni YEAR(), ecc.

</details>

<!-- WEEK / QUARTER / DOW -->

<details>
<summary>🔸 WEEK(), QUARTER(), DAYOFWEEK(), DAYOFYEAR()</summary>

```sql
-- Numero settimana
SELECT WEEK(order_date) FROM sales;

-- Numero trimestre
SELECT QUARTER(order_date) FROM sales;

-- Giorno della settimana (1=Sunday MySQL)
SELECT DAYOFWEEK(order_date);

-- Giorno dell'anno
SELECT DAYOFYEAR(order_date);
```

Spiegazione: Funzioni rapide per ottenere misure temporali aggregate. Permettono analisi basate su stagionalità, cicli settimanali, trimestri.

Link mondi: MONDO DELLE BUSINESS METRICS (Q1/Q2/Q3/Q4).

Note opzionali: DAYOFWEEK è diverso da EXTRACT(DOW).

</details>

<!-- EXTRACT -->

<details>
<summary>🔸 EXTRACT(YEAR FROM …), EXTRACT(MONTH FROM …)</summary>

```sql
SELECT EXTRACT(YEAR FROM order_date) AS y
FROM sales;

SELECT EXTRACT(MONTH FROM created_at)
FROM logs;

-- Esempio multi-uso
SELECT 
  EXTRACT(DOW FROM created_at),
  EXTRACT(ISODOW FROM created_at)
FROM logs;
```

Spiegazione: Funzione standard SQL. Molto più portabile tra DB rispetto a YEAR(), MONTH().

Link mondi: MONDO STANDARD SQL.

Note opzionali: ISODOW in PostgreSQL: 1=Monday.

</details>

</details>

---

<details>
<summary>🔹 Manipolazione</summary>

<!-- DATE_ADD, SUB -->

<details>
<summary>🔸 DATE_ADD(), DATE_SUB()</summary>

```sql
-- Aggiungere 7 giorni
SELECT DATE_ADD('2024-05-10', INTERVAL 7 DAY);

-- Sottrarre 3 mesi
SELECT DATE_SUB('2024-05-10', INTERVAL 3 MONTH);

-- Applicazione su colonne
SELECT DATE_ADD(order_date, INTERVAL 1 YEAR)
FROM sales;
```

Spiegazione: Aggiungono o sottraggono intervalli temporali. Sono lo strumento di base per calcoli di scadenze, retention, forecasting semplice.

Link mondi: MONDO DELLE FUNZIONI NUMERICHE (per intervalli derivati).

Note opzionali: MySQL/MariaDB only.

</details>

<!-- ADDDATE / SUBDATE -->

<details>
<summary>🔸 ADDDATE(), SUBDATE()</summary>

```sql
SELECT ADDDATE('2024-05-10', 5);   -- +5 giorni
SELECT SUBDATE('2024-05-10', 10);  -- -10 giorni

-- Usabili anche con INTERVAL
SELECT ADDDATE('2024-05-10', INTERVAL 1 WEEK);
```

Spiegazione: Versione abbreviata di DATE_ADD e DATE_SUB, comoda per operazioni rapide con giorni.

Link mondi: MONDO SHORTCUT SQL.

Note opzionali: Solo MySQL.

</details>

<!-- TIMESTAMPADD / DIFF -->

<details>
<summary>🔸 TIMESTAMPADD(), TIMESTAMPDIFF()</summary>

```sql
-- Aggiungere minuti
SELECT TIMESTAMPADD(MINUTE, 30, '2024-05-10 14:00:00');

-- Differenza in giorni
SELECT TIMESTAMPDIFF(DAY, '2024-05-01', '2024-05-10');

-- Differenza in minuti (logs)
SELECT TIMESTAMPDIFF(MINUTE, start_time, end_time)
FROM sessions;
```

Spiegazione: Funzioni per manipolare e calcolare differenze temporali in MySQL. Indispensabili per metriche di durata.

Link mondi: MONDO DELLE PERFORMANCE (sessioni, log, latenza).

Note opzionali: TIMESTAMPADD è più leggibile di DATE_ADD per intervalli complessi.

</details>

<!-- INTERVAL literal -->

<details>
<summary>🔸 INTERVAL n DAY / HOUR / MINUTE</summary>

```sql
SELECT '2024-05-10' + INTERVAL 10 DAY;

SELECT created_at - INTERVAL 2 HOUR
FROM logs;

SELECT order_date + INTERVAL 1 MONTH;
```

Spiegazione: Il literal INTERVAL permette calcoli immediati, molto leggibili e portabili.

Link mondi: MONDO STANDARD SQL.

Note opzionali: Il supporto è molto ampio in tutti i DB, con differenze minori di sintassi.

</details>

</details>

---

<details>
<summary>🔹 Conversioni e timestamp</summary>

<!-- UNIX_TIMESTAMP / FROM_UNIXTIME -->

<details>
<summary>🔸 UNIX_TIMESTAMP(), FROM_UNIXTIME()</summary>

```sql
-- Ora → unix epoch
SELECT UNIX_TIMESTAMP();

-- Convertire unix epoch → datetime
SELECT FROM_UNIXTIME(1715352000);

-- Convertire colonna unix
SELECT FROM_UNIXTIME(unix_ts)
FROM events;
```

Spiegazione: Convertono da/verso l’epoch Unix (secondi dal 1970). Molto utili in analytics, pipeline ETL e API raw.

Link mondi: MONDO DELLE PIPELINE.

Note opzionali: Disponibili principalmente in MySQL/MariaDB.

</details>

<!-- CURRENT_DATE, NOW -->

<details>
<summary>🔸 CURRENT_DATE(), CURRENT_TIMESTAMP(), NOW()</summary>

```sql
SELECT CURRENT_DATE();        -- Solo la data
SELECT NOW();                 -- Data + ora
SELECT CURRENT_TIMESTAMP();   -- Equivalente a NOW() in molti DB
```

Spiegazione: Forniscono la data/ora corrente del DB. Ottime per timestamp di import, snapshot e filtri rolling.

Link mondi: MONDO DELLE QUERY DINAMICHE (rolling window).

Note opzionali: SQL Server usa GETDATE().

</details>

<!-- SYSDATE / GETDATE -->

<details>
<summary>🔸 SYSDATE(), GETDATE() (SQL Server)</summary>

```sql
SELECT GETDATE();     -- SQL Server

SELECT SYSDATE FROM dual;  -- Oracle
```

Spiegazione: Versioni DB-specific della data/ora corrente.

Link mondi: MONDO COMPATIBILITÀ DB.

Note opzionali: SYSDATE in Oracle valuta l’orologio del sistema, non della sessione.

</details>

<!-- AGE -->

<details>
<summary>🔸 AGE() (PostgreSQL)</summary>

```sql
-- Età di un evento
SELECT AGE('2024-05-10', '2020-05-10');

-- Età rispetto a NOW()
SELECT AGE(NOW(), birth_date)
FROM users;

-- Formattazione anni/mesi/giorni
SELECT AGE(birth_date)
FROM users;
```

Spiegazione: Restituisce un intervallo dettagliato tra due timestamp. Perfetto per calcoli come età utenti, durata contratti, gap temporali complessi.

Link mondi: MONDO DEGLI INTERVALLI.

Note opzionali: Solo PostgreSQL.

</details>

</details>
