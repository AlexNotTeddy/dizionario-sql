```markdown

# MONDO DELLA MODELLAZIONE DATI (DDL) — Dizionario SQL

[INTRODUZIONE]  
Il mondo DDL (Data Definition Language) descrive tutte le operazioni relative alla **modellazione dei dati**: creazione, modifica e rimozione di database, tabelle, indici e vincoli. Gli snippet mostrano esempi concreti, con combinazioni comuni e best practice per progetti reali. I toggle sono compatibili con VS Code, Obsidian, Notion e GitHub Pages.

```

<!-- related: 05|Join e relazioni, 09|DML, 11|Performance, 12|Condizioni e logica, 14|Geospatial -->

<details>
<summary>🔹 Creazione di oggetti</summary>

<details>
<summary>🔸 CREATE DATABASE</summary>

```sql
-- Esempio 1: creare un database semplice
CREATE DATABASE shop_db;

-- Esempio 2: creare un database con charset e collate
CREATE DATABASE shop_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

-- Esempio 3: creare database solo se non esiste
CREATE DATABASE IF NOT EXISTS shop_db;
```

Spiegazione: `CREATE DATABASE` serve a creare un nuovo database. È necessario prima di creare tabelle o altri oggetti.

Link mondi: MONDO DELLA MODELLAZIONE DATI (TABELLE, INDICI)

Note opzionali: Alcune opzioni variano tra MySQL, PostgreSQL e SQL Server.

</details>

<details>
<summary>🔸 CREATE TABLE</summary>

```sql
-- Esempio 1: tabella base
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

-- Esempio 2: tabella con vincoli e default
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    total DECIMAL(10,2) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'Pending',
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Esempio 3: tabella temporanea per report
CREATE TEMPORARY TABLE temp_report (
    report_id INT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

Spiegazione: `CREATE TABLE` definisce la struttura delle tabelle con colonne, tipi, vincoli e opzioni aggiuntive.

Link mondi: MONDO DEI VINCOLI, MONDO DEGLI INDICI

Note opzionali: Usare nomi chiari, tipi coerenti e vincoli appropriati.

</details>

<details>
<summary>🔸 CREATE INDEX</summary>

```sql
-- Esempio 1: indice semplice su colonna
CREATE INDEX idx_customer_email
ON customers(email);

-- Esempio 2: indice unico
CREATE UNIQUE INDEX idx_order_unique
ON orders(order_id);

-- Esempio 3: indice composito su più colonne
CREATE INDEX idx_customer_order
ON orders(customer_id, status);
```

Spiegazione: `CREATE INDEX` migliora le performance delle query. Può essere unico o su più colonne.

Link mondi: MONDO DELLE JOIN, MONDO DEI FILTRI

Note opzionali: Evitare troppi indici perché rallentano insert/update.

</details>

</details> <!-- fine Creazione di oggetti -->

---

<details>
<summary>🔹 Modifica e cancellazione</summary>

<details>
<summary>🔸 ALTER TABLE</summary>

```sql
-- Esempio 1: aggiungere colonna
ALTER TABLE customers
ADD COLUMN phone VARCHAR(20);

-- Esempio 2: modificare tipo colonna
ALTER TABLE orders
MODIFY COLUMN total DECIMAL(12,2);

-- Esempio 3: eliminare colonna
ALTER TABLE customers
DROP COLUMN phone;
```

Spiegazione: `ALTER TABLE` permette di modificare tabelle esistenti, aggiungendo/modificando/rimuovendo colonne o vincoli.

Link mondi: MONDO DELLA MODELLAZIONE DATI (VINCOLI, INDICI)

Note opzionali: Alcune modifiche su grandi tabelle possono essere costose in termini di performance.

</details>

<details>
<summary>🔸 DROP TABLE</summary>

```sql
-- Esempio 1: eliminare tabella
DROP TABLE temp_report;

-- Esempio 2: eliminare tabella se esiste
DROP TABLE IF EXISTS old_orders;

-- Esempio 3: combinazione con backup
CREATE TABLE backup_orders AS SELECT * FROM orders;
DROP TABLE orders;
```

Spiegazione: `DROP TABLE` elimina la tabella e tutti i dati contenuti.

Link mondi: MONDO DELLA MODELLAZIONE DATI (BACKUP, TEMPORARY TABLE)

Note opzionali: Operazione distruttiva, fare sempre backup se necessario.

</details>

<details>
<summary>🔸 DROP DATABASE</summary>

```sql
-- Esempio 1: eliminare intero database
DROP DATABASE shop_db;

-- Esempio 2: eliminare solo se esiste
DROP DATABASE IF EXISTS shop_db;
```

Spiegazione: `DROP DATABASE` elimina completamente un database, comprese tabelle, indici e dati.

Link mondi: MONDO DELLA MODELLAZIONE DATI (TABELLE, INDICI)

Note opzionali: Operazione irreversibile.

</details>

<details>
<summary>🔸 DROP INDEX</summary>

```sql
-- MySQL
DROP INDEX idx_customer_email ON customers;

-- PostgreSQL
DROP INDEX idx_customer_email;

-- Esempio 3: rimuovere indice composito
DROP INDEX idx_customer_order ON orders;
```

Spiegazione: Rimuove un indice creato in precedenza. Utile per ottimizzazione spazio o modifiche strutturali.

Link mondi: MONDO DEGLI INDICI, MONDO DELLE JOIN

Note opzionali: Sintassi varia tra DB.

</details>

</details> <!-- fine Modifica e cancellazione -->

---

<details>
<summary>🔹 Vincoli e integrità</summary>

<details>
<summary>🔸 PRIMARY KEY</summary>

```sql
-- Esempio 1: chiave primaria su singola colonna
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100)
);

-- Esempio 2: chiave primaria composita
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    PRIMARY KEY (order_id, product_id)
);
```

Spiegazione: `PRIMARY KEY` identifica univocamente i record. Implicita `NOT NULL`.

Link mondi: MONDO DEI JOIN, MONDO DEI FILTRI

Note opzionali: Essenziale per integrità e performance.

</details>

<details>
<summary>🔸 FOREIGN KEY</summary>

```sql
-- Esempio 1: relazione semplice
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Esempio 2: azioni su delete/update
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    ON DELETE CASCADE ON UPDATE CASCADE
);
```

Spiegazione: `FOREIGN KEY` garantisce integrità referenziale tra tabelle.

Link mondi: MONDO DEI JOIN, MONDO DELLA MODELLAZIONE DATI (DDL)

Note opzionali: Supporto varia tra DB, alcune azioni come CASCADE sono opzionali.

</details>

<details>
<summary>🔸 UNIQUE</summary>

```sql
-- Esempio 1: colonna unica
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);

-- Esempio 2: vincolo unico composito
CREATE TABLE employees (
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    UNIQUE(first_name, last_name)
);
```

Spiegazione: `UNIQUE` impedisce duplicati nella colonna o combinazione di colonne.

Link mondi: MONDO DEI FILTRI

Note opzionali: Utile per chiavi candidate.

</details>

<details>
<summary>🔸 CHECK</summary>

```sql
-- Esempio 1: prezzo positivo
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    price DECIMAL(10,2),
    CHECK (price >= 0)
);

-- Esempio 2: status limitato
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    status VARCHAR(20),
    CHECK (status IN ('Pending', 'Completed', 'Cancelled'))
);
```

Spiegazione: `CHECK` impone regole sui valori delle colonne.

Link mondi: MONDO DEI FILTRI

Note opzionali: Supporto variabile a seconda del DB.

</details>

<details>
<summary>🔸 AUTO_INCREMENT / SERIAL</summary>

```sql
-- MySQL
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT
);

-- PostgreSQL
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT
);

-- Esempio 3: combinazione con vincolo unico
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL,
    UNIQUE(customer_id, order_id)
);
```

Spiegazione: Genera valori unici automatici per chiavi primarie.

Link mondi: MONDO DEI JOIN, MONDO DEI FILTRI

Note opzionali: Sintassi differente tra MySQL e PostgreSQL.

</details>

<details>
<summary>🔸 DEFAULT, NOT NULL</summary>

```sql
-- Esempio 1: default su status
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    status VARCHAR(20) DEFAULT 'Pending',
    total DECIMAL(10,2) NOT NULL
);

-- Esempio 2: default data creazione
CREATE TABLE events (
    event_id INT PRIMARY KEY,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

Spiegazione: `DEFAULT` assegna valore predefinito; `NOT NULL` obbliga a inserire valori non nulli.

Link mondi: MONDO DELLE FUNZIONI DI DATA, MONDO DEI FILTRI

Note opzionali: Migliora consistenza dei dati.

</details>

<details>
<summary>🔸 TEMPORARY TABLE</summary>

```sql
-- Esempio 1: tabella temporanea semplice
CREATE TEMPORARY TABLE temp_orders (
    order_id INT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Esempio 2: join con tabella temporanea
SELECT o.order_id, c.name
FROM temp_orders o
JOIN customers c
ON o.customer_id = c.customer_id;
```

Spiegazione: Tabelle temporanee durano solo per la sessione corrente.

Link mondi: MONDO DELLE JOIN, MONDO DELLA MODELLAZIONE DATI (DDL)

Note opzionali: Eliminata automaticamente alla chiusura della sessione.

</details>

<details>
<summary>🔸 COMMENT ON TABLE / COLUMN (Oracle/PostgreSQL)</summary>

```sql
-- Commento su tabella
COMMENT ON TABLE customers IS 'Tabella dei clienti';

-- Commento su colonna
COMMENT ON COLUMN customers.email IS 'Email del cliente';

-- Esempio 3: documentare più colonne
COMMENT ON COLUMN orders.total IS 'Totale ordine in valuta locale';
```

Spiegazione: Permette di documentare tabelle e colonne direttamente nel DB.

Link mondi: MONDO DELLA DOCUMENTAZIONE, MONDO DEI FILTRI

Note opzionali: Supportato in Oracle e PostgreSQL; sintassi differente in MySQL.

</details>

</details> <!-- fine Vincoli e integrità -->

