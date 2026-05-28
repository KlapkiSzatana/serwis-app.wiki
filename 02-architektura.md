# Architektura aplikacji

## Główne warstwy

- `serwis-app.py` — start aplikacji, połączenie z bazą, główne sygnały UI, status stopki.
- `ui/ui_main.py` — budowa głównego interfejsu, menu, paski narzędzi, akcje i etykiety.
- `setup/config.py` — stałe ścieżek, wersja, katalogi, domyślne pliki.
- `modules/` — logika dziedzinowa i okna pomocnicze.
- `locales/` — tłumaczenia JSON.
- `actions/`, `fonts/`, `resources/` — zasoby graficzne, fonty i pliki pomocnicze.

## Najważniejsze moduły

- `modules/baza.py` — wybór, zapis i inicjalizacja bazy SQLite.
- `modules/ustawienia.py` — centralne okno ustawień.
- `modules/zlecenia.py` — dodawanie, edycja i obsługa zleceń.
- `modules/odswiez_tabele.py` — odświeżanie modelu tabeli.
- `modules/numeracja.py` — format numerów zleceń i licznik roczny.
- `modules/drukowanie.py` — wydruki, raporty i edytor układu.
- `modules/raport.py` — raport finansowy i zestawienia.
- `modules/klienci.py` — widok kontrahentów.
- `modules/cennik.py` — cennik usług.
- `modules/czesci.py` — części użyte w zleceniu.
- `modules/gwarancje.py` — wystawione gwarancje i wyszukiwanie aktywnej gwarancji po numerze seryjnym.
- `modules/sms.py`, `modules/sms_store.py` — SMSAPI i zapis konfiguracji SMS.
- `modules/mail.py`, `modules/smtp_store.py` — wysyłka e-maili i zapis SMTP.
- `modules/password_protection.py` — logowanie, konta, role i odzyskiwanie.
- `modules/backup.py` — kopia zapasowa i przywracanie.
- `modules/i18n.py` — język aplikacji.

## Przepływ danych

Aplikacja utrzymuje aktywne połączenie `sqlite3.Connection` oraz kursor w `serwis-app.py`. Obiekty te są przekazywane do okien, które muszą pracować na aktualnej bazie danych. Po zmianie ścieżki bazy stare połączenie jest zamykane, tworzone jest nowe, a widok tabeli oraz stopka są odświeżane.

## Wzorzec UI

Kod wykorzystuje klasyczne okna Qt:

- `QMainWindow` dla głównej aplikacji,
- `QDialog` dla okien roboczych,
- `QStandardItemModel` dla głównej tabeli,
- `QMessageBox` dla potwierdzeń,
- `QFileDialog` dla wyboru plików i katalogów.