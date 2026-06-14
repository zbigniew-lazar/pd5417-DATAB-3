# pd5417-DATAB-3

Ćwiczenie DATAB_3 – import i eksport danych CSV z wykorzystaniem MySQL uruchomionego w kontenerze Docker.

## Pliki wejściowe

- DATAB_3_patients.csv
- DATAB_3_tests.csv

## Pliki wynikowe

- blood_sugar_results.csv
- avg_blood_sugar_results.csv
- total_tests_results.csv

## Struktura bazy danych

### patients

| Kolumna | Typ |
|----------|----------|
| patient_id | INT |
| name | VARCHAR(100) |
| age | INT |
| gender | CHAR(1) |

### tests

| Kolumna | Typ |
|----------|----------|
| test_id | INT |
| patient_id | INT |
| test_name | VARCHAR(100) |
| result | DECIMAL(5,2) |
| test_date | DATE |

## Wykorzystane technologie

- Docker
- MySQL
- Git
- GitHub

## Wykonane operacje

1. Utworzenie kontenera MySQL.
2. Skopiowanie plików CSV do kontenera.
3. Utworzenie tabel `patients` i `tests`.
4. Import danych z plików CSV.
5. Wykonanie zapytań SQL.
6. Eksport wyników do plików CSV.
7. Publikacja wyników w repozytorium GitHub.

## Autor

Zbigniew Lazar (pd5417)
