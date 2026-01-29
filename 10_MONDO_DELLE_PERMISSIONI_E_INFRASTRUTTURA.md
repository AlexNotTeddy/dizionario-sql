```markdown

# MONDO DELLE PERMISSIONI & INFRASTRUTTURA — Dizionario SQL

[INTRODUZIONE]  
Questo mondo tratta la gestione delle autorizzazioni, ruoli e oggetti di database come utenti, view e indici. Include comandi per concedere e revocare permessi, creare ruoli e utenti, e ottimizzare l’infrastruttura tramite view e indici.

```

<!-- related: 08|DDL, 11|Performance -->

<details>
<summary>🔹 Gestione permessi</summary>

<details>
<summary>🔸 GRANT</summary>

```sql
-- Concedere SELECT su una tabella a un utente
GRANT SELECT ON employees TO user_john;

-- Concedere più permessi
GRANT SELECT, INSERT, UPDATE ON employees TO user_john;

-- Concedere permessi con opzione di grant
GRANT SELECT ON employees TO user_john WITH GRANT OPTION;
```

Spiegazione: GRANT assegna permessi su oggetti DB a utenti o ruoli. Essenziale per sicurezza e controlli di accesso.

Link mondi: REVOKE, ROLE

Note opzionali: Standard SQL; alcune sintassi possono variare tra MySQL, PostgreSQL e SQL Server.

</details>

<details>
<summary>🔸 REVOKE</summary>

```sql
-- Revocare SELECT su una tabella
REVOKE SELECT ON employees FROM user_john;

-- Revocare più permessi
REVOKE INSERT, UPDATE ON employees FROM user_john;
```

Spiegazione: REVOKE rimuove permessi precedentemente concessi con GRANT.

Link mondi: GRANT

Note opzionali: Supportato da tutti i principali DB.

</details>

</details> <!-- fine Gestione permessi -->

---

<details>
<summary>🔹 Gestione utenti e ruoli</summary>

<details>
<summary>🔸 CREATE USER</summary>

```sql
-- Creare un nuovo utente in MySQL
CREATE USER 'john'@'localhost' IDENTIFIED BY 'password123';

-- Creare un utente in PostgreSQL
CREATE USER john WITH PASSWORD 'password123';
```

Spiegazione: CREATE USER crea un account DB con credenziali e permessi base.

Link mondi: GRANT, ROLE

Note opzionali: Sintassi varia leggermente tra MySQL, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 DROP USER</summary>

```sql
-- Eliminare un utente in MySQL
DROP USER 'john'@'localhost';

-- Eliminare un utente in PostgreSQL
DROP USER john;
```

Spiegazione: DROP USER elimina account DB. Utile per pulizia o revoca totale accesso.

Link mondi: CREATE USER

Note opzionali: Assicurarsi che l’utente non possieda oggetti DB attivi.

</details>

<details>
<summary>🔸 ROLE</summary>

```sql
-- Creare un ruolo
CREATE ROLE manager;

-- Assegnare permessi al ruolo
GRANT SELECT, UPDATE ON employees TO manager;

-- Assegnare ruolo a un utente
GRANT manager TO john;
```

Spiegazione: ROLE permette aggregazione di permessi per gestione più semplice di gruppi di utenti.

Link mondi: GRANT, SET ROLE

Note opzionali: MySQL 8+, PostgreSQL, Oracle supportano ruoli.

</details>

<details>
<summary>🔸 SET ROLE</summary>

```sql
-- Impostare ruolo attivo per sessione
SET ROLE manager;

-- Postgres esempio con default role
SET ROLE TO DEFAULT;
```

Spiegazione: SET ROLE permette a un utente di assumere i permessi di un ruolo durante la sessione.

Link mondi: ROLE

Note opzionali: Essenziale per testare permessi e auditing.

</details>

</details> <!-- fine Gestione utenti e ruoli -->

---

<details>
<summary>🔹 View e indici</summary>

<details>
<summary>🔸 VIEW</summary>

```sql
-- Creare una view semplice
CREATE VIEW emp_view AS
SELECT name, salary
FROM employees
WHERE department_id = 1;

-- Aggiornare dati attraverso una view (se permesso)
UPDATE emp_view SET salary = salary * 1.1;
```

Spiegazione: VIEW è una tabella virtuale basata su SELECT. Utile per sicurezza e astrazione dei dati.

Link mondi: MATERIALIZED VIEW, GRANT

Note opzionali: Non tutte le view sono aggiornabili in tutti i DB.

</details>

<details>
<summary>🔸 MATERIALIZED VIEW</summary>

```sql
-- Creare una materialized view (PostgreSQL/Oracle)
CREATE MATERIALIZED VIEW emp_summary AS
SELECT department_id, COUNT(*) AS total_employees, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id;

-- Aggiornare la materialized view
REFRESH MATERIALIZED VIEW emp_summary;
```

Spiegazione: MATERIALIZED VIEW memorizza fisicamente i dati di una query per performance.

Link mondi: VIEW

Note opzionali: Supportato da PostgreSQL e Oracle; utile per grandi dataset.

</details>

<details>
<summary>🔸 CREATE INDEX / DROP INDEX</summary>

```sql
-- Creare un indice su una colonna
CREATE INDEX idx_emp_name ON employees(name);

-- Creare indice unico
CREATE UNIQUE INDEX idx_emp_email ON employees(email);

-- Eliminare un indice
DROP INDEX idx_emp_name ON employees;
```

Spiegazione: Gli indici migliorano le performance di ricerca su tabelle grandi.

Link mondi: Nessuno

Note opzionali: Usare con criterio, gli indici occupano spazio e rallentano INSERT/UPDATE.

</details>

</details> <!-- fine View e indici -->
