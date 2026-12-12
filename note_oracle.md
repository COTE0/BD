# Ściągawka i glosariusz SQL (PostgreSQL + Oracle) na kolokwium z Baz Danych

Niniejsze opracowanie zbiera w jednym miejscu zasady organizacyjne kolokwiów, komendy terminala `psql` (PostgreSQL) oraz `SQL*Plus` (Oracle) do sprawnego ładowania plików z definicjami tabel i danymi testowymi, kompletny glosariusz składni z zaznaczeniem różnic między obydwoma silnikami oraz gotowe szablony zapytań odpowiadające wszystkim schematom zadań z dotychczasowych klasówek i mikroprojektów. Materiał został przygotowany z myślą o szybkim wyszukiwaniu i adaptacji kodu w trakcie 90- lub 120-minutowego egzaminu praktycznego.

---

## 1. Zasady kolokwium i szybkie uruchamianie skryptów `.sql` (`psql` oraz `SQL*Plus`)

Zanim zaczniesz pisać zapytania, warto uporządkować kwestie formalne oraz środowisko pracy w terminalu, ponieważ błędy techniczne przy oddawaniu plików lub ładowaniu danych potrafią odebrać cenny czas.

### Zasady formalne z dotychczasowych klasówek

Na podstawie regulaminów klasówek z lat 2019/2020, 2023/24 oraz kolokwium z zagadkami obowiązują stałe reguły dotyczące oddawania i oceniania rozwiązań.

- **Czas trwania:** Na rozwiązanie 5–6 zadań przewidziano 90 minut (klasówki z 2019/2020) lub 120 minut (klasówka z 2023/24 oraz kolos o zagadkach).
- **Dozwolone pomoce:** Możesz korzystać z dowolnych materiałów dydaktycznych oraz z internetu, natomiast kategorycznie zabronione jest porozumiewanie się z innymi osobami oraz używanie narzędzi potrafiących generować zapytania SQL.
- **Format oddawania na Moodle:** Każde zapytanie oddaje się w osobnym zadaniu na platformie Moodle (w wybranej wersji dla bazy Postgres albo Oracle — należy użyć wersji zadania odpowiadającej wybranej bazie), jako wykonywalny plik `.sql` (w starszych edycjach nazywany wprost `i.sql`).
- **Wymagany nagłówek w komentarzu:** W każdym pliku należy umieścić komentarz (zaczynający się od `--`) z imieniem, nazwiskiem, numerem indeksu, grupą laboratoryjną, numerem zadania oraz wskazaniem wybranej bazy (`Postgres` albo `Oracle`).
- **Ocenianie i styl:** Zadania punktowane są w skali 0–4 lub 0–5 punktów; za brzydkie lub nieefektywne sformułowanie zapytania prowadzący mogą odjąć 1 punkt, a w komentarzach do mikroprojektów zwracano także uwagę na spójność językową aliasów (niemieszanie polskiego z angielskim, np. unikanie mieszania nazw typu `autor` i `dist`).
- **Dane testowe to tylko przykład:** Pliki z `CREATE TABLE` i `INSERT` służą wyłącznie do lokalnego testowania — oddawane zapytanie musi działać dla dowolnych danych zgodnych ze specyfikacją tabel i nie może zawierać instrukcji tworzących ani kasujących tabele.

### Praca w `psql` (PostgreSQL) i `SQL*Plus` (Oracle) w laboratorium

W materiałach z Lab 1 opisano pracę w terminalowym kliencie Oracle (`SQL*Plus`), a w treści mikroprojektów wskazano analogiczne uruchamianie skryptów w bazie Postgres. Poniższa tabela zestawia najważniejsze polecenia dla obu środowisk, aby można było błyskawicznie załadować pliki z danymi i przetestować rozwiązania.

| Czynność w laboratorium | PostgreSQL (`psql`) | Oracle (`SQL*Plus`) | Uwagi praktyczne |
| --- | --- | --- | --- |
| Uruchomienie klienta z historią poleceń | `psql -d nazwa_bazy` (lub `rlwrap psql ...`) | `rlwrap -ir sqlplus` | W Oracle'u `rlwrap -ir` jest kluczowe, bo daje strzałkę w górę, `TAB` i `CTRL-R` (Lab 1). |
| Logowanie na własnym komputerze | SSH / X2GO na komputer w labie | SSH / X2GO na lab lub `students.mimuw.edu.pl` | W Oracle'u login to login pocztowy (np. `ab123456`), początkowe hasło `x` (przy zmianie bez `@`, `.` i spacji). |
| Jednorazowe odpalenie pliku z terminala | `psql -d nazwa_bazy -f dane.sql` | `sqlplus ... @dane.sql` | Najszybszy sposób załadowania `CREATE` i `INSERT`. |
| Zatrzymanie skryptu na pierwszym błędzie | `psql -v ON_ERROR_STOP=1 -f zad1.sql` | — | W `psql` od razu wskazuje numer linii z błędem. |
| Wczytanie pliku wewnątrz sesji | `\i dane.sql` | `@dane.sql` (lub `@dane`) | W Oracle'u plik musi być w katalogu uruchomienia `sqlplus`; rozszerzenie `.sql` można pominąć. |
| Lista wszystkich tabel w bazie | `\dt` | `SELECT table_name FROM user_tables;` | Sprawdzenie, jakie tabele są już utworzone. |
| Opis kolumn i typów danej tabeli | `\d nazwa_tabeli` | `desc nazwa_tabeli` | Szybki podgląd nazw kolumn i typów. |
| Czytelne wyświetlanie szerokich tabel | `\x auto` | `set linesize 200` | Zapobiega zawijaniu się wierszy w terminalu. |
| Pomiar czasu / czyszczenie ekranu | `\timing` / `\! clear` | `clear screen` / `help komenda` | W Oracle'u można też wywołać powłokę przez `host` (wyjście: `exit` lub `CTRL-D`). |
| Wyjście z klienta | `\q` | `quit` lub `exit` | Zamknięcie sesji. |

> **Pułapka ze znakiem `&` w Oracle (`SQL*Plus`):** W przeciwieństwie do `psql`, klient `SQL*Plus` traktuje znak `&` wewnątrz zapytań lub napisów w `INSERT` jako początek zmiennej podstawienia i pyta o wartość z klawiatury (co było przyczyną utraty punktów w Mikroprojekcie 1). Jeśli uruchamiasz skrypty w Oracle'u, pamiętaj o tej różnicy przy testowaniu plików z danymi.

---

## 2. Glosariusz składni: PostgreSQL i różnice w Oracle

Znajomość kolejności wykonywania klauzul oraz różnic między PostgreSQL a Oracle pozwala uniknąć najczęstszych błędów składniowych i logicznych — zarówno przy pisaniu od zera, jak i przy ewentualnym przenoszeniu zapytania między silnikami.

### Zestawienie najważniejszych różnic: PostgreSQL vs Oracle

Zanim przejdziesz do szczegółowych przykładów, poniższa tabela zbiera w jednym miejscu wszystkie konstrukcje, w których składnia PostgreSQL różni się od Oracle'a w zakresie materiału z wykładów i laboratoriów.

| Element składni | PostgreSQL | Oracle |
| --- | --- | --- |
| Zapytanie bez tabeli (np. wyliczenie stałej) | `SELECT 1;` | `SELECT 1 FROM DUAL;` |
| Typy danych z Lab 1 | `INTEGER`, `NUMERIC`, `VARCHAR`, `DATE` | `NUMBER(n,k)`, `CHAR(n)`, `VARCHAR2(n)`, `DATE`, `LONG` (długi napis!) |
| Różnica zbiorów | `EXCEPT` | `MINUS` |
| Alias podzapytania w `FROM` | `(SELECT ...) AS alias` (alias wymagany) | `(SELECT ...) alias` (bez słowa `AS` przy aliasach tabel!) |
| Warunkowe zliczanie w grupie | `COUNT(*) FILTER (WHERE warunek)` lub `SUM(CASE ...)` | Tylko `SUM(CASE WHEN warunek THEN 1 ELSE 0 END)` (brak `FILTER`) |
| Dzielenie liczb całkowitych | `1 / 2` daje `0` (użyj `1.0 * a / b` lub `a::numeric`) | `1 / 2` w typie `NUMBER` daje `0.5` |
| Rzutowanie typów | `a::numeric` lub `CAST(a AS numeric)` | `CAST(a AS NUMBER)` |
| Łączenie napisów | `a \|\| b` lub `CONCAT(a, b)` | `a \|\| b` |
| Dopasowanie bez wielkości liter | `ILIKE` | `LOWER(kol) LIKE LOWER(wzorzec)` |
| Rekurencja w `WITH` | `WITH RECURSIVE nazwa(...) AS (...)` (słowo `RECURSIVE` obowiązkowe) | `WITH nazwa(...) AS (...)` (bez słowa `RECURSIVE`!) |
| Rekurencja drzewiasta i cykle | Tylko `WITH RECURSIVE` (+ `UNION` lub `ARRAY`) | `CONNECT BY [NOCYCLE] PRIOR ...` lub `WITH` + `CYCLE ... SET ... TO 1 DEFAULT 0` |

### Kolejność wykonywania zapytania (logiczna kolejność ewaluacji)

Zgodnie z Lab 3 silnik bazy danych nie wykonuje zapytania w kolejności zapisu (`SELECT ... FROM ...`), lecz według ścisłego potoku operacji. To dlatego w klauzuli `WHERE` nie można odwoływać się do aliasów z `SELECT` ani do funkcji agregujących, a funkcje okienkowe działają dopiero po zgrupowaniu wierszy.

1. `FROM` i `JOIN` — połączenie tabel (iloczyn kartezjański + warunek `ON`).
2. `WHERE` — odfiltrowanie pojedynczych wierszy przed grupowaniem.
3. `GROUP BY` — podział pozostałych wierszy na grupy.
4. `HAVING` — odfiltrowanie całych grup na podstawie agregatów.
5. Funkcje okienkowe (`OVER`) — obliczenia na oknach z zachowaniem wierszy.
6. `SELECT` — wyliczenie docelowych kolumn i nadanie aliasów.
7. `DISTINCT` — usunięcie duplikatów z wyniku.
8. `ORDER BY` — posortowanie wyniku (tutaj działają już aliasy z `SELECT`).

### Filtrowanie wzorców, duplikaty oraz funkcje napisowe i matematyczne

W podstawowych zadaniach z Lab 1 często pojawiają się operatory zakresowe (`BETWEEN`, `IN`), dopasowywanie napisów (`LIKE` z `%` i `_`) oraz podstawowe funkcje tekstowe i liczbowe.

```sql
-- Usuwanie duplikatów (działa identycznie w Postgresie i Oracle'u)
SELECT DISTINCT skad FROM rejs;

-- Zakresy i wzorce tekstowe (% = dowolny ciąg, _ = dokładnie jeden znak)
SELECT * FROM statek WHERE ladownosc BETWEEN 500 AND 1000;
SELECT * FROM port WHERE nazwa LIKE 'G%';             -- wielkość liter ma znaczenie
SELECT * FROM port WHERE LOWER(nazwa) LIKE 'g%';      -- przenośne (Postgres + Oracle); w Postgresie też ILIKE

-- Podstawowe funkcje napisowe i matematyczne (Lab 1)
SELECT
    nazwa || ' (' || ladownosc || ')' AS opis,        -- łączenie napisów (Postgres + Oracle)
    LOWER(nazwa)                       AS male,
    UPPER(nazwa)                       AS wielkie,
    SUBSTR(nazwa, 1, 3)                AS poczatek_oracle,  -- w Oracle SUBSTR; w Postgresie SUBSTRING(nazwa FROM 1 FOR 3)
    ABS(bilans)                        AS wartosc_bezwzgledna,
    ROUND(srednia, 2)                  AS zaokraglenie
FROM ...;
```

### Złączenia tabel i operacje na zbiorach

Lab 2 szczegółowo omawia mechanizm łączenia tabel oraz pułapki związane z gubieniem wierszy bez dopasowania. Pamiętaj o różnicy w nazwie operatora różnicy zbiorów (`EXCEPT` w Postgresie vs `MINUS` w Oracle'u) oraz o ostrożności przy `NATURAL JOIN`.

```sql
-- Złączenie wewnętrzne (odrzuca wiersze bez pary)
SELECT a.id, b.nazwa FROM tabela_a a JOIN tabela_b b ON a.b_id = b.id;

-- Złączenie lewostronne (zachowuje wszystkie wiersze z lewej tabeli; brak pary daje NULL)
SELECT p.name, c.solved
FROM Player p
LEFT JOIN Challenge c ON p.name = c.receiver AND c.solved IS NOT NULL;
-- UWAGA: warunek na prawą tabelę (c.solved IS NOT NULL) musi być w ON, a nie w WHERE!
-- Umieszczenie go w WHERE zamieniłoby LEFT JOIN w zwykły JOIN.

-- Operacje na zbiorach (zgodna liczba i typy kolumn; domyślnie usuwają duplikaty)
SELECT id FROM zbior_a  UNION     SELECT id FROM zbior_b;  -- suma bez duplikatów
SELECT id FROM zbior_a  UNION ALL SELECT id FROM zbior_b;  -- suma z duplikatami (szybsza!)
SELECT id FROM zbior_a  INTERSECT SELECT id FROM zbior_b;  -- część wspólna
SELECT id FROM zbior_a  EXCEPT    SELECT id FROM zbior_b;  -- różnica w PostgreSQL
SELECT id FROM zbior_a  MINUS     SELECT id FROM zbior_b;  -- różnica w Oracle (Lab 2)
```

> **Pułapka `NATURAL JOIN` (Lab 2):** Choć `NATURAL JOIN` automatycznie łączy po kolumnach o tej samej nazwie, w Lab 2 ostrzegano wprost, że Oracle przy bardziej skomplikowanych zapytaniach potrafi nie znaleźć kolumn o takich samych nazwach podczas optymalizacji. W zadaniach kolosowych zawsze bezpieczniej pisać jawnie `JOIN ... ON ...`.

### Podzapytania, `IN`, `ANY`, `ALL` oraz `EXISTS`

Podzapytania pozwalają zagnieżdżać logikę w `SELECT`, `FROM` i `WHERE`. W Oracle'u pamiętaj o dwóch ważnych szczegółach: w `FROM` nie piszemy słowa `AS` przed aliasem podzapytania, a w `NOT IN` w obu bazach obecność choćby jednego `NULL`-a niszczy cały wynik.

```sql
-- Podzapytanie skalarne (zwraca 1 wiersz i 1 kolumnę)
SELECT * FROM statek WHERE ladownosc > (SELECT AVG(ladownosc) FROM statek);

-- Podzapytanie w FROM (tabela pochodna)
-- W Postgresie alias może mieć AS lub nie; w Oracle'u BEZ słowa AS!
SELECT nazwa FROM (SELECT nazwa, ladownosc FROM statek WHERE ladownosc > 100) duze_statki;

-- Pułapka NOT IN z NULL-em: jeśli podzapytanie zwróci choć jednego NULL-a, cały NOT IN da UNKNOWN (0 wierszy!)
-- Zamiast NOT IN zawsze bezpieczniej używać NOT EXISTS:
SELECT p.id FROM Puzzle p
WHERE NOT EXISTS (
    SELECT 1 FROM Challenge c WHERE c.puzzle = p.id
);

-- ANY / ALL (porównanie z dowolnym lub każdym elementem z podzapytania)
SELECT * FROM statek WHERE ladownosc >= ALL (SELECT ladownosc FROM statek);
```

### Obsługa `NULL`, rzutowanie typów i wyrażenia warunkowe

W zadaniach obliczeniowych na kolosach (bilanse, średnie, dzielenie punktów czy różnice dat) kluczowe jest pilnowanie `NULL`-i oraz unikanie dzielenia całkowitoliczbowego w PostgreSQL (`1 / 2 = 0`). Konstrukcja `1.0 * a / b` działa poprawnie i identycznie zarówno w PostgreSQL, jak i w Oracle'u.

```sql
-- Zastąpienie NULL-a wartością domyślną (COALESCE działa w Postgresie i Oracle'u — Lab 3)
SELECT COALESCE(SUM(ilosc), 0) FROM manifest;

-- Zamiana konkretnej wartości na NULL (ochrona przed dzieleniem przez zero!)
SELECT suma / NULLIF(liczba, 0) FROM statystyki;

-- Wyrażenie warunkowe CASE (zawsze warto podać ELSE, inaczej zwraca NULL)
SELECT nazwa,
       CASE
           WHEN ladownosc >= 1000 THEN 'duzy'
           WHEN ladownosc >= 500  THEN 'sredni'
           ELSE 'maly'
       END AS kategoria
FROM statek;

-- Bezpieczne dzielenie zmiennoprzecinkowe (działa w Postgresie i Oracle'u)
SELECT 1.0 * a / b FROM dane;
SELECT CAST(a AS NUMERIC) / b FROM dane;  -- w Oracle również CAST(a AS NUMBER) / b
```

### Agregacja, `HAVING` oraz warunkowe zliczanie i sumowanie

Lab 3 przypomina pięć podstawowych funkcji agregujących (`COUNT`, `MIN`, `MAX`, `SUM`, `AVG`), które poza `COUNT(*)` automatycznie ignorują wartości `NULL`. W zadaniach kolosowych bardzo często trzeba jednak policzyć lub zsumować tylko wiersze spełniające dodatkowy warunek w ramach jednej grupy.

```sql
-- Podstawowe rozróżnienie COUNT (identyczne w obu bazach)
SELECT
    COUNT(*)                AS wszystkie_wiersze,
    COUNT(solved)           AS wiersze_z_niepustym_solved,
    COUNT(DISTINCT sender)  AS unikalni_nadawcy
FROM Challenge;

-- Warunkowe zliczanie i sumowanie: wariant natywny PostgreSQL (FILTER)
SELECT
    statek,
    COUNT(*)                                           AS liczba_rejsow,
    COUNT(*) FILTER (WHERE masa <= 0.5 * ladownosc)    AS rejsy_do_polowy,
    SUM(ilosc) FILTER (WHERE dokad = 'Gdansk')         AS przywiezione_do_gdanska
FROM ...
GROUP BY statek;

-- Warunkowe zliczanie uniwersalne (CASE wewnątrz SUM/AVG — działa w Postgresie ORAZ w Oracle'u!)
SELECT
    statek,
    SUM(CASE WHEN masa <= 0.5 * ladownosc THEN 1 ELSE 0 END)     AS rejsy_do_polowy,
    AVG(CASE WHEN masa <= 0.5 * ladownosc THEN 1.0 ELSE 0.0 END) AS ulamek_rejsow
FROM ...
GROUP BY statek
HAVING SUM(CASE WHEN masa <= 0.5 * ladownosc THEN 1 ELSE 0 END) * 2 >= COUNT(*);
```

> Zauważ, że zapis `SUM(CASE WHEN ... THEN 1 ELSE 0 END) * 2 >= COUNT(*)` w `HAVING` działa identycznie w obu bazach i pozwala uniknąć problemów z dzieleniem całkowitoliczbowym oraz błędami zaokrągleń przy sprawdzaniu warunku „co najmniej połowa”.

### Funkcje okienkowe (`OVER`, `PARTITION BY`, ramki `ROWS`)

Funkcje okienkowe z Lab 3 działają w standardowy sposób w obu silnikach i pozwalają liczyć agregaty, rankingi oraz wartości z sąsiednich wierszy bez zwijania tabeli przez `GROUP BY`. Warto pamiętać o jawnej ramce `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` przy sumach prefiksowych (szczególnie przy remisach w `ORDER BY`).

| Funkcja okienkowa | Działanie | Typowe zastosowanie na kolosie |
| --- | --- | --- |
| `ROW_NUMBER() OVER (...)` | Unikalny numer wiersza `1, 2, 3, ...` | Wybór Top-N w grupie (Mikroprojekt 3, top 3 towary) oraz trik „wysp” (*Gaps and Islands*). |
| `RANK()` / `DENSE_RANK()` | Ranking z lukami (`1, 1, 3`) lub bez luk (`1, 1, 2`) | Wybór wszystkich remisowych elementów z czołówki. |
| `LAG(kol, 1) OVER (...)` | Wartość z poprzedniego wiersza w oknie | Porównanie kolejnego rejsu z poprzednim (Klasówka 2023/24 zad. 1). |
| `LEAD(kol, 1) OVER (...)` | Wartość z następnego wiersza w oknie | Następnik na liście posortowanej wg pensji (Lab 3 zad. 2.3). |
| `SUM(x) OVER (...)` | Suma w oknie lub suma prefiksowa | Maksimum równoczesnych zdarzeń (*sweep-line*) i kontrola sumy częściowej. |

```sql
-- Suma prefiksowa (kluczowe: ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
SELECT
    czas,
    delta,
    SUM(delta) OVER (
        PARTITION BY obiekt_id
        ORDER BY czas, priorytet_zdarzenia
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS stan_biezacy
FROM zdarzenia;
```

### Daty, przedziały czasowe i sortowanie z `NULL`

Zarówno w PostgreSQL, jak i w Oracle'u odjęcie dwóch wartości typu `DATE` (`koniec - poczatek`) zwraca różnicę w dniach (w Postgresie jest to liczba całkowita dni, a w Oracle'u liczba dni wraz z ewentualną częścią ułamkową, jeśli kolumna przechowuje również godzinę — stąd w Lab 1 zwracano uwagę na obecność godziny w `DATE`).

```sql
-- Różnica dat w dniach (+1 gdy liczymy włącznie, jak w kolosie z zagadkami zad. 1)
SELECT (solved - received) + 1 AS czas_rozwiazania FROM Challenge;

-- Wyciąganie roku z daty (działa w Postgresie i Oracle'u, przydatne przy Mikroprojekcie 1)
SELECT * FROM Praca WHERE EXTRACT(YEAR FROM data_wydania) = 2020;

-- Sortowanie z kontrolą miejsca wartości NULL (działa w Postgresie i Oracle'u)
SELECT * FROM wynik ORDER BY wartosc DESC NULLS LAST;
```

---

## 3. Kompendium rekurencji: `WITH RECURSIVE` (Postgres) vs `CONNECT BY` i `WITH` (Oracle)

Rekurencja pojawia się na każdym kolosie w zadaniach 4–6 oraz w Mikroprojekcie 4. PostgreSQL obsługuje wyłącznie `WITH RECURSIVE`, natomiast Oracle (Lab 4) oferuje zarówno specyficzną składnię `CONNECT BY`, jak i standardowe CTE rekurencyjne — jednak z kilkoma istotnymi różnicami składniowymi.

### Różnice w `WITH` rekurencyjnym między PostgreSQL a Oracle

W PostgreSQL słowo kluczowe `RECURSIVE` jest obowiązkowe (`WITH RECURSIVE nazwa(...) AS (...)`), podczas gdy w Oracle'u słowo `RECURSIVE` jest zabronione i piszemy samo `WITH nazwa(...) AS (...)` (zob. Lab 4). Dodatkowo w Oracle'u w samym `WITH` nie można użyć tablic `ARRAY[...]` tak jak w Postgresie, za to dostępna jest wbudowana klauzula `CYCLE`.

```sql
-- WERSJA POSTGRESQL (słowo RECURSIVE obowiązkowe):
WITH RECURSIVE t(liczba) AS (
    SELECT 1
    UNION ALL
    SELECT liczba + 1 FROM t WHERE liczba < 100
)
SELECT SUM(liczba) FROM t;

-- WERSJA ORACLE (BEZ słowa RECURSIVE oraz z FROM DUAL w kroku bazowym — Lab 4):
WITH t(liczba) AS (
    SELECT 1 FROM DUAL
    UNION ALL
    SELECT liczba + 1 FROM t WHERE liczba < 100
)
SELECT SUM(liczba) FROM t;
```

### Ochrona przed cyklami w grafach (Postgres vs Oracle)

Jeśli graf zawiera cykle (np. wzajemne cytowania, połączenia morskie między portami albo współautorstwo w Mikroprojekcie 4), nieograniczone `UNION ALL` zapętli się w nieskończoność.

- **W PostgreSQL:**
  1. **`UNION` zamiast `UNION ALL`:** przy samym domknięciu przechodnim (osiągalności) automatycznie eliminuje już odwiedzone pary i zatrzymuje rekurencję. Nie nadaje się, gdy w wierszu trzymasz rosnący licznik `krok + 1`.
  2. **Tablica odwiedzonych `ARRAY[...]`:** w kroku bazowym `ARRAY[start]`, w rekurencyjnym `WHERE NOT (nastepny = ANY(sciezka))` i `sciezka || nastepny`. Najbardziej uniwersalne rozwiązanie na kolosa w Postgresie.
  3. **Limit kroków liczbą wierzchołków:** `krok < (SELECT COUNT(*) FROM wierzcholki)` (działa w obu bazach, ale jest wolniejsze przy grafach z cyklami).
- **W Oracle'u (Lab 4):**
  1. **Klauzula `CYCLE` w `WITH`:** dopisana zaraz po zamknięciu nawiasu CTE: `CYCLE src, tgt SET cycle_found TO 1 DEFAULT 0`. Oracle sam wykrywa powtórzenie wartości kolumn u przodka, ustawia `cycle_found = 1` i nie rozwija dalej tej gałęzi.
  2. **Słowo `NOCYCLE` w `CONNECT BY`:** bez niego Oracle przerywa zapytanie błędem po napotkaniu cyklu.

### Składnia `CONNECT BY` (tylko Oracle — Lab 4)

Do prostych drzew i hierarchii w Oracle'u często najkrótszym rozwiązaniem jest `CONNECT BY`. Pamiętaj, że `PRIOR` oznacza wiersz „ojca” (poprzedni krok), a nazwa kolumny bez `PRIOR` — wiersz „syna” (kolejny krok).

```sql
-- Wypisanie podwładnych od korzenia (KINGa) wraz z głębokością i imieniem szefa (Lab 4)
SELECT
    empno,
    ename,
    PRIOR ename           AS mgr_ename,
    LEVEL                 AS glebokosc,
    CONNECT_BY_ROOT ename AS korzen
FROM emp
START WITH mgr IS NULL
CONNECT BY NOCYCLE PRIOR empno = mgr;
```

---

## 4. Gotowe wzorce i templatki na zadania kolosowe (Postgres + Oracle)

Poniższe siedem szablonów odpowiada bezpośrednio schematom z kolosów z lat 2019/2020 (wersje A i B), 2023/24, kolosa z zagadkami oraz mikroprojektów. Tam, gdzie składnia PostgreSQL i Oracle różni się, podano gotowe warianty dla obu baz.

### Wzorzec 1: Agregacja z `LEFT JOIN` i `COALESCE` (zliczanie, sumy, bilanse)

- **Kiedy używać:** Gdy wynik ma zawierać wszystkie obiekty z tabeli głównej (nawet bez żadnych powiązań w tabeli zależnej), przy zliczaniu bezpośrednich zależności albo przy liczeniu różnicy przychodów i rozchodów.
- **Zadania ze źródeł:** Bilans masowy portów (2023/24 zad. 2), średni czas gracza lub `NULL` (zagadki zad. 1), liczba bezpośrednich zależności/dopływów (2019/20 A/B zad. 1), projekty dłuższe niż osobodni i zbiorniki o średnim wypływie `>= 10` (2019/20 A/B zad. 2).

```sql
-- Działa identycznie w PostgreSQL oraz w Oracle'u!
-- Wariant A: proste zliczanie / średnia z zachowaniem braków jako NULL lub 0
SELECT
    g.id,
    COUNT(p.id_podrzedne) AS liczba_powiazan,   -- 0 jeśli brak (COUNT(kolumna) pomija NULL)
    AVG(p.wartosc)        AS srednia_lub_null   -- NULL jeśli brak dopasowań
FROM tabela_glowna g
LEFT JOIN tabela_podrzedna p ON p.glowna_id = g.id
GROUP BY g.id
ORDER BY liczba_powiazan DESC, g.id ASC;

-- Wariant B: bilans (wpływy minus wypływy) przy użyciu osobnych CTE
WITH wplywy AS (
    SELECT cel AS id, SUM(wartosc) AS suma_in
    FROM przeplywy
    GROUP BY cel
),
wyplywy AS (
    SELECT zrodlo AS id, SUM(wartosc) AS suma_out
    FROM przeplywy
    GROUP BY zrodlo
)
SELECT
    g.id,
    COALESCE(w_in.suma_in, 0) - COALESCE(w_out.suma_out, 0) AS bilans
FROM tabela_glowna g
LEFT JOIN wplywy w_in   ON w_in.id = g.id
LEFT JOIN wyplywy w_out ON w_out.id = g.id
ORDER BY bilans DESC;
```

### Wzorzec 2: Agregacja warstwowa, Top-N w grupie i udział warunkowy

- **Kiedy używać:** Gdy trzeba znaleźć maksimum z minimów (dwa poziomy grupowania), zsumować Top-K największych elementów dla każdego obiektu albo policzyć udział wierszy spełniających warunek w grupie.
- **Zadania ze źródeł:** Zagadki o maksymalnym z minimalnych czasów rozwiązania (zagadki zad. 2), statki z `>= 50%` rejsów o ładowności `<= 50%` (2023/24 zad. 3), rejsy gdzie 3 najcięższe towary stanowią `<= 50%` masy (2023/24 zad. 4), 4 najlepsze publikacje autora (Mikroprojekt 3).

```sql
-- Wariant A: Ekstremum z agregatu (działa w Postgresie i Oracle'u)
WITH statystyki AS (
    SELECT obiekt_id, MIN(wartosc) AS min_val
    FROM zdarzenia
    WHERE wartosc IS NOT NULL
    GROUP BY obiekt_id
)
SELECT obiekt_id
FROM statystyki
WHERE min_val = (SELECT MAX(min_val) FROM statystyki);

-- Wariant B: Top-K w każdej grupie (wersja uniwersalna Postgres + Oracle z CASE zamiast FILTER)
WITH ranking AS (
    SELECT
        grupa_id,
        wartosc,
        ROW_NUMBER() OVER (PARTITION BY grupa_id ORDER BY wartosc DESC) AS poz
    FROM pozycje
)
SELECT
    grupa_id,
    SUM(CASE WHEN poz <= 3 THEN wartosc ELSE 0 END) AS suma_top3,
    SUM(wartosc)                                    AS suma_calosc
FROM ranking
GROUP BY grupa_id
HAVING SUM(CASE WHEN poz <= 3 THEN wartosc ELSE 0 END) * 2 <= SUM(wartosc);

-- Wariant C: Udział warunkowy w grupie (wersja uniwersalna Postgres + Oracle z CASE zamiast FILTER)
WITH masy_rejsow AS (
    SELECT
        r.numer,
        r.statek,
        s.ladownosc,
        COALESCE(SUM(m.ilosc), 0) AS masa_ladunku
    FROM rejs r
    JOIN statek s ON s.nazwa = r.statek
    LEFT JOIN manifest m ON m.rejs = r.numer
    GROUP BY r.numer, r.statek, s.ladownosc
)
SELECT statek
FROM masy_rejsow
GROUP BY statek
HAVING SUM(CASE WHEN masa_ladunku * 2 <= ladownosc THEN 1 ELSE 0 END) * 2 >= COUNT(*)
ORDER BY SUM(masa_ladunku) DESC;
```

> **Uwaga składniowa:** W samym PostgreSQL wariant `COUNT(*) FILTER (WHERE ...)` i `SUM(wartosc) FILTER (WHERE ...)` jest krótszy, ale w Oracle'u nie zadziała. Zapis z `SUM(CASE WHEN ... THEN ... ELSE 0 END)` działa identycznie w obu bazach.

### Wzorzec 3: Kwantyfikatory ogólne („każdy”, „wyłącznie”, „żaden”)

- **Kiedy używać:** Gdy pytanie wymaga sprawdzenia warunku dla wszystkich elementów pewnego zbioru, wykluczenia obiektów mających jakiegokolwiek złego sąsiada („wyłącznie”) albo znalezienia elementów bez żadnych powiązań spełniających warunek („żaden”).
- **Zadania ze źródeł:** Zagadki rozwiązane przez każdego gracza poza autorem (zagadki zad. 3), niezrealizowane zadania bez niezrealizowanych poprzedników (2019/20 A zad. 4), zbiorniki przyjmujące wodę wyłącznie od zbiorników ściśle mniejszych (2019/20 B zad. 4).

```sql
-- Działa identycznie w PostgreSQL oraz w Oracle'u!
-- Wariant „KAŻDY”: obiekty X, dla których NIE ISTNIEJE element Y bez spełnienia warunku
SELECT p.id
FROM Puzzle p
WHERE NOT EXISTS (
    SELECT 1
    FROM Player pl
    WHERE pl.name <> p.author
      AND NOT EXISTS (
          SELECT 1
          FROM Challenge c
          WHERE c.puzzle = p.id
            AND c.receiver = pl.name
            AND c.solved IS NOT NULL
      )
);

-- Wariant „WYŁĄCZNIE” / „ŻADEN”: nie istnieje powiązanie łamiące warunek
-- Uwaga: jeśli zbiornik bez żadnych dopływów NIE powinien być liczony, dopisz EXISTS (...)
SELECT z.id
FROM zbiornik z
WHERE NOT EXISTS (
    SELECT 1
    FROM przeplywy p
    JOIN zbiornik z_src ON z_src.id = p.zrodlo
    WHERE p.cel = z.id
      AND z_src.pojemnosc >= z.pojemnosc
);
```

### Wzorzec 4: Porównywanie sąsiednich zdarzeń w czasie (`LAG` / `LEAD`)

- **Kiedy używać:** Gdy w chronologicznym ciągu zdarzeń jednego obiektu trzeba porównać wiersz bieżący z bezpośrednio poprzednim lub następnym (np. sprawdzenie ciągłości miejsca lub wykrycie luki czasowej).
- **Zadania ze źródeł:** Przypadki, gdy kolejny rejs statku zaczyna się w innym porcie niż skończył się poprzedni (2023/24 zad. 1), poprzednik i następnik na liście płac (Lab 3 zad. 2.3).

```sql
-- Działa identycznie w PostgreSQL oraz w Oracle'u!
WITH z_poprzednim AS (
    SELECT
        statek,
        skad,
        poczatek,
        LAG(dokad)  OVER (PARTITION BY statek ORDER BY poczatek) AS poprz_dokad,
        LAG(koniec) OVER (PARTITION BY statek ORDER BY poczatek) AS poprz_koniec
    FROM rejs
)
SELECT statek, poprz_dokad, poprz_koniec, skad, poczatek
FROM z_poprzednim
WHERE poprz_dokad IS NOT NULL
  AND poprz_dokad <> skad;
```

### Wzorzec 5: Równoczesne zdarzenia na przedziałach czasowych (*Sweep-line* / zamiatanie)

- **Kiedy używać:** Gdy masz przedziały `[poczatek, koniec]` i musisz wyznaczyć maksymalną liczbę aktywnych przedziałów w jednym momencie lub maksymalną sumę ich wartości w dowolnej chwili.
- **Zadania ze źródeł:** Maksymalna liczba pracowników pracujących jednocześnie nad projektem (2019/20 A zad. 3), maksymalna sumaryczna wartość równoczesnych wypływów ze zbiornika (2019/20 B zad. 3).

```sql
-- Działa identycznie w PostgreSQL oraz w Oracle'u!
WITH zdarzenia AS (
    SELECT grupa_id, poczatek AS czas, +wartosc AS delta, 1 AS typ
    FROM przedzialy
    UNION ALL
    SELECT grupa_id, koniec   AS czas, -wartosc AS delta, 0 AS typ
    FROM przedzialy
),
stany AS (
    SELECT
        grupa_id,
        SUM(delta) OVER (
            PARTITION BY grupa_id
            -- UWAGA na remisy czasowe!
            -- typ ASC (najpierw -wartosc, potem +wartosc): przedziały stykające się w punkcie NIE są równoczesne.
            -- typ DESC (najpierw +wartosc, potem -wartosc): przedziały stykające się w punkcie SĄ równoczesne.
            ORDER BY czas ASC, typ ASC
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS stan
    FROM zdarzenia
)
SELECT g.grupa_id, COALESCE(MAX(s.stan), 0) AS maks_rownoczesnych
FROM grupy g
LEFT JOIN stany s ON s.grupa_id = g.grupa_id
GROUP BY g.grupa_id;
```

### Wzorzec 6: Ciągi kolejnych dni (*Gaps and Islands* / wyspy i przerwy)

- **Kiedy używać:** Gdy trzeba znaleźć najdłuższy nieprzerwany ciąg kolejnych dni (lub kolejnych liczb całkowitych), w których obiekt spełnia określony warunek.
- **Zadania ze źródeł:** Najdłuższy ciąg kolejnych dni, w których gracz rozwiązał tego samego dnia wszystkie otrzymane wyzwania (kolos z zagadkami zad. 5).

```sql
-- Działa w PostgreSQL oraz w Oracle'u!
WITH dobre_dni AS (
    SELECT
        receiver AS gracz,
        received AS dzien
    FROM Challenge
    GROUP BY receiver, received
    HAVING COUNT(*) = COUNT(solved)
       AND MAX(solved) = received
),
wyspy AS (
    SELECT
        gracz,
        dzien - CAST(ROW_NUMBER() OVER (PARTITION BY gracz ORDER BY dzien) AS INT) AS grupa_wyspy
    FROM dobre_dni
),
dlugosci AS (
    SELECT gracz, COUNT(*) AS dlugosc
    FROM wyspy
    GROUP BY gracz, grupa_wyspy
)
SELECT p.name, COALESCE(MAX(d.dlugosc), 0) AS najdluzszy_ciag
FROM Player p
LEFT JOIN dlugosci d ON d.gracz = p.name
GROUP BY p.name;
```

### Wzorzec 7: Cztery warianty rekurencji na grafach (Postgres + Oracle)

Zadania rekurencyjne różnią się tym, czego szukamy w grafie. Poniżej znajdują się warianty dla PostgreSQL (`WITH RECURSIVE` + `ARRAY`) oraz ich dokładne odpowiedniki dla Oracle'a (`WITH` bez `RECURSIVE` + `CYCLE`).

#### 7a. Domknięcie przechodnie i najkrótsza odległość (BFS / liczba Erdősa)

- **Zadania ze źródeł:** Pośrednie i bezpośrednie zależności zadań/zbiorników (2019/20 A/B zad. 5) oraz liczba Michała Pilipczuka (Mikroprojekt 4).

```sql
-- POSTGRESQL: Domknięcie przechodnie (UNION zatrzymuje cykle)
WITH RECURSIVE domkniecie(start_id, cel_id) AS (
    SELECT zrodlo, cel FROM krawedzie
    UNION
    SELECT d.start_id, k.cel
    FROM domkniecie d
    JOIN krawedzie k ON k.zrodlo = d.cel_id
)
SELECT cel_id, COUNT(*) AS od_ilu_zalezy
FROM domkniecie
GROUP BY cel_id;

-- ORACLE: Domknięcie przechodnie (bez RECURSIVE, z klauzulą CYCLE z Lab 4!)
WITH domkniecie(start_id, cel_id) AS (
    SELECT zrodlo, cel FROM krawedzie
    UNION ALL
    SELECT d.start_id, k.cel
    FROM domkniecie d
    JOIN krawedzie k ON k.zrodlo = d.cel_id
) CYCLE start_id, cel_id SET cycle_found TO 1 DEFAULT 0
SELECT cel_id, COUNT(DISTINCT start_id) AS od_ilu_zalezy
FROM domkniecie
GROUP BY cel_id;
```

```sql
-- POSTGRESQL: Najkrótsza odległość od zadanego wierzchołka (z ochroną tablicą ARRAY)
WITH RECURSIVE bfs(wierzcholek, dystans, sciezka) AS (
    SELECT 'Pilipczuk Mi', 0, ARRAY['Pilipczuk Mi']::text[]
    UNION ALL
    SELECT k.sasiad, b.dystans + 1, b.sciezka || k.sasiad
    FROM bfs b
    JOIN krawedzie k ON k.wierzcholek = b.wierzcholek
    WHERE NOT (k.sasiad = ANY(b.sciezka))
)
SELECT wierzcholek, MIN(dystans) AS najkrotsza_odleglosc
FROM bfs
GROUP BY wierzcholek;

-- ORACLE: Najkrótsza odległość (bez RECURSIVE, z FROM DUAL i CYCLE pilnującym ścieżki)
WITH bfs(wierzcholek, dystans) AS (
    SELECT 'Pilipczuk Mi', 0 FROM DUAL
    UNION ALL
    SELECT k.sasiad, b.dystans + 1
    FROM bfs b
    JOIN krawedzie k ON k.wierzcholek = b.wierzcholek
) CYCLE wierzcholek SET cycle_found TO 1 DEFAULT 0
SELECT wierzcholek, MIN(dystans) AS najkrotsza_odleglosc
FROM bfs
WHERE cycle_found = 0
GROUP BY wierzcholek;
```

#### 7b. Najdłuższa ścieżka w grafie prostym

- **Zadania ze źródeł:** Najdłuższy ciąg wyzwań wykorzystujących tę samą zagadkę, gdzie odbiorca poprzedniego wyzwania jest nadawcą kolejnego (kolos z zagadkami zad. 4).

```sql
-- POSTGRESQL (ochrona przed cyklami przez ARRAY)
WITH RECURSIVE sciezki(zagadka, ostatni_gracz, dlugosc, odwiedzeni) AS (
    SELECT puzzle, receiver, 1, ARRAY[sender, receiver]::text[]
    FROM Challenge
    UNION ALL
    SELECT s.zagadka, c.receiver, s.dlugosc + 1, s.odwiedzeni || c.receiver
    FROM sciezki s
    JOIN Challenge c ON c.puzzle = s.zagadka AND c.sender = s.ostatni_gracz
    WHERE NOT (c.receiver = ANY(s.odwiedzeni))
)
SELECT COALESCE(MAX(dlugosc), 0) AS maks_dlugosc FROM sciezki;

-- ORACLE (start od unikalnych nadawców o długości 0, aby CYCLE wykrył też powrót do nadawcy początkowego)
WITH sciezki(zagadka, ostatni_gracz, dlugosc) AS (
    SELECT DISTINCT puzzle, sender, 0
    FROM Challenge
    UNION ALL
    SELECT s.zagadka, c.receiver, s.dlugosc + 1
    FROM sciezki s
    JOIN Challenge c ON c.puzzle = s.zagadka AND c.sender = s.ostatni_gracz
) CYCLE zagadka, ostatni_gracz SET cycle_found TO 1 DEFAULT 0
SELECT COALESCE(MAX(dlugosc), 0) AS maks_dlugosc
FROM sciezki
WHERE cycle_found = 0;
```

#### 7c. Propagacja z warunkiem czasowym (epidemia) i weryfikacja źródła

- **Zadania ze źródeł:** Czas infekcji portów od rejsu 111 (2023/24 zad. 5) oraz szukanie wszystkich możliwych rejsów-źródeł dla przypadków w rejsach 222, 333, 444 (2023/24 zad. 6*).

```sql
-- W PostgreSQL: WITH RECURSIVE; w Oracle'u: usuń słowo RECURSIVE (graf w czasie jest DAG-iem!)
WITH RECURSIVE zakazenia(zrodlo_rejs, port, czas_infekcji) AS (
    SELECT numer, dokad, koniec
    FROM rejs
    WHERE numer = 111
    UNION ALL
    SELECT z.zrodlo_rejs, r.dokad, r.koniec
    FROM zakazenia z
    JOIN rejs r
      ON r.skad = z.port
     AND r.poczatek > z.czas_infekcji
)
SELECT port, MIN(czas_infekcji) AS kiedy_zainfekowany
FROM zakazenia
GROUP BY port;
```

> Przy zadaniu 6* (szukanie źródła epidemii) do powyższej logiki dodajemy sprawdzenie dwóch warunków: czy dany rejs-kandydat zainfekował porty początkowe rejsów 222, 333 i 444 odpowiednio wcześnie (przed ich wypłynięciem) oraz czy nie zainfekował portów docelowych tych rejsów wcześniej niż same te rejsy tam dotarły (ponieważ w tych portach prowadzono kontrole sanitarne).

#### 7d. Ścieżka krytyczna / najkrótszy czas zakończenia w DAG-u

- **Zadania ze źródeł:** Minimalny czas realizacji projektu przy zależnościach zadań (2019/20 A zad. 6*) oraz minimalna liczba dni dla wszystkich przepływów między zbiornikami (2019/20 B zad. 6*).

```sql
-- W PostgreSQL: WITH RECURSIVE; w Oracle'u: usuń słowo RECURSIVE
WITH RECURSIVE czasy(wierzcholek, czas_konca) AS (
    SELECT w.id, w.czas_trwania
    FROM wezly w
    WHERE NOT EXISTS (SELECT 1 FROM zaleznosci z WHERE z.cel = w.id)
    UNION ALL
    SELECT z.cel, c.czas_konca + w.czas_trwania
    FROM czasy c
    JOIN zaleznosci z ON z.poprzednik = c.wierzcholek
    JOIN wezly w      ON w.id = z.cel
),
najpozniejszy_koniec AS (
    SELECT wierzcholek, MAX(czas_konca) AS min_mozliwy_koniec
    FROM czasy
    GROUP BY wierzcholek
)
SELECT MAX(min_mozliwy_koniec) AS czas_calego_harmonogramu
FROM najpozniejszy_koniec;
```

---

## 5. Lista kontrolna przed wysłaniem pliku na Moodle

W pośpiechu pod koniec kolokwium najłatwiej stracić punkty przez drobiazgi techniczne, pomylenie dialektu bazy lub brakujące przypadki brzegowe. Przed wgraniem każdego pliku `.sql` na Moodle przejdź przez poniższe pięć punktów:

1. **Nagłówek i właściwa wersja zadania na Moodle:** Sprawdź, czy na górze pliku jest komentarz z Twoim imieniem, nazwiskiem, numerem indeksu, grupą, numerem zadania i nazwą wybranej bazy (`Postgres` lub `Oracle`), czy oddajesz plik w odpowiedniej wersji zadania na Moodle oraz czy nie zostały żadne instrukcje `CREATE TABLE`, `INSERT` ani `DROP TABLE`.
2. **Wykonanie od zera w kliencie:** Odpal oddawany plik na świeżo załadowanej bazie (`psql -v ON_ERROR_STOP=1 -f zadX.sql` albo `@zadX.sql` w `SQL*Plus`), aby upewnić się, że kończy się bez błędu składni.
3. **Pułapki dialektu (gdy przełączasz się na Oracle'a):** Jeśli piszesz pod Oracle'a, sprawdź, czy usunąłeś słowo `RECURSIVE` po `WITH`, zamieniłeś `EXCEPT` na `MINUS`, `FILTER (WHERE ...)` na `SUM(CASE WHEN ...)` oraz usunąłeś `AS` sprzed aliasów podzapytań w `FROM`.
4. **Przypadki brzegowe z `NULL` i dzieleniem:** Zweryfikuj, czy w zadaniach „dla każdego...” użyłeś `LEFT JOIN`, nie wstawiłeś warunku na prawą tabelę do `WHERE`, uniknąłeś `NOT IN` na rzecz `NOT EXISTS` oraz zabezpieczyłeś dzielenie przez `1.0 * ...` (w Postgresie).
5. **Kolejność i nazwy kolumn oraz sortowanie:** Porównaj kolejność wypisywanych kolumn, sposób wyświetlania braków (`NULL` czy `0`) oraz kierunek sortowania (`ORDER BY ... DESC/ASC`) dokładnie z treścią polecenia.
