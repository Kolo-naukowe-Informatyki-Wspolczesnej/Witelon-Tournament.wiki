# Plan rozwoju

Lista planowanych ulepszeń oprawy graficznej, interfejsu użytkownika oraz narzędzi organizacyjnych na potrzeby kolejnych edycji wyzwania.

---

## 1. Oprawa wizualna i docelowe tekstury
* **Zastąpienie grafik tymczasowych (placeholderów):** Wdrożenie spójnej oprawy graficznej 2D dla postaci gracza, ścian, podłogi, portali, przycisków oraz bramek (z wyraźnym rozróżnieniem wizualnym stanu otwartego i zamkniętego).
* **Animacje i efekty wizualne:** Dodanie animacji ruchu postaci, efektu teleportacji w portalach oraz drobnych efektów cząsteczkowych po dotarciu do mety.

---

## 2. Skalowanie i responsywność interfejsu (różne rozdzielczości)
* **Obsługa wielu proporcji ekranu:** Dopracowanie ustawień kotwic (Anchors), marginesów oraz komponentów `CanvasScaler` tak, aby interfejs panelu kontrolnego, okno kolejki komend oraz ekrany menu i pomocy poprawnie wyświetlały się nie tylko w `1920x1080` (16:9), ale również na monitorach o innych rozdzielczościach i proporcjach (np. `16:10`, `4:3` czy laptopach z mniejszymi ekranami).
* **Dynamiczne dopasowanie kamery:** Automatyczne skalowanie pola widzenia kamery ortograficznej (`Orthographic Size`) w zależności od proporcji okna, aby cała plansza była zawsze w pełni widoczna bez ucinania krawędzi.

---

## 3. Automatyzacja zbierania wyników (skrypt scalający CSV)
* **Skrypt łączący pliki `wynik.csv`:** Przygotowanie prostego narzędzia (np. w Pythonie lub PowerShellu), które po zakończeniu tury turniejowej automatycznie połączy pliki `wynik.csv` zebrane ze wszystkich stanowisk konkursowych w jeden zbiorczy arkusz.
* **Automatyczny ranking:** Dodanie w skrypcie sortowania wyników malejąco po liczbie punktów (`Wynik`), filtrowania duplikatów oraz generowania gotowej tabeli podium dla organizatorów.