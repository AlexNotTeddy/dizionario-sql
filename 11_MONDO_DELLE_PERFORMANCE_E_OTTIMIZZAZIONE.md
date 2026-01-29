```markdown

# MONDO DELLE PERFORMANCE & OTTIMIZZAZIONE — Dizionario SQL

[INTRODUZIONE]  
Questo mondo contiene tutte le keyword e tecniche SQL relative all’ottimizzazione delle query e delle performance. Include strumenti per analisi dei piani, creazione di indici, partizionamento, hints e manutenzione dei dati. Strutturato in toggle annidati compatibile con GitHub, Obsidian, VS Code e Notion.

```

<!-- related: 00|TRONCO (fondamenta), 04|Aggregazioni, 08|DDL -->

<details>
<summary>🔹 Analisi e piani di esecuzione</summary>

<details>
<summary>🔸 EXPLAIN / EXPLAIN ANALYZE</summary>

```sql
-- Mostra il piano di esecuzione della query
EXPLAIN SELECT * FROM orders WHERE total_amount > 100;

-- PostgreSQL: mostra piano dettagliato con costi e tempi reali
EXPLAIN ANALYZE SELECT * FROM orders WHERE total_amount > 100;

-- MySQL: piano con informazioni aggiuntive
EXPLAIN FORMAT=JSON SELECT * FROM orders;
```

Spiegazione: Restituisce il piano di esecuzione della query, indicando indici usati, join e costo stimato. EXPLAIN ANALYZE esegue la query e mostra anche tempi reali.

Link mondi: MONDO DELLE PERFORMANCE & OTTIMIZZAZIONE → CREATE INDEX.

Note opzionali: Sintassi varia leggermente tra MySQL, PostgreSQL e SQL Server. Utile per identificare colli di bottiglia.

</details>

</details> <!-- fine Analisi e piani -->

---

<details>
<summary>🔹 Indici e ottimizzazione accesso dati</summary>

<details>
<summary>🔸 CREATE INDEX / DROP INDEX</summary>

```sql
-- Creazione di un indice su una colonna
CREATE INDEX idx_total_amount ON orders(total_amount);

-- Creazione di un indice composto
CREATE INDEX idx_customer_date ON orders(customer_id, order_date);

-- Rimozione di un indice
DROP INDEX idx_total_amount ON orders;
```

Spiegazione: Gli indici accelerano le query su colonne usate in WHERE, JOIN o ORDER BY. DROP INDEX rimuove un indice non più utile.

Link mondi: MONDO TRONCO → WHERE, ORDER BY.

Note opzionali: Attenzione a non creare troppi indici, impattano su INSERT/UPDATE.

</details>

</details> <!-- fine Indici -->

---

<details>
<summary>🔹 Manutenzione e statistica</summary>

<details>
<summary>🔸 ANALYZE TABLE / VACUUM</summary>

```sql
-- MySQL: aggiorna le statistiche della tabella
ANALYZE TABLE orders;

-- PostgreSQL: libera spazio e aggiorna statistiche
VACUUM FULL orders;

-- PostgreSQL: analizza solo statistiche per ottimizzazione del planner
ANALYZE orders;
```

Spiegazione: Mantiene aggiornate le statistiche del DB per aiutare l’optimizer a scegliere piani efficienti. VACUUM libera spazio da tuple morte.

Link mondi: MONDO DELLE PERFORMANCE & OTTIMIZZAZIONE → EXPLAIN.

Note opzionali: PostgreSQL distingue VACUUM da ANALYZE; MySQL combina funzioni in ANALYZE TABLE.

</details>

</details> <!-- fine Manutenzione -->

---

<details>
<summary>🔹 Partizionamento e sharding</summary>

<details>
<summary>🔸 PARTITION BY / SHARDING</summary>

```sql
-- Creazione di una tabella partizionata per range di date (MySQL)
CREATE TABLE orders (
  order_id INT,
  customer_id INT,
  order_date DATE,
  total_amount DECIMAL(10,2)
)
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2023 VALUES LESS THAN (2024),
  PARTITION p2024 VALUES LESS THAN (2025)
);

-- Esempio concettuale di sharding (SQL Server / architettura distribuita)
-- Shard logico su customer_id, ogni shard su DB separato
```

Spiegazione: PARTITION BY divide i dati in partizioni fisiche per ottimizzare query su subset. Sharding distribuisce i dati su più server per scalabilità.

Link mondi: MONDO DELLE PERFORMANCE & OTTIMIZZAZIONE → CREATE INDEX.

Note opzionali: Sintassi varia molto tra DBMS. Importante per grandi volumi di dati.

</details>

</details> <!-- fine Partizionamento -->

---

<details>
<summary>🔹 Hint e suggerimenti all’ottimizzatore</summary>

<details>
<summary>🔸 HINTS (Oracle / SQL Server)</summary>

```sql
-- Oracle: usa indice specifico
SELECT /*+ INDEX(orders idx_total_amount) */ * FROM orders WHERE total_amount > 100;

-- SQL Server: forza loop join
SELECT * FROM orders o JOIN customers c ON o.customer_id = c.customer_id OPTION (LOOP JOIN);
```

Spiegazione: Forza o suggerisce all’optimizer strategie particolari di accesso ai dati, join o ordini di elaborazione.

Link mondi: MONDO DELLE PERFORMANCE & OTTIMIZZAZIONE → EXPLAIN.

Note opzionali: Sintassi dipende dal DBMS; usare solo se EXPLAIN mostra problemi di performance.

</details>

<details>
<summary>🔸 OPTIMIZER_HINTS</summary>

```sql
-- Oracle: preferenza su join o accesso
SELECT /*+ USE_NL(customers orders) */ * FROM customers c JOIN orders o ON c.customer_id = o.customer_id;

-- PostgreSQL: indicazione join type con set enable_* GUC
SET enable_hashjoin = off;
SELECT * FROM orders o JOIN customers c ON o.customer_id = c.customer_id;
```

Spiegazione: Permettono di guidare l’ottimizzatore verso strategie più efficienti quando il piano automatico non è ottimale.

Link mondi: MONDO DELLE PERFORMANCE & OTTIMIZZAZIONE → EXPLAIN, HINTS.

Note opzionali: Uso avanzato, rischioso senza analisi dei piani.

</details>

</details> <!-- fine Hint e suggerimenti -->
