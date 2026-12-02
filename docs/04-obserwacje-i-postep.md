# Ostatnia Rolka – obserwacje z budowy i stan backlogu

## Wersja 0.1 → 0.5 → końcowa: co potrafi
- **0.1:** symulowany feed z licznikiem, blokada i propozycje AI; dane wpisane w kod.
- **0.5:** 60 aktywności i 14 dni historii w plikach CSV (albo w arkuszu Google opublikowanym jako CSV), AI wybiera tylko z tej listy i uzasadnia wybór, limit i próg ostrzeżenia ustawia użytkownik, „Zrobione” i seria dni liczona z historii, prawdziwa pogoda z Open-Meteo, podsumowanie tygodnia z propozycją limitu.
- **Końcowa:** dodatkowo znajomi ze statusem dnia, zaproszenie do wspólnej aktywności, awaryjne odblokowanie za zgodą znajomego, wybór zainteresowań na starcie, tryb demo (szybkie przewijanie, zmiana dnia, godziny i pogody), własne aktywności, wykres przewinięć z tygodnia, akceptacja nowego limitu, zabezpieczenia przed wstrzykiwaniem poleceń, publikacja pod stałym linkiem.

Zdania do odpowiedzi w zadaniu (krok 4): *Wersja 0.5 pracuje na danych: aktywności i historia są w arkuszu, a nie w kodzie. AI wybiera 3 aktywności wyłącznie z tej listy i uzasadnia wybór pogodą, porą i energią, a seria dni liczy się z historii. Co tydzień AI pisze podsumowanie i proponuje nowy limit, który zmienia się dopiero po akceptacji użytkownika.*

## Obserwacje (co zadziałało, co poprawialiśmy, czego specyfikacja nie przewidziała)
**Zadziałało od razu**
- Szkielet: licznik, ostrzeżenie przy 80%, blokada przy 100%.
- Wybór czasu i energii w 2 kliknięciach.
- AI trzymające się listy, gdy dostaje id i zwraca JSON.

**Trzeba było poprawiać kilka razy**
- Formy męskie i długie myślniki w odpowiedziach AI („przewijałeś”) – dopisane reguły neutralnych form, czyszczenie w kodzie.
- Model komentował własne zasady („mieści się w dozwolonym zakresie”) – zakaz w prompcie.
- Status znajomych: „po limicie” był błędnie pokazywany jako aktywność (błąd w warunku) – poprawione.
- Aktywność ze znajomym przypisywała pierwszego wolnego znajomego zamiast tego z uzasadnienia AI – aplikacja szuka imienia w uzasadnieniu.

**Czego specyfikacja nie przewidziała**
- Darmowe API AI ma limit 1 odpowiedzi na 45 s z jednego adresu IP (błąd 402). Rozwiązanie: odstęp pilnowany w aplikacji, komunikat „Darmowe AI odpoczywa…”, dobór lokalny jako zapas, opcjonalny klucz w Ustawieniach.
- Strona otwierana z dysku (bez serwera) nie może wczytać plików CSV – dane są też wbudowane w `data.js` jako zapas.
- Historia przykładowa się „starzeje” – aplikacja przesuwa daty tak, by kończyła się wczoraj.
- Po awaryjnym odblokowaniu licznik przekracza limit – dzień nie wchodzi do serii, a aktywność nadal się liczy.

## Stan backlogu (z planu budowy, krok 4)
| # | Zadanie | MoSCoW | Stan |
|---|---|---|---|
| 1 | Arkusz z ok. 60 aktywnościami | Must | ✓ `data/aktywnosci.csv` (60) |
| 2 | Historia 14 dni | Must | ✓ `data/historia.csv` |
| 3 | Wczytywanie z arkusza | Must | ✓ CSV z pliku albo z arkusza Google (Ustawienia) |
| 4 | AI wybiera 3 z listy i uzasadnia | Must | ✓ z walidacją |
| 5 | Limit i próg ostrzeżenia | Must | ✓ |
| 6 | „Zrobione” i seria | Must | ✓ |
| 7 | Podsumowanie tygodnia w Make | Must | ◐ podsumowanie AI działa w aplikacji; scenariusz Make opisany w `docs/11-make.md` (opcjonalny) |
| 8 | Ręczne sprawdzenie propozycji AI | Must | ✓ `docs/06-instrukcje-ai.md` |
| 9 | Znajomi ze statusem dnia | Must | ✓ dane przykładowe |
| 10 | Slajdy i demo | Must | – prezentacja w formie pitchu (osobno); scenariusz demo: `docs/10-scenariusz-demo.md` |
| 11 | Pogoda z Open-Meteo | Should | ✓ |
| 12 | Zapis wyniku dnia webhookiem | Should | ✓ pole „Webhook Make” w Ustawieniach |
| 13 | Zaproszenie znajomego | Should | ✓ (symulowana odpowiedź) |
| 14 | Wybór zainteresowań | Should | ✓ |
| 15 | Tryb demo | Should | ✓ przycisk „Demo” albo `?demo` w adresie |
| 16 | Test z 3–5 studentami | Should | – do zrobienia przez zespół, formularz: `docs/09-testy.md` |
| 17 | Awaryjne odblokowanie | Could | ✓ |
| 18 | Ocena propozycji i pomijanie odrzuconych | Could | ◐ odrzucone nie wracają tego dnia |
| 19 | Akceptacja nowego limitu | Could | ✓ |
| 20 | Wykres przewinięć z tygodnia | Could | ✓ |
| 21 | Własne aktywności | Could | ✓ |
| 22–26 | Android, iOS, konta, ranking, płatności | Won't | świadomie odłożone |
