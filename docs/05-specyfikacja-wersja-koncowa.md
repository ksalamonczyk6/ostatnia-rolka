# Ostatnia Rolka – specyfikacja (wersja końcowa)

**Zespół:** DoomStop – Kamil Salamończyk, Bartosz M., Jakub Puszczyński, Jakub Seemann
**Ścieżka:** startup

## Jedno zdanie
Ostatnia Rolka to aplikacja, która po ustalonej liczbie przewinięć krótkich filmików blokuje feed i proponuje 3 aktywności na 5–15 minut dobrane przez AI – dla studentów w wieku 18–24, którzy chcą scrollować mniej.

## Najważniejsze funkcje (5)
1. **Limit przewinięć** ustawiany przez użytkownika, z ostrzeżeniem przy 80% i licznikiem na symulowanym feedzie.
2. **Blokada i propozycje AI:** po limicie feed się blokuje, użytkownik w 2 kliknięciach podaje czas i energię, a AI wybiera 3 aktywności z listy 60 przygotowanych przez zespół, z jednym zdaniem uzasadnienia.
3. **„Zrobione” i seria dni w limicie** liczona z historii.
4. **Znajomi:** status dnia znajomych (bez rankingu), zaproszenie do wspólnej aktywności, awaryjne odblokowanie na 10 minut tylko za zgodą znajomego.
5. **Podsumowanie tygodnia:** AI pisze 3 zdania o tygodniu i proponuje nowy limit; limit zmienia się dopiero po akceptacji użytkownika.

## Proces
Użytkownik ustawia limit i zainteresowania → przewija feed → przy 80% widzi ostrzeżenie → przy 100% feed się blokuje → wybiera czas (5/15/30 min) i energię (mało/średnio/dużo) → aplikacja filtruje listę aktywności (czas, energia, pogoda, pora, dostępni znajomi, odrzucone wcześniej) → AI wybiera 3 z przefiltrowanej listy i uzasadnia → użytkownik wybiera jedną (albo „Pokaż inne”) → opcjonalnie zaprasza znajomego → klika „Zrobione” → wynik dnia trafia do historii (opcjonalnie webhookiem do arkusza w Make) → raz w tygodniu AI pisze podsumowanie i proponuje limit → użytkownik akceptuje albo odrzuca.

Boczna ścieżka: awaryjne odblokowanie – prośba do znajomego; zgoda daje 10 minut feedu, potem blokada wraca. Dzień z odblokowaniem nie wchodzi do serii.

## Rola AI
| Miejsce | Wejście | Wyjście | Kontrola |
|---|---|---|---|
| Propozycje (w aplikacji) | pora, pogoda (Open-Meteo), czas, energia, zainteresowania, wolni znajomi, ostatnie wybory, lista do 15 kandydatów przefiltrowana przez aplikację | JSON: 3 id z listy i po jednym zdaniu na „ty” | Aplikacja odrzuca id spoza listy, duplikaty, linki i za długie zdania; przy błędzie albo braku odpowiedzi działa dobór lokalny, oznaczony w interfejsie |
| Podsumowanie tygodnia | 7 ostatnich dni historii i obecny limit | JSON: 3 zdania, nowy limit, uzasadnienie | Limit musi mieścić się w ±20%; zmienia się dopiero po kliknięciu „Akceptuję” |

Model: darmowe API Pollinations (zgodne z OpenAI, bez klucza; limit 1 odpowiedź na 45 s na adres IP – aplikacja pilnuje odstępu). Do AI trafiają tylko liczby, nazwy aktywności i odpowiedzi użytkownika – nigdy treść oglądanych filmików.

## Dane
| Źródło | Zawartość | Kolumny |
|---|---|---|
| `data/aktywnosci.csv` (albo arkusz „Aktywności” opublikowany jako CSV) | 60 aktywności | id, nazwa, minuty, energia, miejsce, z_kim, pogoda, kategoria |
| `data/historia.csv` (albo arkusz „Historia”) | 14 dni danych przykładowych, potem wyniki z aplikacji | data, przewiniecia, limit, aktywnosc, zrobione |
| `data/znajomi.csv` | 4 znajomych przykładowych | id, imie, przewiniecia, limit, status, wolny |
| Open-Meteo | pogoda dla Warszawy | temperatura, opad |

Stan użytkownika (limit, licznik, wybory) zapisuje się w przeglądarce (localStorage). Konta i logowanie są świadomie poza zakresem (Won't have).

## Wygląd
Granat #171A3A, koral #FF5A4E, mięta #34D399, tło #F7F4EE; Poppins w nagłówkach, Inter w tekście; zaokrąglone karty, duże przyciski pod kciuk; ton na „ty”, z lekkim humorem, bez zawstydzania („To była ostatnia rolka. Co robimy zamiast?”). Na koralu i mięcie tekst zawsze granatowy (kontrast).

## Ograniczenia (świadome)
- Feed jest symulowany: liczenie przewinięć w prawdziwym TikToku/Reels wymaga natywnej aplikacji na Androida (usługa ułatwień dostępu); na iOS to niemożliwe.
- Znajomi i ich odpowiedzi są symulowane na danych przykładowych.
- Darmowe AI ma limit zapytań; do pokazu można wpisać darmowy klucz Pollinations w Ustawieniach.
