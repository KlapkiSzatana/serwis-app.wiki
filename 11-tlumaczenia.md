# Tłumaczenia

## Moduł

Tłumaczenia obsługuje `modules/i18n.py`.

## Pliki językowe

Katalog:

```text
locales/
```

Aktualnie aplikacja wykrywa pliki JSON, np.:

```text
locales/pl.json
locales/en.json
```

Może też obsługiwać katalogi gettext z plikami `.mo`.

## Działanie

`i18n.install_language()` ustawia globalną funkcję `_()`. Gdy aktywny język to polski, tekst źródłowy jest zwracany bez zmian. Dla innych języków aplikacja szuka tłumaczenia w JSON lub gettext.

## Wybór języka

Język jest zapisywany w `config.ini`:

```ini
[APP]
language = pl
language_selected = yes
```

W oknie ustawień sam wybór z listy nie zapisuje języka. Trzeba kliknąć `Zapisz język`.

## Dodanie języka

Aby dodać język:

1. utwórz plik `locales/<kod>.json`,
2. wpisz pary `tekst źródłowy` -> `tłumaczenie`,
3. uruchom aplikację ponownie albo odśwież wybór języka.

Przykład:

```json
{
  "Dodaj": "Add",
  "Usuń": "Delete"
}
```