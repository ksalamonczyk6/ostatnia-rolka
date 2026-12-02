# Ostatnia Rolka

**Ostatnia rolka, a potem coś lepszego.** Aplikacja, która po ustalonej liczbie przewinięć krótkich filmików blokuje feed i proponuje 3 aktywności na 5–15 minut dobrane przez AI. Projekt zespołu DoomStop (Kamil Salamończyk, Bartosz M., Jakub Puszczyński, Jakub Seemann) na kurs Generatywnej AI, ścieżka startupowa.

**Wersja na żywo:** https://ostatnia-rolka.vercel.app/ (zapas: https://ksalamonczyk6.github.io/ostatnia-rolka/). Tryb demo: dodaj `?demo` na końcu adresu.

## Jak działa
1. Ustawiasz dzienny limit przewinięć i zainteresowania.
2. Przewijasz symulowany feed; przy 80% limitu dostajesz ostrzeżenie.
3. Przy 100% feed się blokuje. W 2 kliknięciach podajesz, ile masz czasu i energii.
4. AI wybiera 3 aktywności z listy 60 przygotowanej przez zespół i do każdej pisze, dlaczego pasuje (pora, pogoda z Open-Meteo, energia, wolni znajomi).
5. Wybierasz jedną, możesz zaprosić znajomego, klikasz „Zrobione” – rośnie seria dni w limicie.
6. Raz w tygodniu AI podsumowuje tydzień i proponuje nowy limit; zmienia się tylko po Twojej akceptacji.

## Pliki
| Ścieżka | Zawartość |
|---|---|
| `index.html`, `style.css`, `app.js` | aplikacja (statyczna strona, bez instalacji) |
| `data/aktywnosci.csv` | 60 aktywności z cechami |
| `data/historia.csv` | 14 dni historii przykładowej |
| `data/znajomi.csv` | znajomi przykładowi |
| `data.js` | kopia danych do otwierania z dysku |
| `SKILL.md` | stałe instrukcje projektu |
| `docs/` | specyfikacja, instrukcje AI, baza wiedzy, zabezpieczenia, testy, demo, Make |
| `assets/` | zrzuty ekranów, ikona, grafika promująca |

## Uruchomienie
Wystarczy otworzyć `index.html` w przeglądarce albo wejść na link powyżej. Dane można czytać z arkusza Google: Ustawienia → „Dane i automatyzacja”.

## Technika i ograniczenia
- AI: Pollinations (`text.pollinations.ai/openai`), bez klucza, limit 1 odpowiedzi na 45 s na IP; odpowiedzi walidowane, zapasowy dobór lokalny.
- Pogoda: Open-Meteo (bez klucza, użycie niekomercyjne, źródło: open-meteo.com).
- Feed jest symulowany: liczenie przewinięć w prawdziwych aplikacjach wymaga natywnej aplikacji na Androida.
