```markdown

# MONDO DELLE CONDIZIONI & LOGICA — Dizionario SQL

[INTRODUZIONE]  
Questo mondo copre gli operatori logici, condizionali e funzioni per la gestione delle condizioni in SQL. Include combinazioni complesse, filtri, test di valori null e utilizzo di subquery per logica condizionale avanzata.

```

<!-- related: 05|Join e relazioni, 06|Subquery e logica -->

<details>
<summary>🔹 Operatoria logica</summary>

<details>
<summary>🔸 AND, OR, NOT</summary>

```sql
-- AND
SELECT name, salary
FROM employees
WHERE department_id = 1 AND salary > 4000;

-- OR
SELECT name, salary
FROM employees
WHERE department_id = 1 OR department_id = 2;

-- NOT
SELECT name
FROM employees
WHERE NOT (salary > 5000);
```

Spiegazione: AND, OR e NOT permettono di combinare più condizioni nei filtri WHERE e HAVING.

Link mondi: BETWEEN, IN, CASE

Note opzionali: Standard SQL; attenzione alla precedenza degli operatori logici.

</details>

</details> <!-- fine Operatoria logica -->

---

<details>
<summary>🔹 Filtri e confronti</summary>

<details>
<summary>🔸 BETWEEN</summary>

```sql
SELECT name, salary
FROM employees
WHERE salary BETWEEN 3000 AND 5000;

SELECT id
FROM orders
WHERE order_date BETWEEN '2025-01-01' AND '2025-01-31';
```

Spiegazione: BETWEEN verifica se un valore è compreso in un intervallo.

Link mondi: AND, OR

Note opzionali: Inclusivo degli estremi; compatibile con numeri, date e testo.

</details>

<details>
<summary>🔸 LIKE, ILIKE</summary>

```sql
-- LIKE (case-sensitive)
SELECT name
FROM employees
WHERE name LIKE 'J%';

-- ILIKE (PostgreSQL, case-insensitive)
SELECT name
FROM employees
WHERE name ILIKE '%smith%';
```

Spiegazione: LIKE/IILIKE servono per pattern matching su stringhe.

Link mondi: AND, OR

Note opzionali: ILIKE supportato solo da PostgreSQL; in MySQL si usa LIKE con COLLATE per case-insensitive.

</details>

<details>
<summary>🔸 IN, NOT IN</summary>

```sql
-- IN
SELECT name
FROM employees
WHERE department_id IN (1, 2, 3);

-- NOT IN
SELECT name
FROM employees
WHERE department_id NOT IN (4, 5);
```

Spiegazione: IN/NOT IN permettono di confrontare un valore con un insieme di valori.

Link mondi: EXISTS, NOT EXISTS

Note opzionali: Evitare NULL in lista per comportamenti imprevisti con NOT IN.

</details>

</details> <!-- fine Filtri e confronti -->

---

<details>
<summary>🔹 Condizioni e funzioni condizionali</summary>

<details>
<summary>🔸 CASE … WHEN … ELSE … END</summary>

```sql
SELECT name, salary,
       CASE 
           WHEN salary > 5000 THEN 'High'
           WHEN salary BETWEEN 3000 AND 5000 THEN 'Medium'
           ELSE 'Low'
       END AS salary_level
FROM employees;
```

Spiegazione: CASE consente logica condizionale complessa direttamente in SELECT, aggregazioni o JOIN.

Link mondi: IF(), IIF(), COALESCE()

Note opzionali: Supportato in tutti i principali DB; preferibile a più IF annidati per leggibilità.

</details>

<details>
<summary>🔸 IF(), IIF() (SQL Server)</summary>

```sql
-- IF() in MySQL
SELECT name, IF(salary > 4000, 'High', 'Low') AS salary_level
FROM employees;

-- IIF() in SQL Server
SELECT name, IIF(salary > 4000, 'High', 'Low') AS salary_level
FROM employees;
```

Spiegazione: IF/IIF sono forme compatte di CASE per espressioni condizionali semplici.

Link mondi: CASE

Note opzionali: IF() in MySQL, IIF() in SQL Server; non standard SQL.

</details>

</details> <!-- fine Condizioni e funzioni condizionali -->

---

<details>
<summary>🔹 Subquery condizionali</summary>

<details>
<summary>🔸 EXISTS(), NOT EXISTS()</summary>

```sql
-- EXISTS
SELECT name
FROM employees e
WHERE EXISTS (
    SELECT 1 FROM departments d WHERE d.id = e.department_id AND d.location = 'NY'
);

-- NOT EXISTS
SELECT name
FROM employees e
WHERE NOT EXISTS (
    SELECT 1 FROM departments d WHERE d.id = e.department_id
);
```

Spiegazione: EXISTS/NOT EXISTS verificano l’esistenza o l’assenza di righe in una subquery. Ottimo per condizioni complesse e filtri efficienti.

Link mondi: IN, NOT IN, Subquery in WHERE

Note opzionali: Più performante di IN/NOT IN su dataset grandi; compatibile con tutti i principali DB.

</details>

</details> <!-- fine Subquery condizionali -->

