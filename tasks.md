# ```SQL Aufgaben

## Aufgabe 1: INNER JOIN
Frage: Liste alle Mitarbeiter (Vorname, Nachname) und den Namen ihrer Abteilung auf.

Lerneffekt: Mitarbeiter ohne Abteilung (Charlie) verschwinden aus dem Ergebnis.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT m.vorname, m.nachname, a.name AS abteilung
FROM mitarbeiter m
INNER JOIN abteilungen a ON m.abteilung_id = a.id;
```
</details>

## Aufgabe 2: LEFT JOIN
Frage: Liste alle Mitarbeiter auf, inklusive ihrer Abteilung. Wenn sie keiner Abteilung zugeordnet sind, soll dort NULL stehen.

Lerneffekt: Du siehst Charlie, auch wenn er keine Abteilung hat.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT m.vorname, m.nachname, a.name AS abteilung
FROM mitarbeiter m
LEFT JOIN abteilungen a ON m.abteilung_id = a.id;
```
</details>

## Aufgabe 3: RIGHT JOIN
Frage: Liste alle Abteilungen auf und die Namen der Mitarbeiter, die darin arbeiten. Auch Abteilungen ohne Mitarbeiter sollen erscheinen.

Lerneffekt: Die Abteilung "Forschung" erscheint, obwohl niemand dort arbeitet.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT a.name AS abteilung, m.vorname, m.nachname
FROM mitarbeiter m
RIGHT JOIN abteilungen a ON m.abteilung_id = a.id;
```
</details>

## Aufgabe 4: Mehrfache Joins (Complex)
Frage: Wer arbeitet an welchem Projekt? Zeige Vorname, Nachname und Projektname.

Lerneffekt: Verknüpfung über drei Tabellen hinweg.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT m.vorname, m.nachname, p.projekt_name
FROM mitarbeiter m
JOIN mitarbeiter_projekte mp ON m.id = mp.mitarbeiter_id
JOIN projekte p ON mp.projekt_id = p.id;
```
</details>

## Aufgabe 5: Der "Self-Join" (Hierarchie)
Frage: Liste alle Mitarbeiter auf und daneben den Namen ihres jeweiligen Managers.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT 
    m.nachname AS Mitarbeiter, 
    v.nachname AS Vorgesetzter
FROM mitarbeiter m
LEFT JOIN mitarbeiter v ON m.manager_id = v.id;
```
</details>

## Aufgabe 6: Die 1:1 Beziehung & NULL-Handling
Frage: Zeige alle Mitarbeiter, ihre Adresse und ihre Telefonnummer. Wer keine Details hinterlegt hat, soll mit "Keine Daten" markiert werden (Tipp: COALESCE).

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT 
    m.vorname, 
    m.nachname, 
    COALESCE(d.adresse, 'Keine Daten') AS Adresse
FROM mitarbeiter m
LEFT JOIN mitarbeiter_details d ON m.id = d.mitarbeiter_id;
```
</details>

## Aufgabe 7: Die 4-Tabellen-Kette
Frage: Gib eine Liste aus: Mitarbeiter-Name, Abteilungs-Name und die Stadt des Standorts.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT m.vorname, m.nachname, a.name AS Abteilung, s.stadt
FROM mitarbeiter m
JOIN abteilungen a ON m.abteilung_id = a.id
JOIN standorte s ON a.standort_id = s.id;
```
</details>

## Aufgabe 8: Aggregation über Joins
Frage: Wie viel Gehalt zahlt jede Stadt insgesamt aus? (Standort-Stadt und Summe Gehalt).

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT s.stadt, SUM(m.gehalt) AS Gesamtgehalt
FROM standorte s
JOIN abteilungen a ON s.id = a.standort_id
JOIN mitarbeiter m ON a.id = m.abteilung_id
GROUP BY s.stadt;
```
</details>

## Aufgabe 9: "Wer hat was?" (Hardware-Check)
Frage: Liste alle Mitarbeiter auf, die keine Hardware (Laptop/Handy) vom Unternehmen erhalten haben.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT m.vorname, m.nachname
FROM mitarbeiter m
LEFT JOIN hardware h ON m.id = h.besitzer_id
WHERE h.id IS NULL;
```
</details>

## Aufgabe 10: Der "Double-Blind" Join
Frage: Finde alle Abteilungen, die keinem Standort zugeordnet sind, UND alle Standorte, die keine Abteilung haben.

Tipp: Nutze UNION, um einen Full Outer Join zu simulieren.

## Aufgabe 11: Non-Equi Join (Gehaltsklassen)
Frage: Liste alle Mitarbeiter auf (Vorname, Nachname, Gehalt) und zeige ihre Gehaltsstufe (A, B, C...) an, indem du das Gehalt gegen die min und max Werte der Tabelle gehaltsstufen prüfst.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT m.vorname, m.nachname, m.gehalt, g.stufe
FROM mitarbeiter m
JOIN gehaltsstufen g ON m.gehalt BETWEEN g.min_gehalt AND g.max_gehalt;
```
</details>

## Aufgabe 12: N:M Aggregation mit Filter
Frage: Welche Projekte haben ein Budget von über 50.000€? Liste Projekttitel und die Anzahl der Mitarbeiter auf, die daran arbeiten.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT p.titel, COUNT(mp.mitarbeiter_id) AS team_groesse
FROM projekte p
LEFT JOIN mitarbeiter_projekte mp ON p.id = mp.projekt_id
WHERE p.budget > 50000
GROUP BY p.titel;
```
</details>

## Aufgabe 13: Die Hardware-Inventur (Mehrfach-Filter)
Frage: Wir brauchen eine Liste aller Mitarbeiter aus der Abteilung 'IT-Services', die kein Firmenhandy besitzen.

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT m.vorname, m.nachname
FROM mitarbeiter m
JOIN abteilungen a ON m.abteilung_id = a.id
LEFT JOIN hardware h ON m.id = h.besitzer_id AND h.typ = 'Handy'
WHERE a.name = 'IT-Services' AND h.id IS NULL;
```
</details>

## Aufgabe 14: Die komplette Hierarchie-Kette
Frage: Erstelle eine Liste: "Mitarbeiter X wird geführt von Manager Y, welcher in der Stadt Z sitzt."

<details> <summary>Lösung anzeigen</summary>

```SQL
SELECT 
    CONCAT(m.vorname, ' ', m.nachname) AS Angestellter,
    CONCAT(v.vorname, ' ', v.nachname) AS Vorgesetzter,
    s.stadt AS Standort_Vorgesetzter
FROM mitarbeiter m
JOIN mitarbeiter v ON m.manager_id = v.id
JOIN abteilungen a ON v.abteilung_id = a.id
JOIN standorte s ON a.standort_id = s.id;
```
</details>