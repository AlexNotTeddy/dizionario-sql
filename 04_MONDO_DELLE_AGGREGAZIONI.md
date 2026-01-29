```markdown

# MONDO DELLE AGGREGAZIONI — Dizionario SQL

[INTRODUZIONE]  
Questo mondo contiene tutte le funzioni SQL utilizzate per aggregare, raggruppare e sintetizzare dati numerici e stringhe. Include funzioni di conteggio, somma, media, min/max, aggregazioni avanzate e funzioni bitwise. Strutturato in toggle annidati e compatibile con GitHub, Obsidian, VS Code e Notion.

```

<!-- related: 00|TRONCO (fondamenta), 01|Stringhe, 03|Numeri, 05|Join e relazioni -->

<details>
<summary>🔹 Conteggio</summary>

<details>
<summary>🔸 COUNT()</summary>

```sql
-- Conteggio totale delle righe
SELECT COUNT(*) FROM orders;

-- Conteggio delle righe con valore non nullo
SELECT COUNT(total_amount) FROM orders;

-- Conteggio delle righe in una condizione specifica
SELECT COUNT(*) FROM orders WHERE status = 'completed';
```

Spiegazione: Restituisce il numero di righe totali o filtrate. Base per tutte le analisi aggregate.

Link mondi: MONDO TRONCO → SELECT, MONDO DELLE AGGREGAZIONI → COUNT(DISTINCT).

Note opzionali: Supportata universalmente. COUNT(colonna) ignora NULL.

</details>

<details>
<summary>🔸 COUNT(DISTINCT)</summary>

```sql
-- Conteggio dei clienti unici
SELECT COUNT(DISTINCT customer_id) FROM orders;

-- Conteggio combinazioni uniche
SELECT COUNT(DISTINCT customer_id, product_id) FROM order_items; -- MySQL/PostgreSQL
```

Spiegazione: Conta solo valori unici della colonna, utile per metriche come utenti attivi o prodotti distinti.

Link mondi: MONDO DELLE STRINGHE (pulizia dati prima di contare).

Note opzionali: Sintassi per più colonne varia tra DB (MySQL/PostgreSQL ok; SQL Server richiede workaround).

</details>

</details> <!-- fine Conteggio -->

---

<details>
<summary>🔹 Funzioni numeriche di aggregazione</summary>

<details>
<summary>🔸 SUM()</summary>

```sql
-- Somma totale degli ordini
SELECT SUM(total_amount) FROM orders;

-- Somma filtrata per cliente
SELECT SUM(total_amount) FROM orders WHERE customer_id = 123;

-- Somma distinta dei valori
SELECT SUM(DISTINCT total_amount) FROM orders;
```

Spiegazione: Calcola la somma dei valori numerici in un gruppo o sull’intera tabella.

Link mondi: MONDO TRONCO → WHERE, GROUP BY.

Note opzionali: SUM ignora valori NULL.

</details>

<details>
<summary>🔸 AVG()</summary>

```sql
-- Media totale degli ordini
SELECT AVG(total_amount) FROM orders;

-- Media filtrata
SELECT AVG(total_amount) FROM orders WHERE status = 'completed';
```

Spiegazione: Restituisce la media dei valori numerici, utile per KPI come prezzo medio o tempo medio.

Link mondi: MONDO TRONCO → WHERE, GROUP BY.

Note opzionali: AVG ignora valori NULL.

</details>

<details>
<summary>🔸 MIN()</summary>

```sql
-- Valore minimo dell'ordine
SELECT MIN(total_amount) FROM orders;

-- Minimo per cliente
SELECT customer_id, MIN(total_amount) FROM orders GROUP BY customer_id;
```

Spiegazione: Trova il valore più piccolo in un gruppo o sull’intera tabella.

Link mondi: MONDO TRONCO → GROUP BY.

Note opzionali: Supportato universalmente.

</details>

<details>
<summary>🔸 MAX()</summary>

```sql
-- Valore massimo dell'ordine
SELECT MAX(total_amount) FROM orders;

-- Massimo per cliente
SELECT customer_id, MAX(total_amount) FROM orders GROUP BY customer_id;
```

Spiegazione: Trova il valore più grande in un gruppo o sull’intera tabella.

Link mondi: MONDO TRONCO → GROUP BY.

Note opzionali: Supportato universalmente.

</details>

</details> <!-- fine Funzioni numeriche di aggregazione -->

---

<details>
<summary>🔹 Statistiche e dispersione</summary>

<details>
<summary>🔸 STDDEV()</summary>

```sql
-- Deviazione standard dei valori
SELECT STDDEV(total_amount) FROM orders;

-- Deviazione standard per cliente
SELECT customer_id, STDDEV(total_amount) FROM orders GROUP BY customer_id;
```

Spiegazione: Misura quanto i valori si discostano dalla media, utile per analisi di variabilità.

Link mondi: MONDO TRONCO → GROUP BY, MONDO DELLE FUNZIONI NUMERICHE.

Note opzionali: Alcuni DB usano STDDEV_POP o STDDEV_SAMP.

</details>

<details>
<summary>🔸 VARIANCE()</summary>

```sql
-- Varianza dei valori
SELECT VARIANCE(total_amount) FROM orders;

-- Varianza per cliente
SELECT customer_id, VARIANCE(total_amount) FROM orders GROUP BY customer_id;
```

Spiegazione: Misura la dispersione dei dati; VARIANCE è la deviazione standard al quadrato.

Link mondi: MONDO DELLE FUNZIONI NUMERICHE.

Note opzionali: Alcuni DB usano VAR_POP o VAR_SAMP.

</details>

</details> <!-- fine Statistiche e dispersione -->

---

<details>
<summary>🔹 Aggregazioni di stringhe</summary>

<details>
<summary>🔸 GROUP_CONCAT()</summary>

```sql
-- Concatenare nomi dei prodotti per cliente
SELECT customer_id, GROUP_CONCAT(product_name ORDER BY product_name SEPARATOR ', ') 
FROM order_items
GROUP BY customer_id;
```

Spiegazione: Aggrega valori stringa concatenandoli in un’unica stringa per gruppo.

Link mondi: MONDO DELLE STRINGHE (manipolazione e concatenazione).

Note opzionali: MySQL; PostgreSQL usa STRING_AGG.

</details>

<details>
<summary>🔸 STRING_AGG()</summary>

```sql
-- Concatenazione stringhe in PostgreSQL
SELECT customer_id, STRING_AGG(product_name, ', ') 
FROM order_items
GROUP BY customer_id;
```

Spiegazione: Funzione equivalente a GROUP_CONCAT in PostgreSQL/SQL Server.

Link mondi: MONDO DELLE STRINGHE → Concatenazione.

Note opzionali: Sintassi PostgreSQL e SQL Server; ordinamento può essere aggiunto con ORDER BY dentro STRING_AGG.

</details>

</details> <!-- fine Aggregazioni di stringhe -->

---

<details>
<summary>🔹 Funzioni bitwise aggregate</summary>

<details>
<summary>🔸 BIT_AND()</summary>

```sql
-- Esempio MySQL: AND bit a bit di una colonna intera
SELECT BIT_AND(flags) FROM user_permissions;
```

Spiegazione: Esegue AND bitwise su tutti i valori del gruppo.

Link mondi: MONDO DELLE FUNZIONI NUMERICHE.

Note opzionali: Supportato in MySQL; SQL Server usa alternative con BITMASK.

</details>

<details>
<summary>🔸 BIT_OR()</summary>

```sql
-- Esempio MySQL: OR bit a bit di una colonna intera
SELECT BIT_OR(flags) FROM user_permissions;
```

Spiegazione: Esegue OR bitwise su tutti i valori del gruppo.

Link mondi: MONDO DELLE FUNZIONI NUMERICHE.

Note opzionali: Supportato in MySQL; SQL Server usa alternative con BITMASK.

</details>

</details> <!-- fine Funzioni bitwise aggregate -->
