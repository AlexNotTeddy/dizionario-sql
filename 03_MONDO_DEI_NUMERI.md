```markdown

# MONDO DEI NUMERI — Dizionario SQL

[INTRODUZIONE]  
In questo mondo esploriamo tutte le principali funzioni numeriche di SQL, suddivise in categorie: arrotondamento e formattazione, calcoli, condizionali e gestione dei valori null. Ogni funzione è spiegata con esempi concreti, collegamenti logici e best practice.

```

<!-- related: 04|Aggregazioni, 06|Subquery e logica, 12|Condizioni e logica -->

<details>
<summary>🔹 Arrotondamento e formattazione</summary>

<details>
<summary>🔸 ROUND()</summary>

```sql
-- Arrotondamento a 2 decimali
SELECT ROUND(123.4567, 2);  -- 123.46

-- Arrotondamento all'intero più vicino
SELECT ROUND(123.556);       -- 124

-- Arrotondamento negativo (centinaia)
SELECT ROUND(1234, -2);      -- 1200
```

Spiegazione: ROUND() arrotonda un numero a un numero specificato di decimali. Utile per reportistica finanziaria o arrotondamenti standard.

Link mondi: Nessuno

Note opzionali: Compatibile con MySQL, PostgreSQL, SQL Server, Oracle.

</details>

<details>
<summary>🔸 CEIL()</summary>

```sql
SELECT CEIL(123.45);   -- 124
SELECT CEIL(-123.45);  -- -123
SELECT CEIL(0.01);     -- 1
```

Spiegazione: CEIL() restituisce il più piccolo intero maggiore o uguale al numero. Utile quando si deve garantire un valore minimo intero.

Link mondi: Nessuno

Note opzionali: SQL standard, supportato da MySQL, PostgreSQL, Oracle, SQL Server (ceiling()).

</details>

<details>
<summary>🔸 FLOOR()</summary>

```sql
SELECT FLOOR(123.99);   -- 123
SELECT FLOOR(-123.01);  -- -124
SELECT FLOOR(0.99);     -- 0
```

Spiegazione: FLOOR() restituisce il più grande intero minore o uguale al numero. Utile per tagli verso il basso.

Link mondi: Nessuno

Note opzionali: Compatibile con MySQL, PostgreSQL, Oracle, SQL Server (floor()).

</details>

<details>
<summary>🔸 TRUNC()</summary>

```sql
-- Taglia senza arrotondare
SELECT TRUNC(123.4567, 2);  -- 123.45
SELECT TRUNC(-123.4567, 1); -- -123.4
SELECT TRUNC(123.4567, 0);  -- 123
```

Spiegazione: TRUNC() tronca un numero a un numero specifico di decimali senza arrotondare. Utile per report finanziari precisi.

Link mondi: ROUND()

Note opzionali: MySQL usa TRUNCATE(), PostgreSQL usa TRUNC().

</details>

<details>
<summary>🔸 FORMAT()</summary>

```sql
-- Formattazione con separatore migliaia e decimali
SELECT FORMAT(1234567.891, 2);  -- '1,234,567.89'

-- Formattazione con zero decimali
SELECT FORMAT(1234.567, 0);     -- '1,235'

-- Formattazione negativa
SELECT FORMAT(-9876.543, 1);    -- '-9,876.5'
```

Spiegazione: FORMAT() converte un numero in stringa formattata, utile per report leggibili.

Link mondi: CAST AS DECIMAL

Note opzionali: Disponibile in MySQL, SQL Server ha FORMAT().

</details>

<details>
<summary>🔸 CAST AS DECIMAL / NUMERIC</summary>

```sql
-- Convertire numero a DECIMAL
SELECT CAST(123.4567 AS DECIMAL(6,2));  -- 123.46

-- Convertire a NUMERIC in PostgreSQL
SELECT CAST(123.4567 AS NUMERIC(6,3));  -- 123.457

-- Esempio in calcolo combinato
SELECT CAST(10/3 AS DECIMAL(5,2));       -- 3.33
```

Spiegazione: CAST permette di convertire un numero in tipo DECIMAL/NUMERIC con precisione definita.

Link mondi: ROUND(), FORMAT()

Note opzionali: Compatibile con MySQL, PostgreSQL, SQL Server, Oracle.

</details>

</details> <!-- fine Arrotondamento e formattazione -->

---

<details>
<summary>🔹 Calcoli</summary>

<details>
<summary>🔸 ABS()</summary>

```sql
SELECT ABS(-123.45);  -- 123.45
SELECT ABS(0);         -- 0
SELECT ABS(123.45);    -- 123.45
```

Spiegazione: ABS() restituisce il valore assoluto di un numero.

Link mondi: Nessuno

Note opzionali: Standard SQL.

</details>

<details>
<summary>🔸 MOD()</summary>

```sql
SELECT MOD(10,3);   -- 1
SELECT MOD(10,5);   -- 0
SELECT MOD(-10,3);  -- -1
```

Spiegazione: MOD() restituisce il resto della divisione tra due numeri.

Link mondi: Nessuno

Note opzionali: SQL Server usa % per modulo.

</details>

<details>
<summary>🔸 POWER()</summary>

```sql
SELECT POWER(2,3);   -- 8
SELECT POWER(5,2);   -- 25
SELECT POWER(9,0.5); -- 3
```

Spiegazione: POWER(x,y) calcola x elevato alla y.

Link mondi: SQRT()

Note opzionali: Compatibile con tutti i principali DB.

</details>

<details>
<summary>🔸 SQRT()</summary>

```sql
SELECT SQRT(16);    -- 4
SELECT SQRT(2);     -- 1.4142
SELECT SQRT(0);     -- 0
```

Spiegazione: SQRT() calcola la radice quadrata di un numero.

Link mondi: POWER()

Note opzionali: Non accetta numeri negativi (errori in alcuni DB).

</details>

<details>
<summary>🔸 EXP()</summary>

```sql
SELECT EXP(1);    -- 2.71828
SELECT EXP(0);    -- 1
SELECT EXP(2);    -- 7.38906
```

Spiegazione: EXP() calcola e^x.

Link mondi: LN(), LOG()

Note opzionali: Standard SQL.

</details>

<details>
<summary>🔸 LN()</summary>

```sql
SELECT LN(2.71828);  -- ~1
SELECT LN(1);         -- 0
SELECT LN(10);        -- 2.3025
```

Spiegazione: LN() calcola il logaritmo naturale.

Link mondi: EXP(), LOG(), LOG10()

Note opzionali: Input deve essere > 0.

</details>

<details>
<summary>🔸 LOG()</summary>

```sql
SELECT LOG(10);        -- log naturale o base 10 a seconda DB
SELECT LOG(2.71828);   -- ~1
SELECT LOG(100);       -- ~4.6052 (base naturale in MySQL)
```

Spiegazione: LOG() calcola il logaritmo; verifica la base nel DB specifico.

Link mondi: LN(), LOG10()

Note opzionali: MySQL LOG(x) = ln(x), LOG(x,y) = log base y.

</details>

<details>
<summary>🔸 LOG10()</summary>

```sql
SELECT LOG10(1000);  -- 3
SELECT LOG10(10);    -- 1
SELECT LOG10(0.01);  -- -2
```

Spiegazione: LOG10() calcola il logaritmo in base 10.

Link mondi: LOG(), LN()

Note opzionali: Standard SQL, MySQL, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 PI()</summary>

```sql
SELECT PI();   -- 3.1415926535
```

Spiegazione: PI() restituisce il valore di π.

Link mondi: Nessuno

Note opzionali: Supportato da MySQL, PostgreSQL, SQL Server, Oracle.

</details>

<details>
<summary>🔸 RAND()</summary>

```sql
SELECT RAND();       -- numero casuale tra 0 e 1
SELECT RAND()*100;   -- casuale 0-100
SELECT FLOOR(RAND()*10); -- casuale 0-9
```

Spiegazione: RAND() genera numeri casuali. Utile per sampling o test dati.

Link mondi: Nessuno

Note opzionali: MySQL, PostgreSQL random(), SQL Server RAND().

</details>

<details>
<summary>🔸 SIGN()</summary>

```sql
SELECT SIGN(-10);  -- -1
SELECT SIGN(0);    -- 0
SELECT SIGN(10);   -- 1
```

Spiegazione: SIGN() restituisce il segno di un numero.

Link mondi: ABS()

Note opzionali: Compatibile con MySQL, PostgreSQL, SQL Server, Oracle.

</details>

<details>
<summary>🔸 GREATEST()</summary>

```sql
SELECT GREATEST(10, 20, 5);   -- 20
SELECT GREATEST(-1, -5, -3);  -- -1
SELECT GREATEST(5, 5, 5);     -- 5
```

Spiegazione: GREATEST() restituisce il massimo tra più valori.

Link mondi: LEAST()

Note opzionali: MySQL, PostgreSQL; SQL Server usa MAX() combinato con VALUES.

</details>

<details>
<summary>🔸 LEAST()</summary>

```sql
SELECT LEAST(10, 20, 5);   -- 5
SELECT LEAST(-1, -5, -3);  -- -5
SELECT LEAST(5, 5, 5);     -- 5
```

Spiegazione: LEAST() restituisce il minimo tra più valori.

Link mondi: GREATEST()

Note opzionali: MySQL, PostgreSQL; SQL Server usa MIN() combinato con VALUES.

</details>

</details> <!-- fine Calcoli -->

---

<details>
<summary>🔹 Condizionali e valori null</summary>

<details>
<summary>🔸 IFNULL()</summary>

```sql
SELECT IFNULL(NULL, 10);    -- 10
SELECT IFNULL(5, 10);       -- 5
SELECT IFNULL(NULL, NULL);  -- NULL
```

Spiegazione: IFNULL() sostituisce i valori NULL con un valore di default.

Link mondi: COALESCE(), NULLIF()

Note opzionali: MySQL; SQL Server usa ISNULL().

</details>

<details>
<summary>🔸 COALESCE()</summary>

```sql
SELECT COALESCE(NULL, NULL, 5, 10);  -- 5
SELECT COALESCE(NULL, 'test', 'abc');-- 'test'
SELECT COALESCE(NULL, NULL);         -- NULL
```

Spiegazione: COALESCE() restituisce il primo valore non NULL tra quelli passati. Molto utile per default dinamici.

Link mondi: IFNULL(), NULLIF()

Note opzionali: Standard SQL, MySQL, PostgreSQL, SQL Server, Oracle.

</details>

<details>
<summary>🔸 NULLIF()</summary>

```sql
SELECT NULLIF(10, 10);  -- NULL
SELECT NULLIF(5, 10);   -- 5
SELECT NULLIF(NULL, 10);-- NULL
```

Spiegazione: NULLIF() restituisce NULL se i due valori sono uguali, altrimenti il primo valore. Utile per evitare divisioni per valori specifici o default particolari.

Link mondi: COALESCE(), IFNULL()

Note opzionali: Standard SQL, MySQL, PostgreSQL, SQL Server.

</details>

</details> <!-- fine Condizionali e valori null -->


