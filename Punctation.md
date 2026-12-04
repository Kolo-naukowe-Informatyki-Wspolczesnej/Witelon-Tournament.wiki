# System punktacji i CSV

Dokumentacja techniczna opisująca mechanizm pomiaru czasu, przechowywania danych sesji uczestnika, algorytm obliczania końcowego wyniku oraz specyfikację eksportu rezultatów do pliku CSV.

---

## 1. Sesja uczestnika (`PlayerSession`)

Klasa statyczna `PlayerSession` odpowiada za utrzymanie nazwy reprezentowanej szkoły pomiędzy sceną menu głównego (`MainMenu`) a ekranem podsumowania poziomu:

* **`PlayerName`** – właściwość przechowująca oczyszczoną (`Trim()`) nazwę szkoły wprowadzoną przed startem rozgrywki.
* **`HasName`** – właściwość logiczna sprawdzająca, czy nazwa nie jest pusta ani złożona wyłącznie z białych znaków (`!string.IsNullOrWhiteSpace(PlayerName)`).
* **`SetName(string name)`** – zapisuje nazwę szkoły w pamięci sesji po zatwierdzeniu formularza w menu głównym.
* **`Clear()`** – czyści nazwę po zapisaniu wyniku (`ScoreSaver.Save`), co zabezpiecza plik CSV przed wielokrotnym dopisaniem tego samego podejścia (np. przy ponownym wejściu w trigger mety)[cite: 35, 38].

---

## 2. Pomiar czasu (`Timer`)

Za mierzenie czasu trwania podejścia odpowiada komponent `Timer`, uruchamiany automatycznie w metodzie `Start()` kontrolera `GameController`:

* **Zliczanie czasu:** W każdej klatce (`Update`), gdy aktywna jest flaga `timerActive`, do licznika `currentTime` dodawana jest wartość `Time.deltaTime`.
* **Konwersja i precyzja:** Bieżący czas jest przeliczany na strukturę `TimeSpan.FromSeconds(currentTime)`, a dokładna wartość w sekundach (`time.TotalSeconds`) trafia do zmiennej `finalTime` (typu `double`), wykorzystywanej później do obliczenia punktacji.
* **Wyświetlanie w UI:** Zarówno licznik w trakcie gry (`inGameTimer`), jak i wynik na ekranie końcowym (`postGameTimer`) formatowane są według wzorca `MM:SS:ms` (`{0:00}:{1:00}:{2:00}`).
* **Obsługa cyklu gry:**
  * `StartTimer()` – aktywuje odliczanie.
  * `StopTimer()` – wywoływane przez `FinishPoint` w momencie wejścia gracza na metę; zatrzymuje licznik i aktualizuje tekst `postGameTimer`.
  * `ResetTimer()` – zeruje `currentTime` przy pełnym resecie poziomu (`MenuController.CompleteReset()`) i natychmiast wznawia odliczanie[cite: 34, 37].

---

## 3. Algorytm obliczania wyniku (`CommandExecutor`)

Końcowa liczba punktów obliczana jest w metodzie `CommandExecutor.ShowWinPanel(double time)` po zatrzymaniu stopera na mecie:

$$\text{Score} = 1000 - (\text{time} \times 5) - (\text{steps} \times 20)$$

### Składowe wzoru
* **`1000`** – bazowa pula punktów za ukończenie poziomu.
* **`time`** (`double`) – całkowity czas przejścia poziomu w sekundach pobrany z `Timer.GetFinalTime()`; każda sekunda odejmuje **5 punktów**.
* **`steps`** (`int`) – liczba wykonanych instrukcji ruchu z kolejki (`commandsQueue`) zliczona podczas wykonywania sekwencji; każdy użyty krok (komenda) odejmuje **20 punktów**[cite: 34, 38].

> **Uwaga dotycząca licznika kroków:** Zmienna `steps` zlicza liczbę wywołanych komend kierunku (np. `MoveRight()`), a nie liczbę pojedynczych kratek siatki pokonanych podczas ruchu ślizgowego[cite: 36, 38].

---

## 4. Eksport wyników do pliku CSV (`ScoreSaver`)

Po wyświetleniu panelu zwycięstwa (`winPanel`), jeśli `PlayerSession.HasName` zwraca `true`, wywoływana jest statyczna metoda `ScoreSaver.Save(PlayerName, time, steps, score)`[cite: 38].

### Parametry techniczne pliku
* **Ścieżka docelowa:** `Path.Combine(Application.persistentDataPath, "wynik.csv")`
* **Kodowanie:** `UTF-8 z BOM` (`new UTF8Encoding(true)`) – zapewnia poprawne wyświetlanie polskich znaków diakrytycznych w programie Microsoft Excel.
* **Separator pól:** średnik (`;`)
* **Tryb zapisu:** dopisywanie na końcu pliku (`File.AppendAllText`); jeśli plik jeszcze nie istnieje, skrypt automatycznie generuje wiersz nagłówkowy[cite: 33].

### Struktura kolumn

| Kolumna | Format danych | Opis i przykład |
| :--- | :--- | :--- |
| **`Nazwa szkoły`** | `string` *(escapowany)* | Nazwa z `PlayerSession`; wartości zawierające `;`, cudzysłów lub znaki nowej linii są otaczane cudzysłowem (`"..."`) |
| **`Czas`** | `MM:SS:ms` | Sformatowany czas przejścia poziomu, np. `00:42:15` |
| **`Ilość kroków`** | `int` (`InvariantCulture`) | Liczba wykonanych komend, np. `8` |
| **`Wynik`** | `0.##` (`InvariantCulture`) | Obliczona punktacja z kropką jako separatorem dziesiętnym, np. `629.25` |
| **`Data`** | `yyyy-MM-dd HH:mm:ss` | Lokalny znacznik czasu zapisu wyniku, np. `2026-12-04 11:30:05`[cite: 33] |