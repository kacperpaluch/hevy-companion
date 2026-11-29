# Hevy Companion — zasady dla agentów

Podwójna progresja dla Hevy: aplikacja liczy kolejny cel dla każdego ćwiczenia i zapisuje go do routine w Hevy. Zapis dotyczy prawdziwego konta użytkownika, dlatego najważniejsze są granice poniżej.

## Najpierw przeczytaj

- `SPEC.md` — algorytm, decyzje i granice. Sekcja „Granice” jest wiążąca.
- `README.md` — sekcje „Zasady progresji” i „Architektura”.
- `PRODUCT.md` — przy zmianach w interfejsie.

## Granice

**Zawsze**

- `npm test` po każdej zmianie kodu.
- Przy zmianie reguł w `src/engine.ts` porównaj raport backtestu przed i po, a potem zaktualizuj „Zasady progresji” w README:
  ```bash
  npm run -s backtest > data/backtest-przed.txt
  # … zmiana w src/engine.ts …
  npm run -s backtest | diff data/backtest-przed.txt -
  ```
- Każda decyzja silnika ma powód. Powód kończy się decyzją po ostatnim „→”, bo interfejs pokazuje tekst po ostatniej strzałce.

**Najpierw zapytaj**

- Nowa zależność npm, także `typescript` do sprawdzania typów.
- Zmiana tego, co i jak trafia do Hevy (`toPutBody`).
- Niezgodna zmiana formatu `data/config.json`.

**Nigdy**

- Zapis do Hevy z testów, backtestu ani skryptów. Jedyny zapis to wysyłka po kliknięciu użytkownika.
- Commit `.env`, klucza API, `data/config.json`, `data/history.json` ani `data/backtest-*.txt` (prawdziwe dane treningowe).
- Usuwanie albo osłabianie testów, żeby przeszły.

## Technika

- Node 26+ uruchamia TypeScript bez kompilacji. Zero zależności npm: bez `npm install` i bez kroku budowania.
- `src/engine.ts` to czyste funkcje bez I/O. Klient Hevy jest w `src/hevy.ts`, HTTP i wysyłka w `src/server.ts`.
- Testy (`node:test`) używają atrapy Hevy i katalogu tymczasowego, więc nie potrzebują klucza API.
- Backtest czyta prawdziwą historię z Hevy (wymaga `HEVY_API_KEY` w `.env`) i niczego nie zapisuje.
- Cały interfejs to `public/index.html`, bez frameworka.
- Komentarze w kodzie po angielsku. Wszystko, co widzi użytkownik (powody, błędy, interfejs), po polsku.
