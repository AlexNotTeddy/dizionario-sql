# Indice del Dizionario SQL
---

## [00_TRONCO](00_TRONCO.md)

* [SELECT](00_TRONCO.md#select)
* [FROM](00_TRONCO.md#from)
* [WHERE](00_TRONCO.md#where)
* [GROUP BY](00_TRONCO.md#group-by)
* [HAVING](00_TRONCO.md#having)
* [ORDER BY](00_TRONCO.md#order-by)
* [LIMIT / OFFSET](00_TRONCO.md#limit--offset)
* [DISTINCT](00_TRONCO.md#distinct)
* [UNION / UNION ALL](00_TRONCO.md#union--union-all)
* [INTERSECT / EXCEPT](00_TRONCO.md#intersect--except)
* [EXPLAIN / EXPLAIN ANALYZE](00_TRONCO.md#explain--explain-analyze)
* [WITH / CTE](00_TRONCO.md#with--cte)
* [INTO (per creare tabelle da SELECT)](00_TRONCO.md#into-per-creare-tabelle-da-select)

---

## [01_MONDO_DELLE_STRINGHE](01_mondo_delle_stringhe.md)

### [Manipolazione e concatenazione](01_mondo_delle_stringhe.md#manipolazione-e-concatenazione)
* [LEFT()](01_mondo_delle_stringhe.md#left)
* [RIGHT()](01_mondo_delle_stringhe.md#right)
* [SUBSTRING()](01_mondo_delle_stringhe.md#substring)
* [SUBSTRING_INDEX()](01_mondo_delle_stringhe.md#substring_index)
* [CONCAT()](01_mondo_delle_stringhe.md#concat)
* [CONCAT_WS()](01_mondo_delle_stringhe.md#concat_ws)
* [LPAD()](01_mondo_delle_stringhe.md#lpad)
* [RPAD()](01_mondo_delle_stringhe.md#rpad)
* [REPEAT()](01_mondo_delle_stringhe.md#repeat)

### [Pulizia e trimming](01_mondo_delle_stringhe.md#pulizia-e-trimming)
* [TRIM()](01_mondo_delle_stringhe.md#trim)
* [LTRIM()](01_mondo_delle_stringhe.md#ltrim)
* [RTRIM()](01_mondo_delle_stringhe.md#rtrim)
* [REPLACE()](01_mondo_delle_stringhe.md#replace)
* [REGEXP_REPLACE()](01_mondo_delle_stringhe.md#regexp_replace)
* [TRANSLATE()](01_mondo_delle_stringhe.md#translate)

### [Case e uniformazione](01_mondo_delle_stringhe.md#case-e-uniformazione)
* [LOWER()](01_mondo_delle_stringhe.md#lower)
* [UPPER()](01_mondo_delle_stringhe.md#upper)
* [INITCAP()](01_mondo_delle_stringhe.md#initcap)

### [Ricerca e posizionamento](01_mondo_delle_stringhe.md#ricerca-e-posizionamento)
* [LOCATE()](01_mondo_delle_stringhe.md#locate)
* [INSTR()](01_mondo_delle_stringhe.md#instr)
* [POSITION()](01_mondo_delle_stringhe.md#position)
* [CHARINDEX()](01_mondo_delle_stringhe.md#charindex)
* [LIKE](01_mondo_delle_stringhe.md#like)
* [ILIKE](01_mondo_delle_stringhe.md#ilike)
* [REGEXP / REGEXP_LIKE()](01_mondo_delle_stringhe.md#regexp--regexp_like)

### [Parsing e split](01_mondo_delle_stringhe.md#parsing-e-split)
* [SPLIT_PART()](01_mondo_delle_stringhe.md#split_part)
* [STRING_SPLIT()](01_mondo_delle_stringhe.md#string_split)
* [SUBSTRING_INDEX()](01_mondo_delle_stringhe.md#substring_index-1)

### [Conversioni e formattazioni](01_mondo_delle_stringhe.md#conversioni-e-formattazioni)
* [CAST(... AS CHAR)](01_mondo_delle_stringhe.md#cast-as-char)
* [CONVERT(..., CHAR)](01_mondo_delle_stringhe.md#convert-char)

### [Altre utility](01_mondo_delle_stringhe.md#altre-utility)
* [REVERSE()](01_mondo_delle_stringhe.md#reverse)
* [ASCII()](01_mondo_delle_stringhe.md#ascii)
* [CHAR()](01_mondo_delle_stringhe.md#char)

---

## [02_MONDO_DELLE_DATE_E_TEMPI](02_mondo_delle_date_e_tempi.md)

### [Creazione e parsing](02_mondo_delle_date_e_tempi.md#creazione-e-parsing)
* [DATE()](02_mondo_delle_date_e_tempi.md#date)
* [DATETIME()](02_mondo_delle_date_e_tempi.md#datetime)
* [TIMESTAMP()](02_mondo_delle_date_e_tempi.md#timestamp)
* [STR_TO_DATE()](02_mondo_delle_date_e_tempi.md#str_to_date)
* [TO_DATE()](02_mondo_delle_date_e_tempi.md#to_date)
* [TO_TIMESTAMP()](02_mondo_delle_date_e_tempi.md#to_timestamp)

### [Estrazione](02_mondo_delle_date_e_tempi.md#estrazione)
* [YEAR()](02_mondo_delle_date_e_tempi.md#year)
* [MONTH()](02_mondo_delle_date_e_tempi.md#month)
* [DAY()](02_mondo_delle_date_e_tempi.md#day)
* [HOUR()](02_mondo_delle_date_e_tempi.md#hour)
* [MINUTE()](02_mondo_delle_date_e_tempi.md#minute)
* [SECOND()](02_mondo_delle_date_e_tempi.md#second)
* [WEEK()](02_mondo_delle_date_e_tempi.md#week)
* [QUARTER()](02_mondo_delle_date_e_tempi.md#quarter)
* [DAYOFWEEK()](02_mondo_delle_date_e_tempi.md#dayofweek)
* [DAYOFYEAR()](02_mondo_delle_date_e_tempi.md#dayofyear)
* [EXTRACT(YEAR FROM …)](02_mondo_delle_date_e_tempi.md#extract-year-from)
* [EXTRACT(MONTH FROM …)](02_mondo_delle_date_e_tempi.md#extract-month-from)

### [Manipolazione](02_mondo_delle_date_e_tempi.md#manipolazione)
* [DATE_ADD()](02_mondo_delle_date_e_tempi.md#date_add)
* [DATE_SUB()](02_mondo_delle_date_e_tempi.md#date_sub)
* [ADDDATE()](02_mondo_delle_date_e_tempi.md#adddate)
* [SUBDATE()](02_mondo_delle_date_e_tempi.md#subdate)
* [TIMESTAMPADD()](02_mondo_delle_date_e_tempi.md#timestampadd)
* [TIMESTAMPDIFF()](02_mondo_delle_date_e_tempi.md#timestampdiff)
* [INTERVAL n DAY / HOUR / MINUTE / SECOND](02_mondo_delle_date_e_tempi.md#interval-n-day--hour--minute--second)

### [Conversioni e timestamp](02_mondo_delle_date_e_tempi.md#conversioni-e-timestamp)
* [UNIX_TIMESTAMP()](02_mondo_delle_date_e_tempi.md#unix_timestamp)
* [FROM_UNIXTIME()](02_mondo_delle_date_e_tempi.md#from_unixtime)
* [CURRENT_DATE()](02_mondo_delle_date_e_tempi.md#current_date)
* [CURRENT_TIMESTAMP()](02_mondo_delle_date_e_tempi.md#current_timestamp)
* [NOW()](02_mondo_delle_date_e_tempi.md#now)
* [SYSDATE()](02_mondo_delle_date_e_tempi.md#sysdate)
* [GETDATE()](02_mondo_delle_date_e_tempi.md#getdate)
* [AGE()](02_mondo_delle_date_e_tempi.md#age)

---

## [03_MONDO_DEI_NUMERI](03_mondo_dei_numeri.md)

### [Arrotondamento e formattazione](03_mondo_dei_numeri.md#arrotondamento-e-formattazione)
* [ROUND()](03_mondo_dei_numeri.md#round)
* [CEIL()](03_mondo_dei_numeri.md#ceil)
* [FLOOR()](03_mondo_dei_numeri.md#floor)
* [TRUNC()](03_mondo_dei_numeri.md#trunc)
* [FORMAT()](03_mondo_dei_numeri.md#format)
* [CAST AS DECIMAL / NUMERIC](03_mondo_dei_numeri.md#cast-as-decimal--numeric)

### [Calcoli](03_mondo_dei_numeri.md#calcoli)
* [ABS()](03_mondo_dei_numeri.md#abs)
* [MOD()](03_mondo_dei_numeri.md#mod)
* [POWER()](03_mondo_dei_numeri.md#power)
* [SQRT()](03_mondo_dei_numeri.md#sqrt)
* [EXP()](03_mondo_dei_numeri.md#exp)
* [LN()](03_mondo_dei_numeri.md#ln)
* [LOG()](03_mondo_dei_numeri.md#log)
* [LOG10()](03_mondo_dei_numeri.md#log10)
* [PI()](03_mondo_dei_numeri.md#pi)
* [RAND()](03_mondo_dei_numeri.md#rand)
* [SIGN()](03_mondo_dei_numeri.md#sign)
* [GREATEST()](03_mondo_dei_numeri.md#greatest)
* [LEAST()](03_mondo_dei_numeri.md#least)

### [Condizionali e valori null](03_mondo_dei_numeri.md#condizionali-e-valori-null)
* [IFNULL()](03_mondo_dei_numeri.md#ifnull)
* [COALESCE()](03_mondo_dei_numeri.md#coalesce)
* [NULLIF()](03_mondo_dei_numeri.md#nullif)

---

## [04_MONDO_DELLE_AGGREGAZIONI](04_mondo_delle_aggregazioni.md)

* [COUNT()](04_mondo_delle_aggregazioni.md#count)
* [COUNT(DISTINCT)](04_mondo_delle_aggregazioni.md#countdistinct)
* [SUM()](04_mondo_delle_aggregazioni.md#sum)
* [AVG()](04_mondo_delle_aggregazioni.md#avg)
* [MIN()](04_mondo_delle_aggregazioni.md#min)
* [MAX()](04_mondo_delle_aggregazioni.md#max)
* [STDDEV()](04_mondo_delle_aggregazioni.md#stddev)
* [VARIANCE()](04_mondo_delle_aggregazioni.md#variance)
* [GROUP_CONCAT()](04_mondo_delle_aggregazioni.md#group_concat)
* [STRING_AGG()](04_mondo_delle_aggregazioni.md#string_agg)
* [BIT_AND()](04_mondo_delle_aggregazioni.md#bit_and)
* [BIT_OR()](04_mondo_delle_aggregazioni.md#bit_or)

---

## [05_MONDO_DEI_JOIN_E_RELAZIONI](05_mondo_dei_join_e_relazioni.md)

* [INNER JOIN](05_mondo_dei_join_e_relazioni.md#inner-join)
* [LEFT JOIN](05_mondo_dei_join_e_relazioni.md#left-join)
* [RIGHT JOIN](05_mondo_dei_join_e_relazioni.md#right-join)
* [FULL JOIN](05_mondo_dei_join_e_relazioni.md#full-join)
* [CROSS JOIN](05_mondo_dei_join_e_relazioni.md#cross-join)
* [SELF JOIN](05_mondo_dei_join_e_relazioni.md#self-join)
* [NATURAL JOIN](05_mondo_dei_join_e_relazioni.md#natural-join)
* [ON](05_mondo_dei_join_e_relazioni.md#on)
* [USING](05_mondo_dei_join_e_relazioni.md#using)
* [EXISTS()](05_mondo_dei_join_e_relazioni.md#exists)
* [NOT EXISTS()](05_mondo_dei_join_e_relazioni.md#not-exists)
* [IN()](05_mondo_dei_join_e_relazioni.md#in)
* [NOT IN()](05_mondo_dei_join_e_relazioni.md#not-in)
* [ANY()](05_mondo_dei_join_e_relazioni.md#any)
* [ALL()](05_mondo_dei_join_e_relazioni.md#all)

---

## [06_MONDO_DELLE_SUBQUERY_E_LOGICA_COMPLESSA](06_mondo_delle_subquery_e_logica_complessa.md)

* [Subquery in SELECT (scalari)](06_mondo_delle_subquery_e_logica_complessa.md#subquery-in-select-scalari)
* [Subquery in WHERE / FROM](06_mondo_delle_subquery_e_logica_complessa.md#subquery-in-where-from)
* [Derived tables](06_mondo_delle_subquery_e_logica_complessa.md#derived-tables)
* [WITH / CTE](06_mondo_delle_subquery_e_logica_complessa.md#with--cte)
* [CASE … WHEN … ELSE … END](06_mondo_delle_subquery_e_logica_complessa.md#case-when-else-end)
* [COALESCE()](06_mondo_delle_subquery_e_logica_complessa.md#coalesce)
* [NULLIF()](06_mondo_delle_subquery_e_logica_complessa.md#nullif-1)
* [EXISTS()](06_mondo_delle_subquery_e_logica_complessa.md#exists-1)
* [NOT EXISTS()](06_mondo_delle_subquery_e_logica_complessa.md#not-exists-1)

---

## [07_MONDO_DELLE_WINDOW_FUNCTIONS](07_mondo_delle_window_functions.md)

* [ROW_NUMBER()](07_mondo_delle_window_functions.md#row_number)
* [RANK()](07_mondo_delle_window_functions.md#rank)
* [DENSE_RANK()](07_mondo_delle_window_functions.md#dense_rank)
* [LAG()](07_mondo_delle_window_functions.md#lag)
* [LEAD()](07_mondo_delle_window_functions.md#lead)
* [FIRST_VALUE()](07_mondo_delle_window_functions.md#first_value)
* [LAST_VALUE()](07_mondo_delle_window_functions.md#last_value)
* [SUM() OVER(...)](07_mondo_delle_window_functions.md#sum-over)
* [AVG() OVER(...)](07_mondo_delle_window_functions.md#avg-over)
* [PARTITION BY](07_mondo_delle_window_functions.md#partition-by)
* [ORDER BY](07_mondo_delle_window_functions.md#order-by-1)
* [ROWS BETWEEN](07_mondo_delle_window_functions.md#rows-between)
* [NTILE(n)](07_mondo_delle_window_functions.md#ntile)
* [CUME_DIST()](07_mondo_delle_window_functions.md#cume_dist)
* [PERCENT_RANK()](07_mondo_delle_window_functions.md#percent_rank)

---

## [08_MONDO_DELLA_MODELLAZIONE_DATI_(DDL)](08_mondo_della_modellazione_dati_ddl.md)

* [CREATE TABLE](08_mondo_della_modellazione_dati_ddl.md#create-table)
* [CREATE DATABASE](08_mondo_della_modellazione_dati_ddl.md#create-database)
* [CREATE INDEX](08_mondo_della_modellazione_dati_ddl.md#create-index)
* [ALTER TABLE](08_mondo_della_modellazione_dati_ddl.md#alter-table)
* [DROP TABLE](08_mondo_della_modellazione_dati_ddl.md#drop-table)
* [DROP DATABASE](08_mondo_della_modellazione_dati_ddl.md#drop-database)
* [DROP INDEX](08_mondo_della_modellazione_dati_ddl.md#drop-index)
* [PRIMARY KEY](08_mondo_della_modellazione_dati_ddl.md#primary-key)
* [FOREIGN KEY](08_mondo_della_modellazione_dati_ddl.md#foreign-key)
* [UNIQUE](08_mondo_della_modellazione_dati_ddl.md#unique)
* [CHECK](08_mondo_della_modellazione_dati_ddl.md#check)
* [AUTO_INCREMENT / SERIAL](08_mondo_della_modellazione_dati_ddl.md#auto_increment--serial)
* [DEFAULT](08_mondo_della_modellazione_dati_ddl.md#default)
* [NOT NULL](08_mondo_della_modellazione_dati_ddl.md#not-null)
* [TEMPORARY TABLE](08_mondo_della_modellazione_dati_ddl.md#temporary-table)
* [COMMENT ON TABLE / COLUMN](08_mondo_della_modellazione_dati_ddl.md#comment-on-table--column)

---

## [09_MONDO_DEL_CONTROLLO_DATI_(DML)](09_mondo_del_controllo_dati_dml.md)

* [INSERT INTO … VALUES / SELECT](09_mondo_del_controllo_dati_dml.md#insert-into-values-select)
* [UPDATE … SET … WHERE](09_mondo_del_controllo_dati_dml.md#update-set-where)
* [DELETE FROM … WHERE](09_mondo_del_controllo_dati_dml.md#delete-from-where)
* [MERGE / UPSERT](09_mondo_del_controllo_dati_dml.md#merge-upsert)
* [REPLACE INTO](09_mondo_del_controllo_dati_dml.md#replace-into)
* [TRUNCATE TABLE](09_mondo_del_controllo_dati_dml.md#truncate-table)

---

## [10_MONDO_DELLE_PERMISSIONI_E_INFRASTRUTTURA](10_mondo_delle_permissioni_e_infrastruttura.md)

* [GRANT](10_mondo_delle_permissioni_e_infrastruttura.md#grant)
* [REVOKE](10_mondo_delle_permissioni_e_infrastruttura.md#revoke)
* [CREATE USER](10_mondo_delle_permissioni_e_infrastruttura.md#create-user)
* [DROP USER](10_mondo_delle_permissioni_e_infrastruttura.md#drop-user)
* [ROLE](10_mondo_delle_permissioni_e_infrastruttura.md#role)
* [SET ROLE](10_mondo_delle_permissioni_e_infrastruttura.md#set-role)
* [VIEW](10_mondo_delle_permissioni_e_infrastruttura.md#view)
* [MATERIALIZED VIEW](10_mondo_delle_permissioni_e_infrastruttura.md#materialized-view)
* [CREATE INDEX / DROP INDEX](10_mondo_delle_permissioni_e_infrastruttura.md#create-index--drop-index)

---

## [11_MONDO_DELLE_PERFORMANCE_E_OTTIMIZZAZIONE](11_mondo_delle_performance_e_ottimizzazione.md)

* [EXPLAIN / EXPLAIN ANALYZE](11_mondo_delle_performance_e_ottimizzazione.md#explain--explain-analyze)
* [CREATE INDEX / DROP INDEX](11_mondo_delle_performance_e_ottimizzazione.md#create-index--drop-index-1)
* [ANALYZE TABLE / VACUUM](11_mondo_delle_performance_e_ottimizzazione.md#analyze-table--vacuum)
* [PARTITION BY / SHARDING](11_mondo_delle_performance_e_ottimizzazione.md#partition-by--sharding)
* [HINTS](11_mondo_delle_performance_e_ottimizzazione.md#hints)
* [OPTIMIZER_HINTS](11_mondo_delle_performance_e_ottimizzazione.md#optimizer_hints)

---

## [12_MONDO_DELLE_CONDIZIONI_E_LOGICA](12_mondo_delle_condizioni_e_logica.md)

* [AND](12_mondo_delle_condizioni_e_logica.md#and)
* [OR](12_mondo_delle_condizioni_e_logica.md#or)
* [NOT](12_mondo_delle_condizioni_e_logica.md#not)
* [BETWEEN](12_mondo_delle_condizioni_e_logica.md#between)
* [LIKE](12_mondo_delle_condizioni_e_logica.md#like-1)
* [ILIKE](12_mondo_delle_condizioni_e_logica.md#ilike-1)
* [IN](12_mondo_delle_condizioni_e_logica.md#in-1)
* [NOT IN](12_mondo_delle_condizioni_e_logica.md#not-in-1)
* [CASE … WHEN … ELSE … END](12_mondo_delle_condizioni_e_logica.md#case-when-else-end-1)
* [IF()](12_mondo_delle_condizioni_e_logica.md#if)
* [IIF()](12_mondo_delle_condizioni_e_logica.md#iif)
* [EXISTS()](12_mondo_delle_condizioni_e_logica.md#exists-2)
* [NOT EXISTS()](12_mondo_delle_condizioni_e_logica.md#not-exists-2)

---

## [13_MONDO_DEI_TIPI_DI_DATI_SPECIALI](13_mondo_dei_tipi_di_dati_speciali.md)

* [JSON](13_mondo_dei_tipi_di_dati_speciali.md#json)
* [JSON_EXTRACT()](13_mondo_dei_tipi_di_dati_speciali.md#json_extract)
* [JSON_ARRAYAGG()](13_mondo_dei_tipi_di_dati_speciali.md#json_arrayagg)
* [ARRAY](13_mondo_dei_tipi_di_dati_speciali.md#array)
* [ARRAY_AGG()](13_mondo_dei_tipi_di_dati_speciali.md#array_agg)
* [XMLTYPE](13_mondo_dei_tipi_di_dati_speciali.md#xmltype)
* [XMLTABLE](13_mondo_dei_tipi_di_dati_speciali.md#xmltable)
* [BOOLEAN / BIT](13_mondo_dei_tipi_di_dati_speciali.md#boolean--bit)
* [UUID()](13_mondo_dei_tipi_di_dati_speciali.md#uuid)

---

## [14_MONDO_GEOSPATIAL_E_MATRICIALE](14_mondo_geospatial_e_matriciale.md)

* [ST_DISTANCE()](14_mondo_geospatial_e_matriciale.md#st_distance)
* [ST_INTERSECTS()](14_mondo_geospatial_e_matriciale.md#st_intersects)
* [GEOMFROMTEXT()](14_mondo_geospatial_e_matriciale.md#geomfromtext)
* [POINT()](14_mondo_geospatial_e_matriciale.md#point)
* [LINESTRING()](14_mondo_geospatial_e_matriciale.md#linestring)
* [ST_AREA()](14_mondo_geospatial_e_matriciale.md#st_area)
* [ST_LENGTH()](14_mondo_geospatial_e_matriciale.md#st_length)
* [SIN()](14_mondo_geospatial_e_matriciale.md#sin)
* [COS()](14_mondo_geospatial_e_matriciale.md#cos)
* [TAN()](14_mondo_geospatial_e_matriciale.md#tan)

---

## [15_MONDO_DI_UTILITÀ_VARIE](15_mondo_di_utilità_varie.md)

* [CAST()](15_mondo_di_utilità_varie.md#cast)
* [CONVERT()](15_mondo_di_utilità_varie.md#convert)
* [COALESCE()](15_mondo_di_utilità_varie.md#coalesce-2)
* [NULLIF()](15_mondo_di_utilità_varie.md#nullif-2)
* [ISNULL()](15_mondo_di_utilità_varie.md#isnull)
* [IFNULL()](15_mondo_di_utilità_varie.md#ifnull-1)
* [SESSION_USER()](15_mondo_di_utilità_varie.md#session_user)
* [CURRENT_USER()](15_mondo_di_utilità_varie.md#current_user)
* [DATABASE()](15_mondo_di_utilità_varie.md#database)
* [SCHEMA()](15_mondo_di_utilità_varie.md#schema)
* [VERSION()](15_mondo_di_utilità_varie.md#version)
