```markdown

# MONDO DELLE SUBQUERY & LOGICA COMPLESSA — Dizionario SQL

[INTRODUZIONE]  
Questo mondo copre le tecniche avanzate di SQL per subquery, logica condizionale complessa e gestione dei valori null. Include esempi pratici, combinazioni comuni e best practice per migliorare la leggibilità e l'efficienza delle query.

```

<!-- related: 00|TRONCO (fondamenta), 03|Numeri, 05|Join e relazioni, 12|Condizioni e logica -->

<details>
<summary>🔹 Subquery</summary>

<details>
<summary>🔸 Subquery in SELECT (scalari)</summary>

```sql
-- Subquery scalare che restituisce un singolo valore
SELECT name,
       (SELECT MAX(salary) FROM employees) AS max_salary
FROM employees;

-- Subquery scalare con condizione correlata
SELECT e.name,
       (SELECT AVG(salary) 
        FROM employees 
        WHERE department_id = e.department_id) AS avg_dept_salary
FROM employees e;
```

Spiegazione: Una subquery scalare restituisce un singolo valore e può essere utilizzata in SELECT. Utile per confronti e calcoli dinamici.

Link mondi: MONDO DEI NUMERI (funzioni aggregate)

Note opzionali: Prestare attenzione alle performance se la subquery non è ottimizzata.

</details>

<details>
<summary>🔸 Subquery in WHERE / FROM</summary>

```sql
-- Subquery nella clausola WHERE
SELECT name, salary
FROM employees
WHERE department_id IN (SELECT id FROM departments WHERE location = 'NY');

-- Subquery nella clausola FROM (derived table)
SELECT sub.dept_name, AVG(sub.salary) AS avg_salary
FROM (SELECT d.name AS dept_name, e.salary
      FROM employees e
      JOIN departments d ON e.department_id = d.id) sub
GROUP BY sub.dept_name;
```

Spiegazione: Le subquery in WHERE filtrano righe mentre quelle in FROM possono creare tabelle temporanee (derived tables).

Link mondi: WITH / CTE

Note opzionali: Usare alias per derived tables è obbligatorio.

</details>

<details>
<summary>🔸 Derived tables</summary>

```sql
-- Derived table per calcolo aggregato
SELECT d.dept_name, AVG(d.salary) AS avg_salary
FROM (SELECT department_id, salary, department_name AS dept_name
      FROM employees) d
GROUP BY d.dept_name;

-- Derived table combinata con JOIN
SELECT e.name, dt.avg_salary
FROM employees e
JOIN (SELECT department_id, AVG(salary) AS avg_salary
      FROM employees
      GROUP BY department_id) dt
ON e.department_id = dt.department_id;
```

Spiegazione: Derived tables creano tabelle temporanee in FROM per operazioni complesse.

Link mondi: Subquery in FROM, WITH / CTE

Note opzionali: Alias obbligatorio, migliora leggibilità e modularità.

</details>

<details>
<summary>🔸 WITH / CTE</summary>

```sql
-- CTE semplice
WITH dept_avg AS (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
)
SELECT e.name, d.avg_salary
FROM employees e
JOIN dept_avg d ON e.department_id = d.department_id;

-- CTE ricorsiva (esempio gerarchico)
WITH RECURSIVE emp_hierarchy AS (
    SELECT id, manager_id, name
    FROM employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.manager_id, e.name
    FROM employees e
    JOIN emp_hierarchy h ON e.manager_id = h.id
)
SELECT * FROM emp_hierarchy;
```

Spiegazione: WITH / CTE definisce query temporanee riutilizzabili. Supporta anche query ricorsive per dati gerarchici.

Link mondi: Derived tables

Note opzionali: Migliora leggibilità e performance in query complesse; standard SQL.

</details>

</details> <!-- fine Subquery -->

---

<details>
<summary>🔹 Logica condizionale e gestione valori null</summary>

<details>
<summary>🔸 CASE … WHEN … ELSE … END</summary>

```sql
-- CASE semplice
SELECT name, salary,
       CASE 
           WHEN salary > 5000 THEN 'High'
           WHEN salary BETWEEN 3000 AND 5000 THEN 'Medium'
           ELSE 'Low'
       END AS salary_level
FROM employees;

-- CASE in aggregazione
SELECT department_id,
       SUM(CASE WHEN salary > 4000 THEN 1 ELSE 0 END) AS high_earners
FROM employees
GROUP BY department_id;
```

Spiegazione: CASE permette logica condizionale all'interno di SELECT, aggregazioni o JOIN.

Link mondi: COALESCE(), NULLIF()

Note opzionali: Supportato in tutti i principali DB.

</details>

<details>
<summary>🔸 COALESCE()</summary>

```sql
SELECT name, COALESCE(bonus, 0) AS bonus_value
FROM employees;

SELECT COALESCE(NULL, NULL, 'default') AS result;
```

Spiegazione: COALESCE restituisce il primo valore non NULL tra quelli passati. Utile per valori di default.

Link mondi: IFNULL(), NULLIF(), CASE

Note opzionali: Standard SQL, compatibile con MySQL, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 NULLIF()</summary>

```sql
SELECT name, NULLIF(salary, 0) AS non_zero_salary
FROM employees;

SELECT NULLIF(10, 10); -- NULL
SELECT NULLIF(5, 10);  -- 5
```

Spiegazione: NULLIF restituisce NULL se i due valori sono uguali, altrimenti il primo valore. Utile per prevenire divisioni per zero.

Link mondi: COALESCE(), CASE

Note opzionali: Standard SQL, compatibile con MySQL, PostgreSQL, SQL Server.

</details>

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

Spiegazione: EXISTS verifica l'esistenza di righe nella subquery, NOT EXISTS verifica l'assenza. Ottimo per filtri efficienti.

Link mondi: Subquery in WHERE

Note opzionali: Molto performante su subquery correlate rispetto a IN/NOT IN in grandi dataset.

</details>

</details> <!-- fine Logica condizionale -->

