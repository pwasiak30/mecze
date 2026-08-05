# Mecze TV — instrukcja uruchomienia na GitHub Pages

W paczce są 3 pliki: `index.html`, `data.json`, `README.md`. Żeby strona działała pod stałym linkiem, wgraj je na GitHub Pages — bez żadnych komend, tylko przez przeglądarkę.

## Krok 1 — załóż repozytorium

1. Wejdź na https://github.com i zaloguj się (lub załóż konto, jeśli go nie masz).
2. Kliknij zielony przycisk **New** (nowe repozytorium).
3. Nazwa repozytorium np. `mecze-tv`.
4. Ustaw jako **Public** (żeby GitHub Pages działało za darmo).
5. Kliknij **Create repository**.

## Krok 2 — wgraj pliki

1. Na stronie nowego (pustego) repozytorium kliknij **uploading an existing file** (albo `Add file` → `Upload files`).
2. Przeciągnij tam `index.html` i `data.json`.
3. Na dole kliknij **Commit changes**.

## Krok 3 — włącz GitHub Pages

1. W repozytorium wejdź w **Settings** (zakładka na górze).
2. Z menu po lewej wybierz **Pages**.
3. W sekcji "Build and deployment" → "Branch" wybierz `main` i folder `/ (root)`, kliknij **Save**.
4. Po chwili (1–2 minuty) GitHub pokaże Ci link, pod którym działa strona — coś w stylu:
   `https://twoja-nazwa-uzytkownika.github.io/mecze-tv/`

Otwórz ten link — to Twoja aplikacja z wyszukiwarką meczów (przyciski "Dziś", "Jutro", "Ten tydzień", "Następny tydzień" oraz własny zakres dat).

## Jak to się aktualizuje

Twój asystent (ja) co tydzień w poniedziałek sprawdza na żywo nowe mecze w CANAL+, Polsat Sport Premium i TVP, dodaje je do Twojego Google Kalendarza i przygotowuje **nowy plik `data.json`**, który Ci wysyła.

Żeby zaktualizować stronę:

1. Wejdź do swojego repozytorium na GitHub.
2. Kliknij plik `data.json`.
3. Kliknij ikonkę ołówka (Edit this file) w prawym górnym rogu.
4. Zaznacz całą zawartość i wklej nową treść, którą Ci wysłałem.
5. Kliknij **Commit changes**.

Strona (`index.html`) zwykle nie musi się zmieniać — aktualizujesz tylko `data.json`. Możesz też w każdej chwili napisać do mnie z konkretną datą lub tygodniem, a przygotuję Ci świeży plik `data.json` na żądanie.
