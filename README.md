# Mecze TV — instrukcja uruchomienia na GitHub Pages

W paczce są 3 pliki: `index.html`, `data.json`, `README.md`. Żeby strona działała pod stałym linkiem, wgraj je na GitHub Pages — bez żadnych komend, tylko przez przeglądarkę.

## Nowa, uproszczona koncepcja (sierpień 2026)

Aplikacja pokazuje mecze **tylko na trwający i następny tydzień** (14 dni) — nic więcej. To celowe uproszczenie: mniej danych do research'u co tydzień, mniej do wysyłania, mniejszy plik `data.json`.

Co się zmieniło względem poprzedniej wersji:

- **Nawigacja** — zamiast „Dziś/Jutro/Ten tydzień/Następny tydzień/Wszystko/zakres dat” są teraz tylko 3 przyciski: **Oba tygodnie** (domyślny widok), **Ten tydzień**, **Następny tydzień**. Nie ma już własnego zakresu dat, bo i tak nie ma sensu wybierać zakresu szerszego niż dane, które trzymamy.
- **Eksport do kalendarza** — każdy mecz ma przycisk **„Dodaj do Google Kalendarza”**, który sam, w przeglądarce, buduje link do Google Kalendarza (data, godzina, kanał, pakiet, przewidywany skład). Nie trzeba już niczego wcześniej tworzyć w Twoim kalendarzu ani wysyłać Ci osobnych linków — to duże uproszczenie procesu aktualizacji.
- **Polsat Sport Premium = też Eleven Sports** — w ramach jednego pakietu Polsat Box Go „Sport” (~40 zł/mies.) dostajesz też kanały Eleven Sports 1–4 (Bundesliga, Serie A, Ligue 1, Liga Portugal) oraz Eurosport 1–2. Mecze na tych kanałach nie są pomijane — liczą się jako „polsat” w legendzie i filtrach.
- **Przewidywane składy i wartość jedenastki** — pole `lineupHomeValue` / `lineupAwayValue` w `data.json` pokazuje sumę wartości rynkowej przewidywanej jedenastki, wyświetlaną obok składu razem ze źródłem (pole `valueSource`). Głównym źródłem jest **Transfermarkt**. Portal jest obecnie niedostępny (globalna awaria/prace serwisowe na wszystkich domenach) — do czasu jego powrotu, tam gdzie się da, wartości/składy będą uzupełniane pomocniczo z **SofaScore** (i tak oznaczane w aplikacji, np. „(SofaScore)”). Jeśli żadne z tych źródeł nie ma danych, pokazywany jest sam skład, bez kwoty.
- **Styl wizualny** — jasny motyw w stylu serwisów typu superscore.live: białe karty na jasnoszarym tle, niebieski akcent (godzina meczu, aktywna zakładka, przycisk kalendarza), kolorowe „pigułki” nadawców zamiast ciemnego motywu z poprzedniej wersji.
- **Transmisja na żywo / z odtworzenia** — przy godzinie każdego meczu jest teraz plakietka „🔴 Na żywo” albo „⏪ Z odtworzenia” (pole `live` w `data.json`).
- **Poprawka: Eleven Sports faktycznie w bazie** — poprzednia wersja `data.json` wspominała o Eleven Sports tylko w legendzie, ale nie miała ani jednego meczu na tych kanałach, bo Bundesliga, Serie A i Ligue 1 startują dopiero pod koniec sierpnia (poza naszym oknem 2 tygodni). Doszukałem się jednak, że **2. Bundesliga (start 7.08) i Liga Portugal (start 8–9.08)** faktycznie ruszają w tym okresie i lecą na Eleven Sports 1–4 — dodałem 12 takich meczów z 1. kolejki obu lig. 2. kolejka obu lig (ok. 15–17.08) pojawi się przy najbliższej aktualizacji, gdy potwierdzę terminy z pewnego źródła.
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

Otwórz ten link — to Twoja aplikacja z wyszukiwarką meczów (przyciski „Oba tygodnie”, „Ten tydzień”, „Następny tydzień”).

## Jak to się aktualizuje

Co tydzień Twój asystent (ja) sprawdza na żywo mecze w CANAL+, Polsat Sport Premium (razem z Eleven Sports) i TVP na trwający i następny tydzień, dolicza przewidywane składy i — gdy Transfermarkt znów będzie działał — wartości jedenastek, i przygotowuje nowy plik `data.json`.

Żeby zaktualizować stronę:

1. Wejdź do swojego repozytorium na GitHub.
2. Kliknij plik `data.json`.
3. Kliknij ikonkę ołówka (Edit this file) w prawym górnym rogu.
4. Zaznacz całą zawartość i wklej nową treść, którą Ci wysłałem.
5. Kliknij **Commit changes**.

Strona (`index.html`) zwykle nie musi się zmieniać — aktualizujesz tylko `data.json`. Kalendarz Google nie wymaga już żadnej osobnej aktualizacji — przyciski „Dodaj do Google Kalendarza” działają zawsze na aktualnych danych z `data.json`.

## Checklist jakości (żeby błędy się nie powtarzały)

9 sierpnia 2026 w bazie były dwa błędy: mecz Śląsk Wrocław – Cracovia miał wpisaną złą datę i godzinę (był w niedzielę 9.08 o 14:45, w bazie figurował jako poniedziałek 10.08 19:00), a Superpuchar Europy UEFA (PSG – Aston Villa, 12.08) w ogóle nie był ujęty. Żeby to się nie powtarzało, każda kolejna aktualizacja `data.json` ma trzymać się tej checklisty:

1. **Pełna lista rozgrywek do sprawdzenia co tydzień** — nie tylko to, co akurat rzuci się w oczy:
   - PKO BP Ekstraklasa, Betclic 1. Liga, Betclic 2. Liga, Puchar Polski (CANAL+ / TVP),
   - Liga Mistrzów, Liga Europy, Liga Konferencji UEFA — łącznie z rundami eliminacyjnymi i **jednorazowymi wydarzeniami typu Superpuchar Europy UEFA**, które łatwo pominąć, bo nie mają swojej cotygodniowej „kolejki”,
   - Premier League, LaLiga (CANAL+),
   - Eredivisie, liga szkocka, Liga Konferencji/Europy (Polsat Sport Premium),
   - Bundesliga, 2. Bundesliga, DFB-Pokal, Serie A, Ligue 1, Liga Portugal (Eleven Sports w ramach Polsat Sport Premium),
   - mecze reprezentacji Polski, jeśli wypadają w oknie dwóch tygodni.
2. **Pełna re-weryfikacja, nie tylko nowych wpisów** — przy każdej aktualizacji sprawdzam datę/godzinę/kanał każdego meczu, który już jest w bazie i wciąż mieści się w oknie dwóch tygodni, a nie tylko meczów nowo dodawanych. Terminy się przesuwają (kolizje z pucharami, zmiany nadawców), więc wpis sprzed tygodnia może się już zdezaktualizować.
3. **Co najmniej dwa niezależne źródła** na każdą datę/godzinę meczu, który jest bliżej niż 3 dni od dnia aktualizacji (to najbardziej newralgiczny okres — tam był błąd ze Śląskiem).
4. **Gdy źródła się rozjeżdżają albo czegoś nie da się potwierdzić** — wpisuję to w polu `warning`, zamiast zgadywać albo milczeć.

## Schemat pola meczu w `data.json`

```json
{
  "date": "2026-08-13",
  "time": "19:00",
  "home": "Górnik Zabrze",
  "away": "Ferencváros TC",
  "competition": "Liga Europy UEFA — 3. runda eliminacji (rewanż)",
  "broadcaster": "polsat",
  "channel": "Polsat Sport Premium 1 / Polsat Box Go",
  "package": "Polsat Box Go „Sport” (~40 zł/mies.)",
  "free": false,
  "live": true,
  "lineupHome": null,
  "lineupAway": null,
  "lineupHomeValue": null,
  "lineupAwayValue": null,
  "valueSource": null,
  "note": null,
  "warning": null
}
```

`lineupHomeValue` / `lineupAwayValue` to gotowy do wyświetlenia tekst, np. `"42,50 mln €"`. `valueSource` to `"Transfermarkt"`, `"SofaScore"` albo `null`, jeśli nie ma jeszcze danych.

`live` mówi, czy dana transmisja jest **na żywo**, czy **z odtworzenia** (opóźniona/nagrana wcześniej):
- `true` → w karcie meczu pojawia się czerwona plakietka „🔴 Na żywo”.
- `false` → pojawia się plakietka „⏪ Z odtworzenia”.
- pominięcie pola albo `null` → brak plakietki (informacja niepotwierdzona przy tej aktualizacji).

Domyślnie zakładam transmisję na żywo, chyba że research przy cotygodniowej aktualizacji wykaże inaczej (np. mecz pokazywany w Polsce z opóźnieniem względem czasu lokalnego rozgrywania, albo powtórka zamiast transmisji pierwotnej) — wtedy dopisuję `"live": false` i, jeśli to możliwe, wyjaśnienie w polu `note`.

## Czy SofaScore może dać coś więcej niż tylko zapasowe dane o wartości?

Tak — SofaScore to przede wszystkim serwis wyników live, a nie wycen, więc jego mocna strona jest inna niż Transfermarkt. Rzeczy, które SofaScore robi dobrze i których Transfermarkt w ogóle nie ma, a które mogłyby rozszerzyć tę aplikację w przyszłości:

- **Wynik i minuta na żywo** w trakcie meczu (zamiast tylko godziny startu).
- **Oceny zawodników 1–10** po meczu (jak kto zagrał).
- **Statystyki live**: posiadanie piłki, strzały, xG, rzuty rożne.
- **Potwierdzone/przewidywane składy i formacje** (np. 4-3-3, 4-2-3-1) — czasem szybciej niż Transfermarkt.
- **Kontuzje i zawieszenia** kluczowych zawodników przed meczem.
- **Historia h2h** i ostatnia forma obu drużyn.
- **Tabela ligowa** aktualizowana na żywo.
- **Kursy bukmacherskie** z kilku firm przy każdym meczu.

Nie ma za to publicznego, oficjalnego API SofaScore — istnieje tylko nieoficjalne, używane przez deweloperów do własnych projektów (np. `sofascore-wrapper` na PyPI). Ponieważ ta aplikacja jest statyczną stroną bez własnego serwera, dane z SofaScore będą pobierane ręcznie przez asystenta przy cotygodniowej aktualizacji `data.json` — tak samo jak dziś dzieje się to z Transfermarkt — a nie automatycznie przez przeglądarkę użytkownika.
