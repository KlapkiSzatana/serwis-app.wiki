# Zlecenia i klienci

## Dodawanie zlecenia

Nowe zlecenie tworzy `modules/zlecenia.py`. Formularz zawiera:

- imię i nazwisko,
- telefon,
- e-mail,
- sprzęt,
- numer seryjny,
- opis,
- uwagi,
- opcje dodatkowe: akcesoria, gwarancja, rękojmia, pilne.

Przy zapisie aplikacja nadaje numer według aktywnego wzorca numeracji i zapisuje status początkowy `Przyjęte`.

## Edycja zlecenia

Edycja pozwala poprawić dane klienta, sprzętu, opis, uwagi, koszty oraz informacje o naprawie. Z poziomu edycji można też dopisać części i usługi.

## Statusy

Główne statusy:

- `Przyjęte`,
- `Ukończone`.

Zmiana na `Ukończone` może uruchomić dopisanie szczegółów naprawy, wydruk raportu i wystawienie gwarancji.

## Koszty

Koszt zlecenia składa się z:

- `koszt_czesci`,
- `koszt_uslugi`.

Części mogą być zapisane szczegółowo w tabeli `czesci_zlecenia`.

## Gwarancje

Po zakończeniu naprawy można wystawić gwarancję na okres w miesiącach. Gwarancja jest zapisywana w tabeli `gwarancje`. Przy nowym zleceniu aplikacja potrafi wykryć aktywną gwarancję po numerze seryjnym.

## Baza kontrahentów

Okno `Klienci` agreguje dane z tabeli `zlecenia` po polu `imie_nazwisko`. Pokazuje:

- liczbę wizyt,
- ostatni telefon i e-mail,
- łączny koszt,
- najczęściej naprawiany sprzęt,
- ostatnią wizytę,
- średni odstęp między wizytami.

Z tego okna można dodać nowe zlecenie dla wybranego kontrahenta albo dodać nowego klienta przez wyszukiwarkę.