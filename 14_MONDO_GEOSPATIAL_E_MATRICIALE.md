```markdown

# MONDO GEOSPATIAL & MATRICIALE — Dizionario SQL

[INTRODUZIONE]  
Questo mondo raccoglie le funzioni SQL per il **trattamento di dati spaziali e matriciali**. Include funzioni geografiche per calcolare distanze, intersezioni, aree, lunghezze, creare geometrie e utilizzare trigonometria. Gli snippet mostrano esempi concreti con combinazioni comuni e best practice. Toggle compatibili con VS Code, Notion, Obsidian e GitHub Pages.

```

<!-- related: 05|Join e relazioni, 08|DDL, 12|Condizioni e logica -->

<details>
<summary>🔹 Funzioni di distanza e intersezione</summary>

<details>
<summary>🔸 ST_DISTANCE()</summary>

```sql
-- Esempio 1: distanza tra due punti
SELECT ST_DISTANCE(
    ST_GEOMFROMTEXT('POINT(1 1)'),
    ST_GEOMFROMTEXT('POINT(4 5)')
) AS distance;

-- Esempio 2: distanza tra punti in una tabella
SELECT id, ST_DISTANCE(location, ST_GEOMFROMTEXT('POINT(10 10)')) AS dist
FROM landmarks;

-- Esempio 3: combinazione con WHERE
SELECT name
FROM landmarks
WHERE ST_DISTANCE(location, ST_GEOMFROMTEXT('POINT(0 0)')) < 100;
```

Spiegazione: `ST_DISTANCE()` calcola la distanza tra due geometrie. Utile per filtrare dati spaziali o calcolare metriche geografiche.

Link mondi: MONDO DELLE JOIN, MONDO DEI FILTRI

Note opzionali: Sintassi leggermente diversa tra MySQL, PostgreSQL e SQL Server; considerare SRID coerente.

</details>

<details>
<summary>🔸 ST_INTERSECTS()</summary>

```sql
-- Esempio 1: verifica intersezione tra poligoni
SELECT ST_INTERSECTS(
    ST_GEOMFROMTEXT('POLYGON((0 0,0 5,5 5,5 0,0 0))'),
    ST_GEOMFROMTEXT('POLYGON((3 3,3 7,7 7,7 3,3 3))')
) AS intersects;

-- Esempio 2: selezione punti dentro un poligono
SELECT name
FROM landmarks
WHERE ST_INTERSECTS(location, ST_GEOMFROMTEXT('POLYGON((0 0,0 10,10 10,10 0,0 0))'));

-- Esempio 3: join spaziale
SELECT a.id, b.id
FROM areas a
JOIN landmarks b
ON ST_INTERSECTS(a.geom, b.location);
```

Spiegazione: `ST_INTERSECTS()` verifica se due geometrie si intersecano. Utile per filtri spaziali e join tra geometrie.

Link mondi: MONDO DELLE JOIN, MONDO DEI FILTRI

Note opzionali: Supporto completo in MySQL/PostGIS; attenzione a SRID.

</details>

</details> <!-- fine Funzioni di distanza e intersezione -->

---

<details>
<summary>🔹 Creazione di geometrie</summary>

<details>
<summary>🔸 GEOMFROMTEXT()</summary>

```sql
-- Esempio 1: creare punto da WKT
SELECT GEOMFROMTEXT('POINT(1 2)') AS geom;

-- Esempio 2: creare linea
SELECT GEOMFROMTEXT('LINESTRING(0 0,1 1,2 3)') AS line;

-- Esempio 3: inserire in tabella
INSERT INTO landmarks (name, location)
VALUES ('Statua', GEOMFROMTEXT('POINT(5 5)'));
```

Spiegazione: `GEOMFROMTEXT()` converte una stringa WKT in un oggetto geometrico.

Link mondi: MONDO DELLE TABELLE, MONDO DEI JOIN

Note opzionali: Funzione chiave per creare geometrie da dati esterni.

</details>

<details>
<summary>🔸 POINT()</summary>

```sql
-- Esempio 1: creare punto
SELECT POINT(1,2) AS geom;

-- Esempio 2: combinazione con ST_DISTANCE
SELECT ST_DISTANCE(POINT(0,0), POINT(3,4)) AS distance;

-- Esempio 3: inserire punto in tabella
INSERT INTO landmarks (name, location)
VALUES ('Parco', POINT(10,10));
```

Spiegazione: `POINT()` crea un oggetto geometrico di tipo punto. Utile per coordinate individuali.

Link mondi: MONDO DELLE TABELLE, MONDO DEI JOIN

Note opzionali: Alcuni DB usano `ST_POINT()` al posto di `POINT()`.

</details>

<details>
<summary>🔸 LINESTRING()</summary>

```sql
-- Esempio 1: creare linea
SELECT LINESTRING(POINT(0,0), POINT(1,1), POINT(2,3)) AS line;

-- Esempio 2: inserire linea in tabella
INSERT INTO paths (name, route)
VALUES ('Sentiero', LINESTRING(POINT(0,0), POINT(5,5)));

-- Esempio 3: calcolare lunghezza linea
SELECT ST_LENGTH(LINESTRING(POINT(0,0), POINT(3,4))) AS length;
```

Spiegazione: `LINESTRING()` definisce una sequenza di punti collegati, utile per percorsi o polilinee.

Link mondi: MONDO DELLE TABELLE, MONDO DEI FILTRI

Note opzionali: Compatibile con MySQL e PostGIS; attenzione a SRID.

</details>

</details> <!-- fine Creazione di geometrie -->

---

<details>
<summary>🔹 Analisi spaziale</summary>

<details>
<summary>🔸 ST_AREA()</summary>

```sql
-- Esempio 1: area di un poligono
SELECT ST_AREA(ST_GEOMFROMTEXT('POLYGON((0 0,0 5,5 5,5 0,0 0))')) AS area;

-- Esempio 2: area di geometria in tabella
SELECT name, ST_AREA(geom) AS area
FROM plots;

-- Esempio 3: filtrare aree grandi
SELECT name
FROM plots
WHERE ST_AREA(geom) > 100;
```

Spiegazione: `ST_AREA()` calcola l’area di una geometria poligonale.

Link mondi: MONDO DEI FILTRI, MONDO DELLA MODELLOZIONE DATI

Note opzionali: Funzione disponibile in MySQL/PostGIS; unità dipende da SRID.

</details>

<details>
<summary>🔸 ST_LENGTH()</summary>

```sql
-- Esempio 1: lunghezza di linea
SELECT ST_LENGTH(ST_GEOMFROMTEXT('LINESTRING(0 0,0 5,5 5)')) AS length;

-- Esempio 2: calcolo lunghezza in tabella
SELECT name, ST_LENGTH(route) AS length
FROM paths;

-- Esempio 3: filtro linee lunghe
SELECT name
FROM paths
WHERE ST_LENGTH(route) > 100;
```

Spiegazione: `ST_LENGTH()` calcola la lunghezza di una geometria lineare.

Link mondi: MONDO DEI FILTRI, MONDO DELLA MODELLOZIONE DATI

Note opzionali: Unità dipende dal SRID; supporto MySQL/PostGIS.

</details>

</details> <!-- fine Analisi spaziale -->

---

<details>
<summary>🔹 Funzioni trigonometriche</summary>

<details>
<summary>🔸 SIN()</summary>

```sql
-- Esempio 1: seno di un angolo in radianti
SELECT SIN(PI()/2) AS sin_value;

-- Esempio 2: calcolo seno su colonna
SELECT angle, SIN(angle) AS sin_val
FROM angles;

-- Esempio 3: combinazione con distanza
SELECT ST_DISTANCE(POINT(0,0), POINT(SIN(PI()/2)*10,0)) AS dist;
```

Spiegazione: `SIN()` calcola il seno di un angolo in radianti, utile in calcoli geospaziali.

Link mondi: MONDO GEOSPATIAL & MATRICIALE, MONDO DELLE FUNZIONI MATEMATICHE

Note opzionali: Assicurarsi che l’angolo sia in radianti, non gradi.

</details>

<details>
<summary>🔸 COS()</summary>

```sql
-- Esempio 1: coseno di un angolo
SELECT COS(0) AS cos_value;

-- Esempio 2: combinazione con coordinate
SELECT ST_DISTANCE(POINT(0,0), POINT(COS(PI()/3)*10,SIN(PI()/3)*10)) AS dist;

-- Esempio 3: calcolo su colonna
SELECT angle, COS(angle) AS cos_val
FROM angles;
```

Spiegazione: `COS()` calcola il coseno di un angolo in radianti, utile in trigonometria applicata alla geolocalizzazione.

Link mondi: MONDO GEOSPATIAL & MATRICIALE

Note opzionali: Angolo in radianti; supportato in MySQL, PostgreSQL, SQL Server.

</details>

<details>
<summary>🔸 TAN()</summary>

```sql
-- Esempio 1: tangente di un angolo
SELECT TAN(PI()/4) AS tan_value;

-- Esempio 2: combinazione con coordinate
SELECT TAN(PI()/6) AS tan_val;

-- Esempio 3: uso su colonna
SELECT angle, TAN(angle) AS tan_val
FROM angles;
```

Spiegazione: `TAN()` calcola la tangente di un angolo in radianti. Utile in calcoli di coordinate e trasformazioni geometriche.

Link mondi: MONDO GEOSPATIAL & MATRICIALE

Note opzionali: Angolo in radianti; evitare valori in cui cos(angle)=0 per prevenire errori.

</details>

</details> <!-- fine Funzioni trigonometriche -->
