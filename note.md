# Ściągawka i glosariusz PostgreSQL na kolokwium z Baz Danych

Niniejsze opracowanie zbiera w jednym miejscu zasady organizacyjne kolokwiów, komendy terminala `psql` do sprawnego ładowania plików z definicjami tabel i danymi testowymi, kompletny glosariusz składni PostgreSQL oraz gotowe szablony zapytań odpowiadające wszystkim schematom zadań z dotychczasowych klasówek i mikroprojektów. Materiał został przygotowany z myślą o szybkim wyszukiwaniu i adaptacji kodu w trakcie 90- lub 120-minutowego egzaminu praktycznego.

---

## 1. Zasady kolokwium i szybkie uruchamianie skryptów `.sql` w `psql`

Zanim zaczniesz pisać zapytania, warto uporządkować kwestie formalne oraz środowisko pracy w terminalu, ponieważ błędy techniczne przy oddawaniu plików lub ładowaniu danych potrafią odebrać cenny czas.

### Zasady formalne z dotychczasowych klasówek

Na podstawie regulaminów klasówek z lat 2019/2020, 2023/24 oraz kolokwium z zagadkami obowiązują stałe reguły dotyczące oddawania i oceniania rozwiązań.

- **Czas trwania:** Na rozwiązanie 5–6 zadań przewidziano 90 minut (klasówki z 2019/2020) lub 120 minut (klasówka z 2023/24 oraz kolos o zagadkach).
- **Dozwolone pomoce:** Możesz korzystać z dowolnych materiałów dydaktycznych oraz z internetu, natomiast kategorycznie zabronione jest porozumiewanie się z innymi osobami oraz używanie narzędzi potrafiących generować zapytania SQL.
- **Format oddawania na Moodle:** Każde zapytanie oddaje się w osobnym zadaniu na platformie Moodle (w wybranej wersji dla bazy Postgres albo Oracle), jako wykonywalny plik `.sql` (w starszych edycjach nazywany wprost `i.sql`).
- **Wymagany nagłówek w komentarzu:** W każdym pliku należy umieścić komentarz (zaczynający się od `--`) z imieniem, nazwiskiem, numerem indeksu, grupą laboratoryjną, numerem zadania oraz wskazaniem wybranej bazy (`Postgres`).
- **Ocenianie i styl:** Zadania punktowane są w skali 0–4 lub 0–5 punktów; za brzydkie lub nieefektywne sformułowanie zapytania prowadzący mogą odjąć 1 punkt, a w komentarzach do mikroprojektów zwracano także uwagę na spójność językową aliasów (niemieszanie polskiego z angielskim, np. unikanie mieszania nazw typu `autor` i `dist`).
- **Dane testowe to tylko przykład:** Pliki z `CREATE TABLE` i `INSERT` służą wyłącznie do lokalnego testowania — oddawane zapytanie musi działać dla dowolnych danych zgodnych ze specyfikacją tabel i nie może zawierać instrukcji tworzących ani kasujących tabele.

### Praca w `psql` i błyskawiczne ładowanie plików w laboratorium

W materiałach z Lab 1 opisano pracę w terminalowym kliencie Oracle (`rlwrap -ir sqlplus` oraz uruchamianie skryptów przez `@plik.sql`), zaznaczając w treści mikroprojektów, że dla bazy Postgres postępuje się analogicznie. W środowisku PostgreSQL rolę `sqlplus` pełni klient `psql`, a poniższa tabela zestawia najważniejsze polecenia potrzebne do sprawnego testowania plików z danymi na komputerze w laboratorium.

| Czynność w laboratorium | Polecenie w `psql` / terminalu | Uwagi praktyczne |
| --- | --- | --- |
| Uruchomienie klienta z historią poleceń | `psql -d nazwa_bazy` (lub `rlwrap psql ...`) | W większości dystrybucji `psql` ma wbudowane strzałki i `CTRL-R`; jeśli nie, dodaj `rlwrap`. |
| Jednorazowe odpalenie pliku z terminala | `psql -d nazwa_bazy -f dane.sql` | Najszybszy sposób załadowania `CREATE` i `INSERT` bez wchodzenia w tryb interaktywny. |
| Zatrzymanie skryptu na pierwszym błędzie | `psql -v ON_ERROR_STOP=1 -f zad1.sql` | Bardzo przydatne przy testowaniu: od razu widać numer linii z błędem. |
| Wczytanie pliku wewnątrz sesji `psql` | `\i dane.sql` | Odpowiednik `@plik.sql` z Oracle'a; ścieżka względem katalogu uruchomienia `psql`. |
| Przekierowanie wyniku zapytania do pliku | `psql -d nazwa_bazy -f zad1.sql > wynik.txt` | Ułatwia porównywanie dłuższych wyników z przykładami z treści zadania. |
| Lista wszystkich tabel w bazie | `\dt` | Odpowiednik `SELECT table_name FROM user_tables;` z Lab 1. |
| Opis kolumn i typów danej tabeli | `\d nazwa_tabeli` | Odpowiednik `desc nazwa_tabeli` z Oracle'a. |
| Pomiar czasu wykonania zapytania | `\timing` | Włącza/wyłącza wyświetlanie czasu wykonania w milisekundach (kontrola wydajności). |
| Przełączenie formatu wyświetlania | `\x auto` | Przy szerokich tabelach automatycznie przełącza na czytelny widok pionowy. |
| Uruchomienie polecenia powłoki z `psql` | `\! ls` lub `\! clear` | Odpowiednik komendy `host` / `clear screen` z SQL*Plus. |
| Wyjście z klienta `psql` | `\q` | Odpowiednik `quit` / `exit`. |

> **Wskazówka na start kolosa:** Otwórz dwa okna terminala obok siebie — w jednym edytuj pliki `1.sql`, `2.sql` itd., a w drugim trzymaj otwartą powłokę i uruchamiaj:
> ```bash
> psql -v ON_ERROR_STOP=1 -f 1.sql
> ```
> Zanim załadujesz nowy plik z danymi albo zresetujesz bazę, pamiętaj, że w Postgresie znak `&` w napisach nie powoduje pytania o zmienną podstawienia (inaczej niż w Oracle'u, co było częstym błędem w Mikroprojekcie 1).

---

## 2. Glosariusz składni PostgreSQL

Znajomość kolejności wykonywania klauzul oraz niuansów PostgreSQL pozwala uniknąć najczęstszych błędów logicznych, takich jak zgubienie wierszy przez `WHERE` zamiast `ON` czy ucięcie części ułamkowej przy dzieleniu liczb całkowitych.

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
9. `LIMIT` / `OFFSET` — ograniczenie liczby zwracanych wierszy.

### Filtrowanie wzorców, duplikaty oraz funkcje napisowe i matematyczne

W podstawowych zadaniach z Lab 1 często pojawiają się operatory zakresowe, dopasowywanie napisów oraz podstawowe funkcje tekstowe i liczbowe.

```sql
-- Usuwanie duplikatów (SELECT DISTINCT) oraz unikalne wartości według pierwszej kolumny (rozszerzenie Postgresa)
SELECT DISTINCT skad FROM rejs;
SELECT DISTINCT ON (statek) statek, poczatek, dokad FROM rejs ORDER BY statek, poczatek DESC;

-- Zakresy i wzorce tekstowe (% = dowolny ciąg, _ = dokładnie jeden znak)
SELECT * FROM statek WHERE ladownosc BETWEEN 500 AND 1000;
SELECT * FROM port WHERE nazwa LIKE 'G%';       -- wielkość liter ma znaczenie
SELECT * FROM port WHERE nazwa ILIKE 'g%';      -- odpowiednik LIKE ignorujący wielkość liter (Postgres)

-- Podstawowe funkcje napisowe i matematyczne (odpowiedniki z Lab 1)
SELECT
    nazwa || ' (' || ladownosc || ')' AS opis,   -- łączenie napisów (albo CONCAT(a, b))
    LOWER(nazwa)                       AS male,
    UPPER(nazwa)                       AS wielkie,
    SUBSTRING(nazwa FROM 1 FOR 3)      AS poczatek_nazwy,
    ABS(bilans)                        AS wartosc_bezwzgledna,
    ROUND(srednia, 2)                  AS zaokraglenie
FROM ...;
```

### Złączenia tabel i operacje na zbiorach

Lab 2 szczegółowo omawia mechanizm łączenia tabel oraz pułapki związane z gubieniem wierszy bez dopasowania. W Postgresie warto pamiętać o dokładnych nazwach operatorów zbiorowych oraz o ostrożności przy `NATURAL JOIN`.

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
SELECT id FROM zbior_a  EXCEPT    SELECT id FROM zbior_b;  -- różnica (odpowiednik MINUS z Oracle'a)
```

> **Pułapka `NATURAL JOIN` (Lab 2):** Choć `NATURAL JOIN` automatycznie łączy po kolumnach o tej samej nazwie, w zadaniach kolosowych bezpieczniej jest jawnie pisać `JOIN ... ON ...`, ponieważ przypadkowa zbieżność nazw (np. `id` lub `nazwa`) potrafi połączyć niewłaściwe kolumny.

### Podzapytania, `IN`, `ANY`, `ALL` oraz `EXISTS`

Podzapytania pozwalają zagnieżdżać logikę w `SELECT`, `FROM` i `WHERE`. Szczególnie istotna jest różnica między `NOT IN` a `NOT EXISTS` w obecności wartości `NULL`.

```sql
-- Podzapytanie skalarne (zwraca 1 wiersz i 1 kolumnę)
SELECT * FROM statek WHERE ladownosc > (SELECT AVG(ladownosc) FROM statek);

-- Podzapytanie w FROM (tabela pochodna — w Postgresie MUSI mieć alias!)
SELECT nazwa FROM (SELECT nazwa, ladownosc FROM statek WHERE ladownosc > 100) AS duze_statki;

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

W zadaniach obliczeniowych na kolosach (bilanse, średnie, dzielenie punktów czy różnice dat) kluczowe jest pilnowanie `NULL`-i oraz unikanie dzielenia całkowitoliczbowego, które w PostgreSQL obcina część ułamkową (np. `1 / 2` daje `0`, a nie `0.5`).

```sql
-- Zastąpienie NULL-a wartością domyślną (zwraca pierwszy argument niebędący NULL-em)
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

-- Rzutowanie typów w PostgreSQL (ochrona przed dzieleniem całkowitoliczbowym!)
SELECT 1.0 * a / b;              -- mnożenie przez 1.0 wymusza typ numeric
SELECT a::numeric / b;           -- operator rzutowania :: w Postgresie
SELECT CAST(a AS numeric) / b;   -- standardowy zapis SQL
```

### Agregacja, `HAVING` oraz warunkowe zliczanie i sumowanie

Lab 3 przypomina pięć podstawowych funkcji agregujących (`COUNT`, `MIN`, `MAX`, `SUM`, `AVG`), które poza `COUNT(*)` automatycznie ignorują wartości `NULL`. W zadaniach kolosowych bardzo często trzeba jednak policzyć lub zsumować tylko wiersze spełniające dodatkowy warunek w ramach jednej grupy.

```sql
-- Podstawowe rozróżnienie COUNT
SELECT
    COUNT(*)                AS wszystkie_wiersze,
    COUNT(solved)           AS wiersze_z_niepustym_solved,
    COUNT(DISTINCT sender)  AS unikalni_nadawcy
FROM Challenge;

-- Warunkowe zliczanie i sumowanie (składnia natywna PostgreSQL: FILTER)
SELECT
    statek,
    COUNT(*)                                           AS liczba_rejsow,
    COUNT(*) FILTER (WHERE masa <= 0.5 * ladownosc)    AS rejsy_do_polowy,
    SUM(ilosc) FILTER (WHERE dokad = 'Gdansk')         AS przywiezione_do_gdanska
FROM ...
GROUP BY statek;

-- Warunkowe zliczanie uniwersalne (CASE wewnątrz SUM/AVG — działa wszędzie)
SELECT
    statek,
    SUM(CASE WHEN masa <= 0.5 * ladownosc THEN 1 ELSE 0 END) AS rejsy_do_polowy,
    AVG(CASE WHEN masa <= 0.5 * ladownosc THEN 1.0 ELSE 0.0 END) AS ulamek_rejsow
FROM ...
GROUP BY statek
HAVING SUM(CASE WHEN masa <= 0.5 * ladownosc THEN 1 ELSE 0 END) * 2 >= COUNT(*);
```

> Zauważ, że zapis `SUM(CASE WHEN ... THEN 1 ELSE 0 END) * 2 >= COUNT(*)` w `HAVING` pozwala uniknąć problemów z dzieleniem całkowitoliczbowym i błędami zaokrągleń zmiennoprzecinkowych przy sprawdzaniu warunku „co najmniej połowa”.

### Funkcje okienkowe (`OVER`, `PARTITION BY`, ramki `ROWS`)

Funkcje okienkowe z Lab 3 pozwalają liczyć agregaty, rankingi i wartości z sąsiednich wierszy bez zwijania tabeli przez `GROUP BY`. Warto pamiętać o różnicy między domyślną ramką `RANGE` a `ROWS BETWEEN ...` przy sumach prefiksowych (szczególnie przy remisach w `ORDER BY`).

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

W Postgresie operacje na typie `DATE` są wyjątkowo zwięzłe: odjęcie dwóch dat (`koniec - poczatek`) zwraca bezpośrednio liczbę całkowitą dni (`integer`), co upraszcza zarówno liczenie czasu rozwiązania zagadki, jak i grupowanie kolejnych dni w ciągach.

```sql
-- Różnica dat w dniach (+1 gdy liczymy włącznie, jak w kolosie z zagadkami zad. 1)
SELECT (solved - received) + 1 AS czas_rozwiazania FROM Challenge;

-- Wyciąganie fragmentu daty (np. roku, jak w Lab 1 i Mikroprojekcie 1)
SELECT * FROM Praca WHERE EXTRACT(YEAR FROM data_wydania) = 2020;

-- Sortowanie z kontrolą miejsca wartości NULL (w Postgresie domyślnie NULLS LAST przy ASC, NULLS FIRST przy DESC)
SELECT * FROM wynik ORDER BY wartosc DESC NULLS LAST;
```

---

## 3. Kompendium rekurencji w PostgreSQL (`WITH RECURSIVE`)

Rekurencja pojawia się na każdym kolosie w zadaniach 4–6 oraz w Mikroprojekcie 4. W przeciwieństwie do Oracle'a z Lab 4, PostgreSQL nie posiada składni `CONNECT BY` ani `PRIOR` — jedynym mechanizmem jest standardowe `WITH RECURSIVE`, w którym słowo kluczowe `RECURSIVE` jest obowiązkowe.

### Mechanika działania `WITH RECURSIVE`

Zapytanie rekurencyjne składa się z części inicjującej (bazowej), operatora `UNION ALL` (lub `UNION`) oraz części rekurencyjnej, która odwołuje się do samej siebie dokładnie raz. Postgres wylicza najpierw zbiór bazowy, a następnie w kolejnych iteracjach stosuje część rekurencyjną wyłącznie do nowo wygenerowanych w poprzednim kroku wierszy, aż do momentu, gdy iteracja zwróci pusty zbiór.

```sql
WITH RECURSIVE nazwa_cte(kol1, kol2, ...) AS (
    -- 1. Zapytanie inicjujące (krok bazowy)
    SELECT ...
    UNION ALL
    -- 2. Zapytanie poszerzające (odwołanie do nazwa_cte)
    SELECT ... FROM nazwa_cte JOIN tabela ON ...
)
SELECT * FROM nazwa_cte;
```

### Trzy sposoby ochrony przed cyklami w grafach

Jeśli graf zawiera cykle (np. wzajemne cytowania, połączenia morskie między portami albo współautorstwo w Mikroprojekcie 4), nieograniczone `UNION ALL` zapętli się w nieskończoność. W PostgreSQL masz do dyspozycji trzy niezawodne techniki zatrzymania rekurencji:

1. **`UNION` zamiast `UNION ALL` (najprostsza przy samej osiągalności):** Postgres automatycznie odrzuca wiersze już wcześniej wygenerowane, więc dla grafu o skończonej liczbie wierzchołków rekurencja zawsze się zatrzyma. *Uwaga:* nie używaj tego, jeśli w wierszu rekurencji trzymasz zmieniającą się długość ścieżki `krok + 1`, bo para `(wierzcholek, krok)` będzie za każdym razem nowa!
2. **Śledzenie ścieżki tablicą `ARRAY` (najbardziej uniwersalna):** W kroku bazowym tworzysz tablicę `ARRAY[start]`, a w kroku rekurencyjnym sprawdzasz `NOT (nastepny = ANY(sciezka))` oraz dopisujesz `sciezka || nastepny`. Działa zarówno przy najkrótszych, jak i najdłuższych ścieżkach oraz przy ścieżkach z wagami.
3. **Ograniczenie liczby kroków liczbą wierzchołków (z Lab 4):** Warunek `krok < (SELECT COUNT(*) FROM wierzcholki)` gwarantuje zakończenie obliczeń, choć przy dużych grafach z cyklami generuje znacznie więcej nadmiarowych ścieżek niż śledzenie tablicą `ARRAY` czy wariant z `UNION`.

---

## 4. Gotowe wzorce i templatki na zadania kolosowe

Poniższe siedem szablonów odpowiada bezpośrednio schematom z kolosów z lat 2019/2020 (wersje A i B), 2023/24, kolosa z zagadkami oraz mikroprojektów. Każdy szablon zawiera miejsca do podmiany nazw tabel i kolumn oraz komentarz o warunkach brzegowych.

### Wzorzec 1: Agregacja z `LEFT JOIN` i `COALESCE` (zliczanie, sumy, bilanse)

- **Kiedy używać:** Gdy wynik ma zawierać wszystkie obiekty z tabeli głównej (nawet bez żadnych powiązań w tabeli zależnej), przy zliczaniu bezpośrednich zależności albo przy liczeniu różnicy przychodów i rozchodów.
- **Zadania ze źródeł:** Bilans masowy portów (2023/24 zad. 2), średni czas gracza lub `NULL` (zagadki zad. 1), liczba bezpośrednich zależności/dopływów (2019/20 A/B zad. 1), projekty dłuższe niż osobodni i zbiorniki o średnim wypływie `>= 10` (2019/20 A/B zad. 2).

```sql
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
-- Wariant A: Ekstremum z agregatu (np. maksymalny spośród minimalnych czasów)
WITH statystyki AS (
    SELECT obiekt_id, MIN(wartosc) AS min_val
    FROM zdarzenia
    WHERE wartosc IS NOT NULL
    GROUP BY obiekt_id
)
SELECT obiekt_id
FROM statystyki
WHERE min_val = (SELECT MAX(min_val) FROM statystyki);

-- Wariant B: Top-K w każdej grupie (np. 3 najcięższe towary w rejsie lub 4 najlepsze prace)
WITH ranking AS (
    SELECT
        grupa_id,
        wartosc,
        ROW_NUMBER() OVER (PARTITION BY grupa_id ORDER BY wartosc DESC) AS poz
    FROM pozycje
)
SELECT
    grupa_id,
    SUM(wartosc) FILTER (WHERE poz <= 3) AS suma_top3,
    SUM(wartosc)                         AS suma_calosc
FROM ranking
GROUP BY grupa_id
HAVING SUM(wartosc) FILTER (WHERE poz <= 3) * 2 <= SUM(wartosc);

-- Wariant C: Udział warunkowy w grupie (np. co najmniej połowa rejsów z masą <= 50% ładowności)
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
HAVING COUNT(*) FILTER (WHERE masa_ladunku * 2 <= ladownosc) * 2 >= COUNT(*)
ORDER BY SUM(masa_ladunku) DESC;
```

### Wzorzec 3: Kwantyfikatory ogólne („każdy”, „wyłącznie”, „żaden”)

- **Kiedy używać:** Gdy pytanie wymaga sprawdzenia warunku dla wszystkich elementów pewnego zbioru, wykluczenia obiektów mających jakiegokolwiek złego sąsiada („wyłącznie”) albo znalezienia elementów bez żadnych powiązań spełniających warunek („żaden”).
- **Zadania ze źródeł:** Zagadki rozwiązane przez każdego gracza poza autorem (zagadki zad. 3), niezrealizowane zadania bez niezrealizowanych poprzedników (2019/20 A zad. 4), zbiorniki przyjmujące wodę wyłącznie od zbiorników ściśle mniejszych (2019/20 B zad. 4).

```sql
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
      AND z_src.pojemnosc >= z.pojemnosc   -- zły sąsiad (nie jest ściśle mniejszy)
);
```

### Wzorzec 4: Porównywanie sąsiednich zdarzeń w czasie (`LAG` / `LEAD`)

- **Kiedy używać:** Gdy w chronologicznym ciągu zdarzeń jednego obiektu trzeba porównać wiersz bieżący z bezpośrednio poprzednim lub następnym (np. sprawdzenie ciągłości miejsca lub wykrycie luki czasowej).
- **Zadania ze źródeł:** Przypadki, gdy kolejny rejs statku zaczyna się w innym porcie niż skończył się poprzedni (2023/24 zad. 1), poprzednik i następnik na liście płac (Lab 3 zad. 2.3).

```sql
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
WITH dobre_dni AS (
    -- Krok 1: dla każdego gracza wyznacz dni spełniające warunek
    SELECT
        receiver AS gracz,
        received AS dzien
    FROM Challenge
    GROUP BY receiver, received
    -- Wszystkie otrzymane tego dnia zostały rozwiązane tego samego dnia (brak NULL i max = dzien)
    HAVING COUNT(*) = COUNT(solved)
       AND MAX(solved) = received
),
wyspy AS (
    -- Krok 2: odejmujemy numer wiersza (typ integer) od daty (typ DATE) -> stała data dla ciągu!
    SELECT
        gracz,
        dzien - ROW_NUMBER() OVER (PARTITION BY gracz ORDER BY dzien)::int AS grupa_wyspy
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

### Wzorzec 7: Cztery warianty rekurencji na grafach (`WITH RECURSIVE`)

Zadania rekurencyjne różnią się tym, czego szukamy w grafie: wszystkich osiągalnych par, najkrótszej lub najdłuższej ścieżki, propagacji z warunkiem monotoniczności czasu czy najdłuższej ścieżki w DAG-u.

#### 7a. Domknięcie przechodnie i najkrótsza odległość (BFS / liczba Erdősa)

- **Zadania ze źródeł:** Pośrednie i bezpośrednie zależności zadań/zbiorników (2019/20 A/B zad. 5) oraz liczba Michała Pilipczuka (Mikroprojekt 4).

```sql
-- Wariant 1: Samo domknięcie przechodnie (wszystkie pary (start, cel) — UNION zatrzymuje cykle)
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

-- Wariant 2: Najkrótsza odległość od zadanego wierzchołka startowego (z ochroną tablicą ARRAY)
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
```

#### 7b. Najdłuższa ścieżka w grafie prostym

- **Zadania ze źródeł:** Najdłuższy ciąg wyzwań wykorzystujących tę samą zagadkę, gdzie odbiorca poprzedniego wyzwania jest nadawcą kolejnego (kolos z zagadkami zad. 4).

```sql
WITH RECURSIVE sciezki(zagadka, ostatni_gracz, dlugosc, odwiedzeni) AS (
    SELECT
        puzzle,
        receiver,
        1,
        ARRAY[sender, receiver]::text[]
    FROM Challenge
    UNION ALL
    SELECT
        s.zagadka,
        c.receiver,
        s.dlugosc + 1,
        s.odwiedzeni || c.receiver
    FROM sciezki s
    JOIN Challenge c
      ON c.puzzle = s.zagadka
     AND c.sender = s.ostatni_gracz
    WHERE NOT (c.receiver = ANY(s.odwiedzeni))   -- ochrona przed cyklami
)
SELECT COALESCE(MAX(dlugosc), 0) AS maks_dlugosc FROM sciezki;
```

#### 7c. Propagacja z warunkiem czasowym (epidemia) i weryfikacja źródła

- **Zadania ze źródeł:** Czas infekcji portów od rejsu 111 (2023/24 zad. 5) oraz szukanie wszystkich możliwych rejsów-źródeł dla przypadków w rejsach 222, 333, 444 (2023/24 zad. 6*).

```sql
-- Krok 1: Propagacja z danego rejsu startowego (czas kolejnego rejsu > czas dotarcia!)
WITH RECURSIVE zakazenia(zrodlo_rejs, port, czas_infekcji) AS (
    -- W zadaniu 5 ograniczamy tutaj: WHERE numer = 111
    -- W zadaniu 6* startujemy z każdego kandydata na źródło (albo filtrujemy kandydatów)
    SELECT numer, dokad, koniec
    FROM rejs
    WHERE numer = 111
    UNION ALL
    SELECT z.zrodlo_rejs, r.dokad, r.koniec
    FROM zakazenia z
    JOIN rejs r
      ON r.skad = z.port
     AND r.poczatek > z.czas_infekcji
    -- Ponieważ czas rośnie ściśle (poczatek > czas_infekcji i koniec > poczatek),
    -- graf w czasie jest DAG-iem (brak cykli!). Dla wydajności można brać MIN po zakończeniu.
)
SELECT port, MIN(czas_infekcji) AS kiedy_zainfekowany
FROM zakazenia
GROUP BY port;
```

> Przy zadaniu 6* (szukanie źródła epidemii) do powyższej logiki dodajemy sprawdzenie dwóch warunków: czy dany rejs-kandydat zainfekował porty początkowe rejsów 222, 333 i 444 odpowiednio wcześnie (przed ich wypłynięciem) oraz czy nie zainfekował portów docelowych tych rejsów wcześniej niż same te rejsy tam dotarły (ponieważ w tych portach prowadzono kontrole sanitarne).

#### 7d. Ścieżka krytyczna / najkrótszy czas zakończenia w DAG-u

- **Zadania ze źródeł:** Minimalny czas realizacji projektu przy zależnościach zadań (2019/20 A zad. 6*) oraz minimalna liczba dni dla wszystkich przepływów między zbiornikami (2019/20 B zad. 6*).

```sql
-- Czas zakończenia węzła = MAX(czas zakończenia poprzedników) + czas własny węzła
WITH RECURSIVE czasy(wierzcholek, czas_konca) AS (
    -- Węzły bez poprzedników startują w chwili 0
    SELECT w.id, w.czas_trwania
    FROM wezly w
    WHERE NOT EXISTS (SELECT 1 FROM zaleznosci z WHERE z.cel = w.id)
    UNION ALL
    -- Dla kolejnych węzłów propagujemy czas ścieżki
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

W pośpiechu pod koniec kolokwium najłatwiej stracić punkty przez drobiazgi techniczne lub brakujące przypadki brzegowe. Przed wgraniem każdego pliku `.sql` na Moodle przejdź przez poniższe pięć punktów:

1. **Nagłówek i czystość pliku:** Sprawdź, czy na górze pliku jest komentarz z Twoim imieniem, nazwiskiem, numerem indeksu, grupą, numerem zadania i słowem `Postgres`, oraz czy w pliku nie zostały żadne tymczasowe polecenia `CREATE TABLE`, `INSERT` ani `DROP TABLE`.
2. **Wykonanie od zera w `psql`:** Odpal oddawany plik na świeżo załadowanej bazie przez `psql -v ON_ERROR_STOP=1 -f zadX.sql`, aby upewnić się, że kończy się bez żadnego błędu składni i bez zbędnych średników lub literówek.
3. **Przypadki brzegowe z `NULL` i pustymi grupami:** Zweryfikuj, czy w zadaniach typu „dla każdego gracza / portu / projektu” użyłeś `LEFT JOIN` zamiast zwykłego `JOIN`, czy nie umieściłeś warunku na prawą tabelę w `WHERE` oraz czy uniknąłeś `NOT IN` na rzecz `NOT EXISTS`.
4. **Dzielenie i typy liczb:** Upewnij się, że przy ułamkach, średnich i procentach użyłeś `1.0 * ...` lub `::numeric`, a nie dzielenia `integer / integer`.
5. **Kolejność i nazwy kolumn oraz sortowanie:** Porównaj kolejność wypisywanych kolumn, sposób wyświetlania braków (`NULL` czy `0`) oraz kierunek sortowania (`ORDER BY ... DESC/ASC`) dokładnie z treścią polecenia.
