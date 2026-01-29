```markdown

# TRONCO — Dizionario SQL

[INTRODUZIONE]  
Il mondo TRONCO raccoglie gli elementi fondamentali del linguaggio SQL: i blocchi che formano l’ossatura di una query. Qui trovi le keyword principali, ognuna spiegata con esempi concreti, note pratiche e collegamenti ai mondi secondari.  
Puoi usare questo file come “scheletro mentale”: ogni blocco del TRONCO è una fase precisa nel flusso logico con cui un database elabora una SELECT.

```

<!-- related: 01|Stringhe, 02|Date e tempi, 04|Aggregazioni, 05|Join e relazioni, 06|Subquery e logica, 08|DDL, 11|Performance -->

<details>
<summary>🔸 SELECT</summary>

```sql
-- Selezione di colonne specifiche
SELECT title, release_year
FROM movies;

-- Selezione con espressioni calcolate
SELECT title, release_year, release_year - 2000 AS age
FROM movies;

-- Uso di funzioni con alias
SELECT UPPER(title) AS title_upper, LENGTH(title) AS len_title
FROM movies;
```

Spiegazione: SELECT definisce quali colonne o espressioni vuoi proiettare come risultato finale. È il blocco più visibile ma non è il primo ad essere eseguito: SQL valuta prima FROM e WHERE. SELECT può contenere funzioni, alias e sottoquery.

Link mondi: MONDO DELLE STRINGHE, MONDO DELLE DATE & TEMPI, MONDO DELLE FUNZIONI.

Note opzionali: In alcuni DBMS è possibile usare SELECT senza FROM (PostgreSQL, SQLite).

</details>

<details>
<summary>🔸 FROM</summary>

```sql
-- FROM semplice da una tabella
SELECT *
FROM employees;

-- JOIN tra due tabelle
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.dept_id = d.id;

-- FROM con subquery
SELECT sq.title, sq.avg_rating
FROM (
    SELECT title, AVG(rating) AS avg_rating
    FROM reviews
    GROUP BY title
) sq;
```

Spiegazione: FROM indica la sorgente dati: tabelle, viste o sottoquery. È il vero punto di partenza dell’esecuzione logica della query. Qui avvengono JOIN, alias e trasformazioni preliminari.

Link mondi: MONDO DELLE JOIN, MONDO DELLE SUBQUERY.

Note opzionali: Le subquery in FROM sono note come “derived tables”.

</details>

<details>
<summary>🔸 WHERE</summary>

```sql
-- Filtro semplice
SELECT *
FROM orders
WHERE status = 'shipped';

-- Filtro con più condizioni
SELECT *
FROM orders
WHERE status = 'shipped' AND amount > 100;

-- Filtro con pattern
SELECT *
FROM customers
WHERE email LIKE '%gmail.com';
```

Spiegazione: WHERE filtra le righe prima di qualsiasi aggregazione. Funziona solo su righe individuali e non può usare funzioni di aggregazione (che invece competono in HAVING).

Link mondi: MONDO DELLE STRINGHE (LIKE, REGEXP), MONDO DEI NUMERI, MONDO DELLE DATE.

Note opzionali: Le condizioni in WHERE sono fondamentali per il tuning degli indici.

</details>

<details>
<summary>🔸 GROUP BY</summary>

```sql
-- Aggregazione semplice
SELECT department, COUNT(*) AS num_employees
FROM employees
GROUP BY department;

-- Aggregazione multipla
SELECT department, role, AVG(salary) AS avg_salary
FROM employees
GROUP BY department, role;

-- GROUP BY con funzioni
SELECT DATE(order_date) AS day, SUM(amount)
FROM orders
GROUP BY DATE(order_date);
```

Spiegazione: GROUP BY raggruppa le righe in bucket logici, permettendo l'uso delle funzioni di aggregazione (COUNT, SUM...). Tutte le colonne non aggregate devono essere presenti nel GROUP BY.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: Alcuni DBMS permettono GROUP BY numerico (es. MySQL: GROUP BY 1, 2).

</details>

<details>
<summary>🔸 HAVING</summary>

```sql
-- Filtra gruppi aggregati
SELECT department, COUNT(*) AS num_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;

-- Condizioni multiple su aggregati
SELECT category, SUM(amount) AS total_sales
FROM sales
GROUP BY category
HAVING SUM(amount) > 10000 AND AVG(amount) > 50;

-- HAVING senza GROUP BY (permesso in alcuni DB)
SELECT SUM(amount)
FROM sales
HAVING SUM(amount) > 10000;
```

Spiegazione: HAVING filtra dopo la fase di aggregazione. È l’unico punto della query dove puoi filtrare utilizzando funzioni di aggregazione.

Link mondi: MONDO DELLE AGGREGAZIONI.

Note opzionali: In PostgreSQL HAVING può essere usato senza GROUP BY.

</details>

<details>
<summary>🔸 ORDER BY</summary>

```sql
-- Ordinamento crescente
SELECT title, rating
FROM movies
ORDER BY rating ASC;

-- Ordinamento decrescente
SELECT title, rating
FROM movies
ORDER BY rating DESC;

-- Ordinamento multiplo
SELECT title, rating, year
FROM movies
ORDER BY rating DESC, year ASC;
```

Spiegazione: ORDER BY definisce come ordinare il risultato. Opera sempre per ultimo, dopo SELECT. Può ordinare per colonne, alias e espressioni.

Link mondi: MONDO DELLE FUNZIONI.

Note opzionali: In MySQL ORDER BY 1 si riferisce alla prima colonna di SELECT.

</details>

<details>
<summary>🔸 LIMIT / OFFSET</summary>

```sql
-- Limita le righe
SELECT *
FROM products
LIMIT 10;

-- Paginazione base
SELECT *
FROM products
LIMIT 10 OFFSET 20;

-- Esempio comune: pagina 3 da 20 righe
SELECT *
FROM products
LIMIT 20 OFFSET 40;
```

Spiegazione: LIMIT limita il numero di righe. OFFSET serve per la paginazione. Molto usati in dashboard, API e sistemi a scorrimento infinito.

Link mondi: MONDO DELLE PERFORMANCE (paginazione).

Note opzionali: In PostgreSQL esiste l’alternativa FETCH FIRST n ROWS.

</details>

<details>
<summary>🔸 DISTINCT</summary>

```sql
-- Valori unici di una colonna
SELECT DISTINCT country
FROM customers;

-- Distinct su più colonne
SELECT DISTINCT country, city
FROM customers;

-- Distinct con funzione
SELECT DISTINCT UPPER(city)
FROM customers;
```

Spiegazione: DISTINCT rimuove i duplicati dal set di risultati. Opera sull’intera combinazione delle colonne proiettate.

Link mondi: MONDO DELLE FUNZIONI.

Note opzionali: DISTINCT può rallentare grandi dataset per via della necessità di ordinamento/hashing.

</details>

<details>
<summary>🔸 UNION / UNION ALL</summary>

```sql
-- UNION elimina duplicati
SELECT name FROM employees
UNION
SELECT name FROM contractors;

-- UNION ALL mantiene duplicati
SELECT name FROM employees
UNION ALL
SELECT name FROM contractors;

-- Esempio con alias e combinazioni
SELECT 'employee' AS type, name
FROM employees
UNION ALL
SELECT 'contractor', name
FROM contractors;
```

Spiegazione: UNION combina due result set verticalmente. UNION rimuove i duplicati, UNION ALL li mantiene. Le colonne devono essere dello stesso tipo e numero.

Link mondi: MONDO DELLE SET OPERATIONS.

Note opzionali: UNION ALL è molto più performante.

</details>

<details>
<summary>🔸 INTERSECT / EXCEPT</summary>

```sql
-- INTERSECT: elementi comuni
SELECT email
FROM newsletter_a
INTERSECT
SELECT email
FROM newsletter_b;

-- EXCEPT: elementi presenti solo nella prima query
SELECT email
FROM newsletter_a
EXCEPT
SELECT email
FROM newsletter_b;

-- Versione con condizioni
SELECT id
FROM customers
WHERE active = true
INTERSECT
SELECT customer_id
FROM orders;
```

Spiegazione: INTERSECT restituisce le righe comuni tra due query. EXCEPT restituisce le righe presenti nella prima ma non nella seconda.

Link mondi: MONDO DELLE SET OPERATIONS.

Note opzionali: MySQL non supporta INTERSECT/EXCEPT nativamente.

</details>

<details>
<summary>🔸 EXPLAIN / EXPLAIN ANALYZE</summary>

```sql
-- Piano di esecuzione
EXPLAIN
SELECT * FROM orders WHERE customer_id = 5;

-- Piano con costi e stime (PostgreSQL)
EXPLAIN ANALYZE
SELECT * FROM orders WHERE amount > 100;

-- EXPLAIN su JOIN
EXPLAIN
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.dept_id = d.id;
```

Spiegazione: EXPLAIN mostra il piano di esecuzione stimato. EXPLAIN ANALYZE mostra il piano reale e i tempi effettivi. Fondamentale per tuning e debug.

Link mondi: MONDO DELLE PERFORMANCE.

Note opzionali: In MySQL il comando ANALYZE ha sintassi diversa.

</details>

<details>
<summary>🔸 WITH / CTE</summary>

```sql
-- CTE semplice
WITH high_salary AS (
    SELECT name, salary
    FROM employees
    WHERE salary > 100000
)
SELECT *
FROM high_salary;

-- CTE con più blocchi
WITH sales_2024 AS (
    SELECT *
    FROM sales
    WHERE YEAR(date) = 2024
), aggregated AS (
    SELECT product, SUM(amount) AS total
    FROM sales_2024
    GROUP BY product
)
SELECT *
FROM aggregated;

-- CTE ricorsivo (PostgreSQL)
WITH RECURSIVE nums(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 5
)
SELECT * FROM nums;
```

Spiegazione: WITH definisce Common Table Expressions, blocchi temporanei più leggibili delle subquery annidate. Ideali per query complesse, ricorsione e modularità.

Link mondi: MONDO DELLE SUBQUERY, MONDO DELLE PERFORMANCE.

Note opzionali: SQL Server usa WITH obbligatoriamente per alcune operazioni (es. MERGE).

</details>

<details>
<summary>🔸 INTO (da SELECT)</summary>

```sql
-- Creazione tabella da SELECT
SELECT *
INTO new_table
FROM customers;

-- Creazione tabella filtrata
SELECT id, email
INTO active_customers
FROM customers
WHERE active = true;

-- Creazione tabella con trasformazioni
SELECT UPPER(name) AS name_upper
INTO names_upper
FROM employees;
```

Spiegazione: INTO crea una nuova tabella popolata dal risultato di una SELECT. Usato per copie rapide, backup temporanei e trasformazioni intermedie.

Link mondi: MONDO DEL DATA MODELING.

Note opzionali: In PostgreSQL l’equivalente è CREATE TABLE AS.

</details>
