# Konfiguracja środowiska

Dokumentacja techniczna opisująca wymagania programowe, strukturę katalogów projektu oraz kluczowe ustawienia edytora Unity wymagane do prawidłowego działania gry.

---

## 1. Wymagania i wersja silnika

* **Wersja edytora Unity:** `2022.3.62f3` (LTS)
* **Docelowa platforma (Build Target):** Windows (`x86_64`)
* **Język skryptów:** C# 
* **Kluczowe pakiety (Package Manager):**
  * `2D Tilemap Editor` – budowa siatki plansz, ścian i podłoża
  * `TextMeshPro` – obsługa tekstów w interfejsie użytkownika, liczników czasu oraz ekranów podsumowania

---

## 2. Pierwsze uruchomienie projektu

1. Sklonuj główne repozytorium projektu na dysk lokalny.
2. Otwórz **Unity Hub**, kliknij **Add -> Add project from disk** i wskaż główny katalog repozytorium.
3. Uruchom projekt przy użyciu dokładnej wersji **`2022.3.62f3`**, aby uniknąć automatycznej migracji plików meta i scen.
4. Przy pierwszym otwarciu zaimportuj podstawowe zasoby **TextMeshPro** (jeśli edytor wyświetli okno *TMP Importer*).

---

## 3. Kolejność scen w Build Settings

Prawidłowa kolejność scen w oknie **`File -> Build Settings`** jest krytyczna dla działania nawigacji w menu głównym oraz powrotu z poziomu po wciśnięciu klawisza `M` (`SceneManager.LoadScene(0)`):

| Indeks | Nazwa sceny | Przeznaczenie |
| :--- | :--- | :--- |
| **`0`** | `MainMenu` *(scena startowa)* | Menu główne, wpisanie nazwy szkoły oraz wybór poziomu |
| **`1`** | `Level1` | Poziom konkursowy dla stanowiska 1 |
| **`2`** | `Level2` | Poziom konkursowy dla stanowiska 2 |
| **`3`** | `Level3` | Poziom konkursowy dla stanowiska 3 |
| **`4`** | `Level4` | Poziom konkursowy dla stanowiska 4 |

---

## 4. Wymagane Tagi i Warstwy (Tags & Layers)

Logika kolizji, portali oraz bramek opiera się na konkretnych nazwach warstw i tagów skonfigurowanych w **`Edit -> Project Settings -> Tags and Layers`**:

### Warstwy (Layers)
* **`blocksMovement`** *(lub odpowiednia warstwa przeszkód)* – przypisana do obiektów ścian i zamkniętych bramek; wykrywana przez `Physics2D.OverlapCircle` w `PlayerController` do zatrzymywania ruchu ślizgowego postaci.

### Tagi (Tags)
* **`PlayerMovePoint`** – tag przypisany do obiektu `movePoint` gracza; wymagany do aktywacji triggerów portali (`PortalController`) oraz przycisków na planszy.
* **`Portal1`, `Portal2`, ...** *(tagi par portali)* – dwa połączone portale muszą posiadać ten sam tag wpisany w polu `portalTag`.
* **`Gate1`, `Gate2`, `Gate3`, ...** – tagi przypisane do bramek, powiązane z polem `gateTag` odpowiednich przycisków na planszy.

---

## 5. Zalecane ustawienia Canvas (UI)

Aby interfejs użytkownika (kolejka komend, przyciski sterujące oraz licznik czasu) poprawnie skalował się na różnych monitorach w salach konkursowych, komponent **`CanvasScaler`** na głównym obiekcie `Canvas` powinien być skonfigurowany następująco:
* **UI Scale Mode:** `Scale With Screen Size`
* **Reference Resolution:** `1920 x 1080`
* **Match:** `0.5` (balans między szerokością a wysokością ekranu)