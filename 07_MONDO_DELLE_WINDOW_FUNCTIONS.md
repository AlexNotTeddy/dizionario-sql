```markdown

# MONDO DELLE WINDOW FUNCTIONS — Dizionario SQL

[INTRODUZIONE]  
Questo mondo contiene tutte le funzioni SQL relative alle window functions, utilizzate per calcoli analitici, ranking, aggregazioni e comparazioni tra righe di una stessa partizione. Strutturato in toggle annidati e compatibile con GitHub, Obsidian, VS Code e Notion.

```

<!-- related: 00|TRONCO (fondamenta), 04|Aggregazioni -->

<details>
<summary>🔹 Funzioni di ranking</summary>

<details>
<summary>🔸 ROW_NUMBER()</summary>

```sql
-- Assegna un numero progressivo alle righe ordinate per total_amount
SELECT order_id, customer_id, total_amount,
       ROW_NUMBER() OVER (ORDER BY total_amount DESC) AS row_num
FROM orders;

-- Numero progressivo per cliente
SELECT customer_id, order_id,
       ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY total_amount DESC) AS row_num
FROM orders;
```

Spiegazione: Restituisce il numero progressivo della riga all'interno della finestra definita, utile per ordinamenti univoci.

Link mondi: MONDO TRONCO → ORDER BY, MONDO DELLE AGGREGAZIONI.

Note opzionali: Supportata in MySQL 8+, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 RANK()</summary>

```sql
-- Assegna rank ordinando per total_amount
SELECT order_id, total_amount,
       RANK() OVER (ORDER BY total_amount DESC) AS rank_val
FROM orders;
```

Spiegazione: Assegna un rank con eventuali salti in caso di valori uguali.

Link mondi: MONDO TRONCO → ORDER BY, MONDO DELLE AGGREGAZIONI.

Note opzionali: Supportata in MySQL 8+, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 DENSE_RANK()</summary>

```sql
-- Rank senza saltare numeri
SELECT order_id, total_amount,
       DENSE_RANK() OVER (ORDER BY total_amount DESC) AS dense_rank_val
FROM orders;
```

Spiegazione: Simile a RANK(), ma senza saltare numeri per valori uguali.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: Supportata in MySQL 8+, PostgreSQL, SQL Server.

</details>

</details> <!-- fine Funzioni di ranking -->

---

<details>
<summary>🔹 Funzioni di accesso alle righe</summary>

<details>
<summary>🔸 LAG()</summary>

```sql
-- Recupera il total_amount della riga precedente
SELECT order_id, total_amount,
       LAG(total_amount) OVER (ORDER BY order_date) AS prev_amount
FROM orders;
```

Spiegazione: Permette di accedere ai valori di righe precedenti nella finestra, utile per confronti temporali o trend.

Link mondi: MONDO DELLE AGGREGAZIONI, MONDO TRONCO → ORDER BY.

Note opzionali: MySQL 8+, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 LEAD()</summary>

```sql
-- Recupera il total_amount della riga successiva
SELECT order_id, total_amount,
       LEAD(total_amount) OVER (ORDER BY order_date) AS next_amount
FROM orders;
```

Spiegazione: Simile a LAG(), ma accede alla riga successiva.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: MySQL 8+, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 FIRST_VALUE()</summary>

```sql
-- Restituisce il primo valore della finestra
SELECT customer_id, order_id, total_amount,
       FIRST_VALUE(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS first_order
FROM orders;
```

Spiegazione: Restituisce il primo valore della finestra definita, utile per confronti con il primo record del gruppo.

Link mondi: MONDO DELLE AGGREGAZIONI, MONDO TRONCO.

Note opzionali: Supportato in MySQL 8+, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 LAST_VALUE()</summary>

```sql
-- Restituisce l'ultimo valore della finestra
SELECT customer_id, order_id, total_amount,
       LAST_VALUE(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_order
FROM orders;
```

Spiegazione: Restituisce l'ultimo valore della finestra; spesso necessario specificare frame per evitare risultati parziali.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: Frame implicito varia tra DB; MySQL/PostgreSQL richiedono definizione esplicita per LAST_VALUE corretta.

</details>

</details> <!-- fine Funzioni di accesso alle righe -->

---

<details>
<summary>🔹 Funzioni aggregate con OVER()</summary>

<details>
<summary>🔸 SUM() OVER(...)</summary>

```sql
-- Somma cumulativa degli ordini
SELECT order_id, total_amount,
       SUM(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS running_total
FROM orders;
```

Spiegazione: Permette di calcolare somme all’interno di una finestra senza raggruppare le righe.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: MySQL 8+, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 AVG() OVER(...)</summary>

```sql
-- Media cumulativa degli ordini
SELECT order_id, total_amount,
       AVG(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS running_avg
FROM orders;
```

Spiegazione: Media calcolata sulle righe della finestra, utile per trend e analisi progressive.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: Compatibile con MySQL 8+, PostgreSQL, SQL Server.

</details>

</details> <!-- fine Funzioni aggregate con OVER() -->

---

<details>
<summary>🔹 Clausole di finestra</summary>

<details>
<summary>🔸 PARTITION BY</summary>

```sql
-- Partizionare per cliente
SELECT customer_id, order_id, total_amount,
       ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date) AS row_num
FROM orders;
```

Spiegazione: Divide i dati in gruppi (partizioni) per applicare funzioni di finestra separatamente a ciascun gruppo.

Link mondi: MONDO DELLE AGGREGAZIONI → SUM(), AVG(), RANK().

Note opzionali: Obbligatoria quando vuoi isolare calcoli per gruppi logici.

</details>

<details>
<summary>🔸 ORDER BY</summary>

```sql
-- Ordinare i dati nella finestra
SELECT order_id, total_amount,
       ROW_NUMBER() OVER (ORDER BY total_amount DESC) AS row_num
FROM orders;
```

Spiegazione: Determina l’ordine delle righe all’interno della finestra.

Link mondi: MONDO TRONCO → ORDER BY, MONDO DELLE AGGREGAZIONI.

Note opzionali: Spesso usata insieme a PARTITION BY per calcoli per gruppo.

</details>

<details>
<summary>🔸 ROWS BETWEEN</summary>

```sql
-- Somma cumulativa nelle ultime 3 righe
SELECT order_id, total_amount,
       SUM(total_amount) OVER (ORDER BY order_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_sum
FROM orders;
```

Spiegazione: Definisce il frame della finestra, cioè quali righe considerare per il calcolo.

Link mondi: MONDO DELLE AGGREGAZIONI → SUM(), AVG() OVER().

Note opzionali: Necessario per funzioni cumulative o rolling; sintassi precisa varia tra DB.

</details>

</details> <!-- fine Clausole di finestra -->

---

<details>
<summary>🔹 Funzioni percentile e bucket</summary>

<details>
<summary>🔸 NTILE(n)</summary>

```sql
-- Divide i dati in 4 quartili
SELECT order_id, total_amount,
       NTILE(4) OVER (ORDER BY total_amount DESC) AS quartile
FROM orders;
```

Spiegazione: Suddivide le righe ordinate in n bucket numerati, utile per quartili e segmentazioni.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: MySQL 8+, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 CUME_DIST()</summary>

```sql
-- Percentuale cumulativa della riga
SELECT order_id, total_amount,
       CUME_DIST() OVER (ORDER BY total_amount) AS cum_dist
FROM orders;
```

Spiegazione: Restituisce la percentuale di righe con valori minori o uguali, utile per percentili cumulativi.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: PostgreSQL, SQL Server; MySQL 8+.

</details>

<details>
<summary>🔸 PERCENT_RANK()</summary>

```sql
-- Percentuale ranking tra minimo e massimo
SELECT order_id, total_amount,
       PERCENT_RANK() OVER (ORDER BY total_amount) AS percent_rank
FROM orders;
```

Spiegazione: Calcola la posizione relativa della riga tra il minimo e massimo della finestra.

Link mondi: MONDO DELLE AGGREGAZIONI → RANK(), DENSE_RANK().

Note opzionali: PostgreSQL, SQL Server; MySQL 8+.

</details>

</details> <!-- fine Funzioni percentile e bucket -->
