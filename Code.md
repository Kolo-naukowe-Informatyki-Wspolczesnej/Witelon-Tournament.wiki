# Architektura kodu

Dokumentacja techniczna opisująca strukturę skryptów C#, odpowiedzialność poszczególnych klas oraz przepływ danych w projekcie.

---

## 1. Przepływ danych i cykl życia rozgrywki

1. **Menu główne (`MainMenuController` -> `PlayerSession`):** Gracz wybiera poziom (`Level 1` – `Level 4`) i wpisuje nazwę szkoły, która jest walidowana oraz zapisywana w statycznej klasie `PlayerSession`. Z poziomu menu dostępny jest również panel pomocy (`helpPanel`) z materiałami wideo.
2. **Inicjalizacja planszy (`GameController` -> `CommandExecutor`, `Timer`):** Po załadowaniu sceny `GameController` podpina przyciski interfejsu użytkownika i uruchamia licznik czasu (`Timer`). `CommandExecutor` zapamiętuje pozycję startową gracza oraz początkowy stan wszystkich bramek i przycisków na planszy.
3. **Planowanie i wykonanie ruchu (`GameController` -> `CommandExecutor` -> `PlayerController`):** Gracz dodaje do kolejki maksymalnie **15 komend** kierunku. Po wciśnięciu przycisku **Start**, `CommandExecutor` sekwencyjnie pobiera komendy z kolejki i zleca `PlayerController` przesuwanie obiektu `movePoint` po siatce (co `0.5s`) aż do napotkania przeszkody.
4. **Interakcje na planszy (`ButtonController`, `PortalController`):**
   * Wejście gracza (`Player`) na przycisk przełącza kolizje oraz przezroczystość powiązanych bramek (`gateTag`).
   * Wejście punktu docelowego (`PlayerMovePoint`) w portal przenosi go do drugiego obiektu o tym samym tagu (`portalTag`).
5. **Zakończenie poziomu i zapis (`FinishPoint` -> `Timer`, `CommandExecutor`, `ScoreSaver`):** Dotarcie do mety zatrzymuje stoper, oblicza wynik punktowy i dopisuje rekord do lokalnego pliku `wynik.csv`.

---

## 2. Opis klas i skryptów

### Zarządzanie menu i sesją

* **`MainMenuController`**
  * Obsługuje nawigację w menu głównym, wybór sceny (`Level1` – `Level4`) oraz wyjście z aplikacji (`Quit()`).
  * Wymusza podanie niepustej nazwy szkoły w panelu `namePanel` przed załadowaniem poziomu i przekazuje ją do `PlayerSession`.
  * Zarządza ekranem instrukcji (`helpPanel`) oraz wewnętrzną klasą konfiguracyjną `HelpVideoSlot` (powiązaną z komponentem `VideoPlayer`, klipem `VideoClip` oraz flagami `playOnOpen` i `loop`), automatycznie uruchamiając i zapętlając wideo instruktażowe po otwarciu pomocy oraz zatrzymując je przy powrocie do menu.
* **`PlayerSession`** *(klasa statyczna)*
  * Przechowuje w pamięci nazwę aktualnie grającej szkoły (`PlayerName`) pomiędzy scenami (od menu głównego do ekranu podsumowania poziomu).
  * Udostępnia metody `SetName()`, `Clear()` oraz właściwość `HasName` zapobiegającą wielokrotnemu zapisowi tego samego podejścia.
* **`MenuController`**
  * Kontroluje menu pauzy podczas rozgrywki (klawisz `ESC`, zatrzymanie czasu poprzez `Time.timeScale = 0f`).
  * Obsługuje skróty klawiszowe w trakcie pauzy: pełny reset poziomu i timera (`R`) oraz powrót do menu głównego (`M` -> `SceneManager.LoadScene(0)`).

---

### Główna pętla rozgrywki i sterowanie

* **`GameController`**
  * Łączy przyciski interfejsu UI (`MoveRight`, `MoveLeft`, `MoveUp`, `MoveDown`, `Start`) z metodami `CommandExecutor` i wyświetla listę wybranych poleceń w oknie `commandWindow`.
  * Pilnuje limitu maksymalnej liczby komend w pojedynczej próbie (`commandLimit = 15`) oraz uruchamia `Timer` przy starcie sceny.
* **`CommandExecutor`**
  * Zarządza kolejką komend (`Queue<string> commandsQueue`), licznikiem wykonanych kroków (`steps`) oraz blokadą wprowadzania poleceń w trakcie trwania ruchu (`enableCommands`).
  * Wykorzystuje wewnętrzną strukturę `ObjectData` oraz słownik `gateDataMap` do zapisania w `Start()` stanu początkowego (pozycji, koloru, stanu kolizji) wszystkich bramek (`Gate0`, `Gate1`, ...) i przycisków (`Button`), co umożliwia ich pełne przywrócenie w metodzie `ResetLevel()`.
  * Po nieudanej próbie (brak dotarcia do mety po wykonaniu wszystkich komend) automatycznie resetuje poziom.
  * Oblicza końcowy wynik według wzoru `1000 - (czas * 5) - (kroki * 20)`, wyświetla `winPanel` i zleca zapis wyniku przez `ScoreSaver`.
* **`PlayerController`**
  * Realizuje ruch ślizgowy po siatce za pomocą korutyny `DelayedMove()`, przesuwając niewidoczny punkt docelowy (`movePoint`) o 1 jednostkę co `0.5s`, dopóki `Physics2D.OverlapCircle` nie wykryje obiektu z warstwy `blocksMovement`.
  * W metodzie `Update()` płynnie przemieszcza obiekt gracza w stronę `movePoint` (`Vector3.MoveTowards`), a przy nagłej zmianie odległości większej niż `distanceSnapThreshold` (np. po użyciu portalu) natychmiast przenosi postać w nowe miejsce.

---

### Elementy interaktywne na planszy

* **`ButtonController`**
  * Reaguje na wejście obiektu z tagiem `Player` (`OnTriggerEnter2D`).
  * Wyszukuje wszystkie bramki oznaczone tagiem z pola `gateTag`, odwraca stan ich komponentu `Collider2D` (otwarcie/zamknięcie przejścia) oraz zmienia przezroczystość (`alpha` między `1.0` a `0.25`) zarówno bramek, jak i powiązanych kolorystycznie przycisków.
* **`PortalController`**
  * Reaguje na wejście punktu docelowego gracza (`PlayerMovePoint`) w obszar triggera.
  * Wyszukuje drugi obiekt na scenie posiadający ten sam tag (`portalTag`), przenosi tam `PlayerMovePoint` i ustawia czas odnowienia teleportacji (`teleportCooldown = 0.5f`), aby zapobiec natychmiastowemu powrotowi.
* **`FinishPoint`**
  * Wykrywa wejście gracza (`Player`) na pole mety, ustawia flagę `HasReachedFinish = true` w `PlayerController`, zatrzymuje stoper (`Timer.StopTimer()`) oraz wywołuje ekran podsumowania (`CommandExecutor.ShowWinPanel()`).

---

### Pomiar czasu i eksport wyników

### Pomiar czasu i eksport wyników

* **`Timer`**
  * Zlicza czas trwania rozgrywki w sekundach (`currentTime += Time.deltaTime`, gdy aktywna jest flaga `timerActive`) i konwertuje go na obiekt `TimeSpan`.
  * Na bieżąco aktualizuje licznik w interfejsie gry (`inGameTimer`), a po wywołaniu `StopTimer()` zatrzymuje pomiar i ustawia sformatowany czas końcowy (`MM:SS:ms`) w polu ekranu podsumowania (`postGameTimer`).
  * Udostępnia metody `StartTimer()`, `StopTimer()`, `ResetTimer()` (zerującą licznik i automatycznie wznawiającą odliczanie przy resecie poziomu) oraz `GetFinalTime()`, zwracającą dokładny czas w sekundach (`double`) na potrzeby obliczenia wyniku i zapisu w `ScoreSaver`.
* **`ScoreSaver`** *(klasa statyczna)*
  * Odpowiada za trwały zapis wyników do pliku `wynik.csv` w katalogu `Application.persistentDataPath`.
  * Automatycznie tworzy nagłówek kolumn przy pierwszym zapisie, formatuje dane z separatorem `;`, zabezpiecza znaki specjalne w nazwach szkół oraz zapisuje plik w kodowaniu `UTF-8 z BOM`..