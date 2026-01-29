```markdown

# MONDO DELLE STRINGHE — Dizionario SQL

[INTRODUZIONE]  
Questo mondo copre tutte le funzioni principali per la manipolazione, la ricerca, la pulizia e la formattazione delle stringhe in SQL. Include concatenazioni, trimming, parsing, split, conversioni e utility generali.

```

<!-- related: 02|Date e tempi, 03|Numeri, 13|Tipi speciali (JSON, array), 15|Utilità varie -->

<details>
<summary>🔹 Manipolazione e concatenazione</summary>

<details>
<summary>🔸 LEFT()</summary>

```sql
-- Restituisce i primi 5 caratteri
SELECT LEFT(name, 5) AS first_chars
FROM employees;

-- Combinazione con CONCAT
SELECT CONCAT(LEFT(name, 3), '_XYZ') AS short_name
FROM employees;
```

Spiegazione: LEFT estrae un numero specifico di caratteri dall'inizio di una stringa.

Link mondi: SUBSTRING, RIGHT

Note opzionali: Standard SQL; compatibile con MySQL, SQL Server, PostgreSQL (substr() in alternativa).

</details>

<details>
<summary>🔸 RIGHT()</summary>

```sql
-- Restituisce gli ultimi 4 caratteri
SELECT RIGHT(name, 4) AS last_chars
FROM employees;
```

Spiegazione: RIGHT estrae caratteri dalla fine di una stringa.

Link mondi: LEFT, SUBSTRING

Note opzionali: Alternativa SUBSTRING(name FROM LENGTH(name)-n+1) in PostgreSQL.

</details>

<details>
<summary>🔸 SUBSTRING()</summary>

```sql
-- Caratteri dal 3° al 7° inclusi
SELECT SUBSTRING(name, 3, 5) AS mid_chars
FROM employees;

-- Alternativa PostgreSQL
SELECT SUBSTRING(name FROM 3 FOR 5) AS mid_chars
FROM employees;
```

Spiegazione: SUBSTRING estrae una porzione di stringa specificando posizione iniziale e lunghezza.

Link mondi: LEFT, RIGHT, SUBSTRING_INDEX

Note opzionali: Sintassi leggermente diversa in PostgreSQL rispetto a MySQL.

</details>

<details>
<summary>🔸 SUBSTRING_INDEX()</summary>

```sql
-- Restituisce tutto prima del primo '_'
SELECT SUBSTRING_INDEX(name, '_', 1) AS first_part
FROM employees;

-- Parte dopo il secondo '_'
SELECT SUBSTRING_INDEX(SUBSTRING_INDEX(name, '_', 2), '_', -1) AS second_part
FROM employees;
```

Spiegazione: SUBSTRING_INDEX divide una stringa su un delimitatore e restituisce la parte desiderata.

Link mondi: SPLIT_PART, STRING_SPLIT

Note opzionali: Solo MySQL; PostgreSQL usa SPLIT_PART.

</details>

<details>
<summary>🔸 CONCAT()</summary>

```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM employees;

SELECT CONCAT('ID-', id) AS id_code
FROM employees;
```

Spiegazione: CONCAT unisce più stringhe in una singola.

Link mondi: CONCAT_WS

Note opzionali: Standard SQL; NULL invalida il risultato in MySQL (usa CONCAT_WS per gestire NULL).

</details>

<details>
<summary>🔸 CONCAT_WS()</summary>

```sql
-- CONCAT_WS: concatenazione con separatore
SELECT CONCAT_WS('-', first_name, last_name) AS full_name
FROM employees;

-- Gestione NULL
SELECT CONCAT_WS('-', first_name, middle_name, last_name) AS full_name
FROM employees;
```

Spiegazione: CONCAT_WS concatena stringhe usando un separatore, ignorando valori NULL.

Link mondi: CONCAT

Note opzionali: Solo MySQL, PostgreSQL usa array_to_string(array[], sep).

</details>

<details>
<summary>🔸 LPAD()</summary>

```sql
SELECT LPAD(id, 5, '0') AS padded_id
FROM employees;
```

Spiegazione: LPAD aggiunge caratteri a sinistra fino a raggiungere la lunghezza desiderata.

Link mondi: RPAD

Note opzionali: Solo MySQL; in PostgreSQL usare lpad().

</details>

<details>
<summary>🔸 RPAD()</summary>

```sql
SELECT RPAD(name, 10, '.') AS padded_name
FROM employees;
```

Spiegazione: RPAD aggiunge caratteri a destra fino a raggiungere la lunghezza desiderata.

Link mondi: LPAD

Note opzionali: Solo MySQL; PostgreSQL ha RPAD equivalente.

</details>

<details>
<summary>🔸 REPEAT()</summary>

```sql
SELECT REPEAT('*', 10) AS stars;

SELECT CONCAT(REPEAT('-', 5), ' Header ', REPEAT('-', 5)) AS formatted_header;
```

Spiegazione: REPEAT ripete una stringa un numero specificato di volte.

Link mondi: CONCAT, LPAD/RPAD

Note opzionali: Compatibile MySQL, SQL Server usa REPLICATE().

</details>

</details> <!-- fine Manipolazione e concatenazione -->

---

<details>
<summary>🔹 Pulizia e trimming</summary>

<details>
<summary>🔸 TRIM()</summary>

```sql
SELECT TRIM('   hello   ') AS clean_text;

SELECT TRIM(BOTH 'x' FROM 'xxxhelloxx') AS clean_text;
```

Spiegazione: TRIM rimuove spazi o caratteri specificati da inizio/fine stringa.

Link mondi: LTRIM, RTRIM, REPLACE

Note opzionali: Standard SQL; MySQL, PostgreSQL e SQL Server supportano TRIM.

</details>

<details>
<summary>🔸 LTRIM()</summary>

```sql
SELECT LTRIM('   hello') AS left_clean;
```

Spiegazione: LTRIM rimuove spazi a sinistra della stringa.

Link mondi: RTRIM, TRIM

Note opzionali: MySQL, SQL Server; PostgreSQL usa LTRIM().

</details>

<details>
<summary>🔸 RTRIM()</summary>

```sql
SELECT RTRIM('hello   ') AS right_clean;
```

Spiegazione: RTRIM rimuove spazi a destra della stringa.

Link mondi: LTRIM, TRIM

Note opzionali: MySQL, SQL Server; PostgreSQL usa RTRIM().

</details>

<details>
<summary>🔸 REPLACE()</summary>

```sql
SELECT REPLACE('hello world', 'world', 'SQL') AS replaced_text;
```

Spiegazione: REPLACE sostituisce tutte le occorrenze di una sottostringa con un'altra.

Link mondi: REGEXP_REPLACE, TRANSLATE

Note opzionali: Standard SQL; PostgreSQL supporta anche REGEXP_REPLACE per pattern.

</details>

<details>
<summary>🔸 REGEXP_REPLACE()</summary>

```sql
SELECT REGEXP_REPLACE('abc123xyz', '[0-9]+', '') AS letters_only;
```

Spiegazione: REGEXP_REPLACE permette sostituzioni basate su espressioni regolari.

Link mondi: REPLACE, TRANSLATE

Note opzionali: PostgreSQL, Oracle; MySQL 8+ supporta REGEXP_REPLACE.

</details>

<details>
<summary>🔸 TRANSLATE()</summary>

```sql
SELECT TRANSLATE('abc123', 'abc', 'xyz') AS translated_text;
```

Spiegazione: TRANSLATE sostituisce carattere per carattere secondo due set di valori corrispondenti.

Link mondi: REPLACE, REGEXP_REPLACE

Note opzionali: Solo PostgreSQL, Oracle; più efficiente di REPLACE multiplo.

</details>

</details> <!-- fine Pulizia e trimming -->

---

<details>
<summary>🔹 Case e uniformazione</summary>

<details>
<summary>🔸 LOWER()</summary>

```sql
SELECT LOWER(name) AS lower_name
FROM employees;
```

Spiegazione: LOWER converte tutte le lettere in minuscolo.

Link mondi: UPPER, INITCAP

Note opzionali: Standard SQL; compatibile con tutti i DB principali.

</details>

<details>
<summary>🔸 UPPER()</summary>

```sql
SELECT UPPER(name) AS upper_name
FROM employees;
```

Spiegazione: UPPER converte tutte le lettere in maiuscolo.

Link mondi: LOWER, INITCAP

Note opzionali: Standard SQL.

</details>

<details>
<summary>🔸 INITCAP()</summary>

```sql
SELECT INITCAP('hello world') AS capitalized
FROM dual; -- Oracle
```

Spiegazione: INITCAP capitalizza la prima lettera di ogni parola.

Link mondi: LOWER, UPPER

Note opzionali: PostgreSQL e Oracle; MySQL usa UPPER(SUBSTRING(...)).

</details>

</details> <!-- fine Case e uniformazione -->

---

<details>
<summary>🔹 Ricerca e posizionamento</summary>

<details>
<summary>🔸 LOCATE()</summary>

```sql
SELECT LOCATE('a', 'banana') AS position;

SELECT LOCATE('na', 'banana', 3) AS position_from;
```

Spiegazione: LOCATE restituisce la posizione della prima occorrenza di una sottostringa.

Link mondi: INSTR, POSITION, CHARINDEX

Note opzionali: MySQL; SQL Server usa CHARINDEX.

</details>

<details>
<summary>🔸 INSTR()</summary>

```sql
SELECT INSTR('banana', 'na') AS pos;
```

Spiegazione: INSTR restituisce posizione della sottostringa, simile a LOCATE.

Link mondi: LOCATE, POSITION

Note opzionali: MySQL, Oracle.

</details>

<details>
<summary>🔸 POSITION()</summary>

```sql
SELECT POSITION('na' IN 'banana') AS pos;
```

Spiegazione: POSITION è la funzione standard SQL per trovare la posizione di una sottostringa.

Link mondi: LOCATE, INSTR

Note opzionali: Compatibile PostgreSQL, Oracle.

</details>

<details>
<summary>🔸 CHARINDEX()</summary>

```sql
SELECT CHARINDEX('na', 'banana') AS pos;
```

Spiegazione: CHARINDEX restituisce la posizione di una sottostringa (SQL Server).

Link mondi: LOCATE, POSITION

Note opzionali: Solo SQL Server; differisce dalla sintassi standard SQL.

</details>

<details>
<summary>🔸 LIKE, ILIKE</summary>

```sql
SELECT name
FROM employees
WHERE name LIKE 'J%';

SELECT name
FROM employees
WHERE name ILIKE '%smith%';
```

Spiegazione: LIKE e ILIKE per pattern matching su stringhe, con ILIKE case-insensitive (PostgreSQL).

Link mondi: REGEXP, REGEXP_LIKE

Note opzionali: ILIKE solo PostgreSQL; MySQL usa COLLATE per case-insensitive.

</details>

<details>
<summary>🔸 REGEXP / REGEXP_LIKE()</summary>

```sql
SELECT name
FROM employees
WHERE name REGEXP '^[A-Z]';

-- Oracle
SELECT name
FROM employees
WHERE REGEXP_LIKE(name, '^[A-Z]');
```

Spiegazione: Ricerca con espressioni regolari.

Link mondi: LIKE, ILIKE

Note opzionali: MySQL, PostgreSQL, Oracle; differenze di sintassi tra DB.

</details>

</details> <!-- fine Ricerca e posizionamento -->

---

<details>
<summary>🔹 Parsing e split</summary>

<details>
<summary>🔸 SPLIT_PART()</summary>

```sql
SELECT SPLIT_PART('a,b,c', ',', 2) AS second_part;
```

Spiegazione: SPLIT_PART divide una stringa su un delimitatore e restituisce la parte richiesta.

Link mondi: SUBSTRING_INDEX, STRING_SPLIT

Note opzionali: PostgreSQL; MySQL usa SUBSTRING_INDEX.

</details>

<details>
<summary>🔸 STRING_SPLIT()</summary>

```sql
SELECT value
FROM STRING_SPLIT('a,b,c', ',');
```

Spiegazione: STRING_SPLIT divide una stringa in righe su un delimitatore.

Link mondi: SPLIT_PART

Note opzionali: Solo SQL Server; ordine non garantito.

</details>

<details>
<summary>🔸 SUBSTRING_INDEX()</summary>

```sql
SELECT SUBSTRING_INDEX('a,b,c', ',', 2) AS first_two_parts;
```

Spiegazione: Estrae parti di stringa basate su delimitatore, simile a SPLIT_PART ma in MySQL.

Link mondi: SPLIT_PART, STRING_SPLIT

Note opzionali: MySQL; PostgreSQL usa SPLIT_PART.

</details>

</details> <!-- fine Parsing e split -->

---

<details>
<summary>🔹 Conversioni e formattazioni</summary>

<details>
<summary>🔸 CAST(... AS CHAR)</summary>

```sql
SELECT CAST(123 AS CHAR) AS str_number;
```

Spiegazione: CAST converte tipi numerici o altri in stringhe.

Link mondi: CONVERT

Note opzionali: Standard SQL; compatibile con tutti i principali DB.

</details>

<details>
<summary>🔸 CONVERT(..., CHAR)</summary>

```sql
SELECT CONVERT(123, CHAR) AS str_number;
```

Spiegazione: Alternativa CAST per convertire in stringa.

Link mondi: CAST

Note opzionali: MySQL, SQL Server; preferibile CAST per compatibilità SQL standard.

</details>

</details> <!-- fine Conversioni e formattazioni -->

---

<details>
<summary>🔹 Altre utility</summary>

<details>
<summary>🔸 REVERSE()</summary>

```sql
SELECT REVERSE('hello') AS reversed;
```

Spiegazione: REVERSE inverte l'ordine dei caratteri.

Link mondi: SUBSTRING

Note opzionali: MySQL, SQL Server, PostgreSQL.

</details>

<details>
<summary>🔸 ASCII()</summary>

```sql
SELECT ASCII('A') AS ascii_code;
```

Spiegazione: ASCII restituisce il codice numerico del primo carattere.

Link mondi: CHAR

Note opzionali: Standard SQL.

</details>

<details>
<summary>🔸 CHAR()</summary>

```sql
SELECT CHAR(65) AS character;
```

Spiegazione: CHAR converte un codice numerico in carattere.

Link mondi: ASCII

Note opzionali: Standard SQL.

</details>

</details> <!-- fine Altre utility -->

