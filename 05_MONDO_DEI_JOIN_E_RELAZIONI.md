```markdown

# MONDO DEI JOIN & RELAZIONI — Dizionario SQL

[INTRODUZIONE]  
Questo mondo raccoglie tutte le keyword principali relative alle **relazioni tra tabelle** in SQL. Comprende le varie tipologie di join, le condizioni di join, e funzioni logiche per filtrare record in base a relazioni. Gli snippet mostrano scenari concreti con combinazioni comuni, per facilitare la comprensione e l’uso pratico in progetti reali.

```

<!-- related: 04|Aggregazioni, 06|Subquery e logica, 12|Condizioni e logica -->

<details>
<summary>🔹 Join Classici</summary>

<details>
<summary>🔸 INNER JOIN</summary>

```sql
-- Esempio 1: join tra due tabelle
SELECT c.customer_id, c.name, o.order_id
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id;

-- Esempio 2: join con condizioni aggiuntive
SELECT c.name, o.order_id, o.total
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.total > 100;

-- Esempio 3: join multipla
SELECT c.name, o.order_id, p.product_name
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id
INNER JOIN order_items oi
ON o.order_id = oi.order_id
INNER JOIN products p
ON oi.product_id = p.product_id;
```

Spiegazione: L'`INNER JOIN` restituisce solo le righe con corrispondenza in entrambe le tabelle. È il join più comune per combinare dataset correlati.

Link mondi: MONDO DELLE AGGREGAZIONI, MONDO DEI FILTRI

Note opzionali: Compatibile con tutti i DB principali; preferibile usare alias per chiarezza.

</details>

<details>
<summary>🔸 LEFT JOIN</summary>

```sql
-- Esempio 1: mostra tutti i clienti, anche senza ordini
SELECT c.name, o.order_id
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id;

-- Esempio 2: condizioni sul join
SELECT c.name, o.order_id
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id AND o.status = 'Completed';

-- Esempio 3: join multipla con LEFT JOIN
SELECT c.name, o.order_id, p.product_name
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
LEFT JOIN order_items oi
ON o.order_id = oi.order_id
LEFT JOIN products p
ON oi.product_id = p.product_id;
```

Spiegazione: `LEFT JOIN` restituisce tutte le righe della tabella sinistra e solo quelle corrispondenti della tabella destra. Utile per trovare dati mancanti o opzionali.

Link mondi: MONDO DEI FILTRI

Note opzionali: In alcuni DB la scrittura `LEFT OUTER JOIN` è equivalente.

</details>

<details>
<summary>🔸 RIGHT JOIN</summary>

```sql
-- Esempio 1: mostra tutti gli ordini, anche senza cliente
SELECT c.name, o.order_id
FROM customers c
RIGHT JOIN orders o
ON c.customer_id = o.customer_id;

-- Esempio 2: condizioni aggiuntive
SELECT c.name, o.order_id
FROM customers c
RIGHT JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.total > 50;
```

Spiegazione: `RIGHT JOIN` è simile al LEFT JOIN, ma include tutte le righe della tabella destra. Utile quando il focus è sulla tabella destra.

Note opzionali: Non tutti i DB lo supportano (es. SQLite non ha RIGHT JOIN).

</details>

<details>
<summary>🔸 FULL JOIN</summary>

```sql
-- Esempio: mostra tutte le righe di entrambe le tabelle
SELECT c.name, o.order_id
FROM customers c
FULL JOIN orders o
ON c.customer_id = o.customer_id;
```

Spiegazione: `FULL JOIN` restituisce tutte le righe da entrambe le tabelle, riempiendo con NULL dove non ci sono corrispondenze.

Note opzionali: Supportato in PostgreSQL, SQL Server; MySQL richiede workaround (UNION di LEFT e RIGHT JOIN).

</details>

<details>
<summary>🔸 CROSS JOIN</summary>

```sql
-- Esempio 1: prodotto cartesiano semplice
SELECT c.name, p.product_name
FROM customers c
CROSS JOIN products p;

-- Esempio 2: combinazioni filtro dopo join
SELECT c.name, p.product_name
FROM customers c
CROSS JOIN products p
WHERE p.category = 'Electronics';
```

Spiegazione: `CROSS JOIN` combina ogni riga della prima tabella con tutte le righe della seconda. Utile per combinazioni complete o test.

Note opzionali: Attenzione alle dimensioni dei dataset, può generare molti record.

</details>

<details>
<summary>🔸 SELF JOIN</summary>

```sql
-- Esempio: trovare manager e dipendenti nella stessa tabella
SELECT e1.name AS employee, e2.name AS manager
FROM employees e1
INNER JOIN employees e2
ON e1.manager_id = e2.employee_id;
```

Spiegazione: `SELF JOIN` usa la stessa tabella due volte per confrontare record tra loro. Utile per gerarchie o relazioni interne.

</details>

<details>
<summary>🔸 NATURAL JOIN</summary>

```sql
-- Esempio: join automatico su colonne con stesso nome
SELECT *
FROM orders
NATURAL JOIN order_items;
```

Spiegazione: `NATURAL JOIN` unisce automaticamente le colonne con lo stesso nome nelle tabelle. Utile per join rapidi ma meno controllabile.

Note opzionali: Può essere rischioso se le tabelle cambiano struttura.

</details>

</details> <!-- fine Join Classici -->

---

<details>
<summary>🔹 Condizioni di join e subquery</summary>

<details>
<summary>🔸 ON, USING</summary>

```sql
-- ON: join con condizione specifica
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id;

-- USING: join su colonne con stesso nome
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o
USING (customer_id);
```

Spiegazione: `ON` permette condizioni di join flessibili; `USING` semplifica quando le colonne hanno lo stesso nome.

Note opzionali: `USING` non è supportato da tutti i DB.

</details>

<details>
<summary>🔸 EXISTS(), NOT EXISTS()</summary>

```sql
-- EXISTS: clienti con almeno un ordine
SELECT *
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);

-- NOT EXISTS: clienti senza ordini
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

Spiegazione: `EXISTS` verifica l'esistenza di record in una subquery, utile per filtri condizionali basati su relazioni.

Link mondi: MONDO DEI FILTRI, MONDO DELLE SUBQUERY

</details>

<details>
<summary>🔸 IN(), NOT IN()</summary>

```sql
-- IN: ordini dei clienti selezionati
SELECT *
FROM orders
WHERE customer_id IN (SELECT customer_id FROM customers WHERE country = 'USA');

-- NOT IN: ordini dei clienti non statunitensi
SELECT *
FROM orders
WHERE customer_id NOT IN (SELECT customer_id FROM customers WHERE country = 'USA');
```

Spiegazione: `IN` e `NOT IN` filtrano record confrontando con un insieme di valori o subquery. Alternativa compatta a EXISTS in molti casi.

</details>

<details>
<summary>🔸 ANY(), ALL()</summary>

```sql
-- ANY: ordini con totale maggiore di almeno un ordine VIP
SELECT *
FROM orders
WHERE total > ANY (SELECT total FROM orders WHERE customer_id = 1);

-- ALL: ordini con totale maggiore di tutti gli ordini VIP
SELECT *
FROM orders
WHERE total > ALL (SELECT total FROM orders WHERE customer_id = 1);
```

Spiegazione: `ANY()` e `ALL()` confrontano valori con un insieme. `ANY` verifica se una condizione è vera per almeno un valore, `ALL` se è vera per tutti.

</details>

</details> <!-- fine Condizioni di join e subquery -->

