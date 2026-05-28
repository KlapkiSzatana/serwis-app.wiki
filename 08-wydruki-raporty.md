# Wydruki i raporty

## Wydruki zleceń

Za wydruki odpowiada `modules/drukowanie.py`. Wydruk może dotyczyć:

- przyjęcia zlecenia,
- raportu po ukończeniu,
- dokumentu z gwarancją.

Dane firmy i logo są wstawiane do dokumentu, jeżeli są skonfigurowane.

## Edytor ustawień wydruku

Menu `Ustawienia -> Ustawienia Wydruku` otwiera edytor układu. Układ zapisywany jest w:

```text
~/.SerwisApp/config/print_layout.json
```

Wydruk może używać konfiguracji widoczności i pozycji elementów.

## Szablony

W zasobach aplikacji znajduje się przewodnik:

```text
resources/szablony/przewodnik.pdf
```

Przy starcie jest kopiowany do:

```text
~/.SerwisApp/przewodnik.pdf
```

## Raporty

Menu `Raporty` udostępnia:

- raport finansowy,
- najczęściej naprawiany sprzęt,
- najdroższe naprawy.

Raporty bazują na aktywnej bazie SQLite i uwzględniają zapisane koszty części oraz usług.

## Drukowanie ukończonego zlecenia

Jeżeli zlecenie ma status `Ukończone`, aplikacja pyta, czy drukować zlecenie czy raport. Przy zmianie statusu na ukończone aplikacja może od razu zaproponować wydruk raportu.