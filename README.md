# BE_U1_S3_G1

_Punto 1_:
SELECT \* FROM client
WHERE nome = 'Mario'

_Punto 2_:
SELECT nome, cognome FROM client
WHERE anno_di_nascita = 1982

_Punto 3_:
SELECT numero_fattura FROM fattura
WHERE iva = 20

_Punto 4_:
SELECT \* FROM prodotto
WHERE EXTRACT(YEAR from prodotto.data_attivazione) = 2017

_Punto 5_:
SELECT \*
FROM fattura
INNER JOIN client ON fattura.id_cliente = client.numero_cliente
WHERE importo < 1000

_Punto 6_:
SELECT numero_fattura, importo, iva, data_fattura
FROM fattura
JOIN fornitore
ON fattura.numero_fornitore = fornitore.numero_fornitore

_Punto 7_:
SELECT EXTRACT(YEAR from fattura.data_fattura) as anno, COUNT(\*) FROM fattura
WHERE iva = 20
GROUP BY EXTRACT(YEAR from fattura.data_fattura)

_Punto 8_:
SELECT EXTRACT(YEAR FROM data_fattura), SUM(importo) as importo_totale, COUNT(\*) as numTot_fatture
FROM fattura
GROUP BY EXTRACT(YEAR FROM data_fattura)

_Punto 9 (extra)_:
SELECT EXTRACT(YEAR FROM data_fattura) AS anno
FROM fattura
WHERE tipologia = 'A'
GROUP BY anno
HAVING COUNT(\*) > 2

_Punto 10 (extra)_:
SELECT client.regione_residenza, SUM(fattura.importo) AS totale_importo
FROM fattura
JOIN client ON fattura.id_cliente = client.numero_cliente
GROUP BY client.regione_residenza

_Punto 11 (extra)_:
SELECT COUNT(DISTINCT c.numero_cliente) AS numero_clienti
FROM client c
JOIN fattura f ON c.numero_cliente = f.id_cliente
WHERE c.anno_di_nascita = 1980 AND f.importo > 50;
