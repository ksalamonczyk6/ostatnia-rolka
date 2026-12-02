# Ostatnia Rolka – baza wiedzy (NotebookLM i pliki rozwiązania)

## Co jest w bazie wiedzy
Notatnik NotebookLM „Ostatnia Rolka” – źródła do wgrania:
1. `DoomStop.docx` – research: problem, odbiorcy, konkurencja, opinie, argumenty przeciw, źródła.
2. `Ostatnia Rolka – projekt rozwiązania (krok 3).pdf` – proces, miejsca AI, makiety, styl.
3. `Ostatnia Rolka – plan budowy (krok 4).pdf` – backlog, RACI, kamienie milowe.
4. `docs/05-specyfikacja-wersja-koncowa.md` – specyfikacja końcowa.
5. `data/aktywnosci.csv` – 60 aktywności z cechami.
6. Ten plik (FAQ i zasady doboru).

## Co z bazy trafiło do rozwiązania
| Wiedza | Gdzie w rozwiązaniu |
|---|---|
| Nuda to główna przeszkoda w odłożeniu telefonu (37% osób 18–24, CBOS) | rdzeń produktu: blokada zawsze kończy się propozycją „co zamiast” |
| Telefon najłatwiej odkładamy przy ludziach (62% po detoksie ograniczało social media na spotkaniach) | aktywności „ze znajomymi”, zaproszenie, imię wolnego znajomego w uzasadnieniu |
| Skargi: blokadę łatwo obejść | awaryjne odblokowanie tylko za zgodą znajomego, max 10 minut, dzień wypada z serii |
| Skargi: drogie wersje Pro | wszystko w prototypie za darmo, bez paywalla |
| Skargi: po blokadzie nie wiadomo, co robić | 3 konkretne propozycje na 5–15 minut |
| Sceptyk: AI wymyśli nieistniejące miejsce albo spacer w deszczu | AI wybiera tylko z listy; filtr pogody (Open-Meteo) i pory przed AI |
| Ton bez zawstydzania (krok 3) | reguły w promptach, brak rankingu znajomych |
| Ograniczenie iOS/Android (research) | feed symulowany w prototypie; natywny licznik jako Won't have |

## Zasady doboru aktywności (dla AI i dla zespołu)
- Czas: aktywność nie dłuższa niż wybrany czas (5, 15 albo 30 min).
- Energia: „mało” → tylko aktywności o małej energii; „średnio” → mała i średnia; „dużo” → wszystkie.
- Pogoda: przy opadach odpadają aktywności oznaczone „bez deszczu”.
- Pora: po zmroku odpadają samotne aktywności w parku i bieganie.
- Znajomi: aktywności „ze znajomymi” tylko, jeśli ktoś jest wolny.
- Różnorodność: 3 propozycje z różnych kategorii, przynajmniej jedna zgodna z zainteresowaniami; bez powtarzania ostatnich wyborów i odrzuconych.

## Najczęstsze pytania (FAQ)
**Czy aplikacja czyta, co oglądam?** Nie. Liczy tylko przewinięcia. Do AI nie trafia treść filmików.
**Czy działa na prawdziwym TikToku?** W prototypie nie: feed jest symulowany. Prawdziwy licznik wymaga aplikacji na Androida z usługą ułatwień dostępu; na iPhonie system na to nie pozwala.
**Co, jeśli żadna propozycja mi nie pasuje?** „Pokaż inne” – odrzucone nie wrócą tego dnia.
**Czy mogę odblokować feed?** Tak, raz na 10 minut za zgodą znajomego. Ten dzień nie wejdzie do serii.
**Kto zmienia mój limit?** Tylko Ty. AI raz w tygodniu proponuje nowy limit, a Ty akceptujesz albo odrzucasz.
**Czy znajomi widzą, ile scrolluję?** Widzą tylko status: w limicie, po limicie albo aktywność. Bez rankingu.
**Ile to kosztuje?** Prototyp jest darmowy. Model płatny (np. partnerstwa z kawiarniami) to pomysł na później.
