# TSI PV Studio

**Fotowoltaika, magazyn energii i koszty instalacji w jednym lokalnym panelu.**  
Wydanie **0.5** · 30 grudnia 2026 · Windows x64

TSI PV Studio to lokalny panel do pracy z fotowoltaiką, magazynem energii, symulacją i analizą danych instalacji. Program uruchamia lokalny serwer i udostępnia interfejs w przeglądarce.

## Pobierz wydanie 0.5

**[Pobierz pełne archiwum TSI-PV-Studio-0.5.zip](https://github.com/jbackk-lang/TSI-PV-Studio/releases/download/tsi-pv-studio-0.5/TSI-PV-Studio-0.5.zip)**

[Strona wydania i suma kontrolna](https://github.com/jbackk-lang/TSI-PV-Studio/releases/tag/tsi-pv-studio-0.5)

| Informacja | Wartość |
|---|---|
| Wydanie | 0.5 |
| Archiwum | `TSI-PV-Studio-0.5.zip` |
| Rozmiar | 75 345 bajtów (ok. 73,57 KiB) |
| SHA-256 | `4BE2E77190237585259511A6DF429DDCD08D3F1F12AE9B97ADCDAF080B1BF6D5` |

Przed użyciem można sprawdzić integralność archiwum. Plik `TSI-PV-Studio-0.5-SHA256.txt` jest dostępny jako osobny zasób wydania.

## Zawartość paczki 0.5

Archiwum zawiera 24 pliki:

- pliki startowe i aplikacji: `index.html`, `START.bat`, `server.py`, `storage.py`, `simulation.py`;
- instrukcję i listę zależności: `INSTRUKCJA.txt`, `requirements.txt`;
- moduły interfejsu w katalogu `panels/`, m.in. rejestr magazynu, urządzenia, liczniki, czujniki, nadwyżki i warianty;
- moduły integracji i analiz w katalogu `integrations/`, m.in. kondycja baterii, analiza przewodów, model PV–bateria i moduły predykcji/fuzji;
- osobne pliki informacji licencyjnych integracji: `LICENSE-Battery-Predict.txt`, `LICENSE-Grid-Monitor.txt`, `LICENSE-Solar-PV.txt`.

Paczka 0.5 nie zawiera katalogu `demo/`; demo przeglądarkowe jest dostępne osobno w repozytorium.

## Wymagania

- Windows x64;
- Python dostępny przez polecenie `py` lub `python` (instrukcja dołączona do paczki wskazuje Python 3.12);
- pakiety z `requirements.txt`: NumPy (`numpy`) i pySerial (`pyserial`);
- adapter RS-485 zgodny z urządzeniem, jeśli używany jest fizyczny odczyt szeregowy.

Do symulacji i obliczeń nie jest wymagany GPU. Parametry minimalnego zużycia pamięci nie zostały zmierzone — nie traktuj szacunków sprzętowych z wcześniejszego wydania jako potwierdzonych wymagań 0.5.

## Uruchomienie

1. Pobierz ZIP z sekcji wydania i rozpakuj **całą** zawartość do jednego folderu.
2. Otwórz PowerShell w tym folderze.
3. Zainstaluj zależności:

   ```powershell
   py -3.12 -m pip install -r requirements.txt
   ```

   Jeśli polecenie `py -3.12` nie jest dostępne, sprawdź instalację Pythona i użyj odpowiedniego polecenia `python -m pip`.
4. Uruchom `START.bat`. Skrypt próbuje uruchomić `py -3 -B server.py --open-browser`, a jeśli launcher `py` nie jest dostępny — `python -B server.py --open-browser`.
5. Aby zatrzymać serwer, użyj `Ctrl+C` w oknie konsoli.

Można też uruchomić serwer ręcznie:

```powershell
py -3 -B server.py --open-browser
```

## Demo

[Pobierz demo przeglądarkowe](https://raw.githubusercontent.com/jbackk-lang/TSI-PV-Studio/main/demo/START.html).

## Ważna uwaga o dokumentacji wewnątrz ZIP

Podczas kontroli paczki 0.5 stwierdzono, że dołączone pliki `README.md` i `INSTRUKCJA.txt` nadal zawierają oznaczenie **0.1**. Niniejszy README repozytorium opisuje wydanie 0.5, ale nie zmienia zawartości już opublikowanego ZIP-a. W kolejnym poprawionym archiwum należy zsynchronizować te dwa pliki z wersją 0.5.

