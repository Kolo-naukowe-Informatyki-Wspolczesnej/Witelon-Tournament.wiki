# Witelon Tournament – Dokumentacja projektu

Witaj w oficjalnej dokumentacji gry logiczno-programistycznej 2D stworzonej w silniku **Unity** jako wyzwanie konkursowe przygotowane przez **Collegium Witelona** dla uczniów szkół średnich.

Celem gry jest zaprogramowanie optymalnej kolejki ruchów postaci tak, aby dotrzeć do mety w jak najkrótszym czasie i przy wykorzystaniu jak najmniejszej liczby kroków.

> **Pobierz grę (Windows):** Gotową do uruchomienia paczkę z grą (bez potrzeby instalowania Unity) znajdziesz w sekcji **[Releases (Najnowsza wersja)](https://github.com/Kolo-naukowe-Informatyki-Wspolczesnej/Witelon-Tournament/releases/latest)**.

---

## Szybka nawigacja

### Dla uczestników i organizatorów wyzwania
### Dla uczestników i organizatorów wyzwania
* **[Zasady wyzwania i rozgrywki](Rules)** – reguły gry, sterowanie, działanie kolejki komend oraz opis przeszkód na planszy (bramki, przyciski, portale).
* **[Instrukcja stanowiska i wyniki](Setup)** – jak przygotować grę na komputerach konkursowych, rejestrować nazwę szkoły oraz pobrać zbiorczy plik z wynikami (`wynik.csv`).

### Dokumentacja techniczna (dla twórców)
* **[Konfiguracja środowiska](Config)** – wymagana wersja Unity, używane pakiety, struktura folderów oraz ustawienia *Build Settings*.
* **[Architektura kodu](Code)** – omówienie głównych klas C# oraz przepływu danych.
* **[Co znaczą dane tekstury](Texture)** – instrukcja mechanik stojących za danymi teksturami.
* **[System punktacji i CSV](Punctation)** – techniczny opis działania timera, sesji gracza, obliczania wyniku oraz specyfikacji pliku eksportu.
* **[Plan rozwoju](WhatNext)** – lista planowanych poprawek, oprawy graficznej oraz pomysłów na kolejne edycje wyzwania.

* **[Autorzy](Authors)** - guilty pleasure
---

## Najważniejsze informacje o projekcie

| Parametr | Wartość |
| :--- | :--- |
| **Silnik gry** | Unity `2022.3.62f3` |
| **Język programowania** | C# |
| **Typ gry** | Logiczna / Algorytmiczna 2D (Grid-based) |
| **Organizator wyzwania** | Collegium Witelona |
| **Grupa docelowa** | Uczniowie szkół średnich |
| **Format eksportu wyników** | CSV (`wynik.csv`, separator `;`, UTF-8 BOM) |

