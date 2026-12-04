# Instrukcja stanowiska i eksport wyników

Dokument przeznaczony dla organizatorów turnieju oraz opiekunów stanowisk komputerowych podczas rozgrywek dla szkół średnich.

---

## 1. Przygotowanie stanowisk (tryb LAN)

Gra przystosowana jest do jednoczesnej rywalizacji maksymalnie **4 drużyn** w jednym pomieszczeniu (każda drużyna rozwiązuje inny poziom: `Level 1` – `Level 4`).

0. **Instrukcja dla uczestników (opcjonalnie):** Przed startem tury drużyna może otworzyć w menu głównym zakładkę **Jak Grać**, gdzie znajdują się opisy zasad oraz zapętlone wideo demonstrujące mechanikę gry.
1. **Rozmieszczenie komputerów:** Ustaw stanowiska tak, aby uczestnicy nie widzieli ekranów przeciwnych drużyn.
2. **Pobranie i wgranie gry:** Pobierz najnowszą gotową wersję gry (archiwum `.zip` z sekcji **Assets**) ze strony **[Releases na GitHubie](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/Witelon-Tournament/releases/latest)**, rozpakuj ją i skopiuj zawartość (plik `.exe` wraz z folderem `*_Data` oraz `UnityPlayer.dll`) na dysk lokalny każdego z 4 komputerów.
3. **Weryfikacja przed startem:** Uruchom grę na każdym stanowisku, aby upewnić się, że okno poprawnie dopasowuje się do rozdzielczości monitora i działa klawiatura oraz mysz.

---

## 2. Obsługa tury konkursowej

Przed rozpoczęciem podejścia przez kolejną szkołę opiekun stanowiska wykonuje następujące kroki:

1. **Wpisanie nazwy szkoły:** W menu głównym wpisz oficjalną nazwę szkoły średniej reprezentowanej przez drużynę (dane te są zapisywane w `PlayerSession` i trafiają bezpośrednio do raportu wyników).
2. **Przydzielenie poziomu:** Uruchom poziom przypisany do danego stanowiska (`Level 1`, `Level 2`, `Level 3` lub `Level 4`), upewniając się, że żadne dwie drużyny w tej samej turze nie grają na tej samej planszy.
3. **Zakończenie tury:** Po dotarciu drużyny do mety na ekranie pojawia się podsumowanie czasu oraz liczby kroków, a wynik zostaje automatycznie zapisany na dysku. Aby przygotować stanowisko dla kolejnej drużyny, wciśnij `ESC` -> `M` (powrót do menu głównego) i wprowadź nową nazwę szkoły.

---

## 3. Zbieranie i format pliku wyników (`wynik.csv`)

Gra nie wymaga połączenia z internetem ani zewnętrznej bazy danych – wszystkie rezultaty są dopisywane lokalnie do pliku CSV na każdym stanowisku.

### Lokalizacja pliku
Domyślnie plik zapisywany jest w katalogu `Application.persistentDataPath` systemu Windows:

```text
C:\Users\<NazwaUżytkownika>\AppData\LocalLow\<NazwaFirmy>\<NazwaProjektu>\wynik.csv

```

> **Szybki dostęp:** Wciśnij `Win + R`, wpisz `%userprofile%\AppData\LocalLow` i zatwierdź klawiszem `Enter`, a następnie otwórz folder projektu.

### Specyfikacja pliku

* **Nazwa pliku:** `wynik.csv`
* **Separator kolumn:** średnik (`;`) – plik otwiera się bezpośrednio w programie Microsoft Excel w podziale na kolumny.
* **Kodowanie:** `UTF-8 z BOM` (poprawna obsługa polskich znaków diakrytycznych).

### Przykład zawartości

```csv
Nazwa szkoły;Czas;Ilość kroków;Wynik;Data
Zespół Szkół Technicznych;01:24:35;14;850.5;2026-12-04 10:15:42
I Liceum Ogólnokształcące;00:58:12;11;940.2;2026-12-04 10:22:10

```

### Po zakończeniu turnieju

Skopiuj pliki `wynik.csv` ze wszystkich stanowisk (np. na pendrive, zmieniając nazwy na `wynik_stanowisko1.csv` itd.) i połącz je w jednym arkuszu kalkulacyjnym w celu wyłonienia zwycięzców. (Kiedyś powstanie do tego skrypt)

```