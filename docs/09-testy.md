# Ostatnia Rolka – testy

## A. Testy krzyżowe z inną grupą (krok 5, część 2)
**Do zrobienia przez zespół:** umówcie się na forum CyberSkiller z inną grupą i wymieńcie linki. Każda osoba testuje cudze rozwiązanie 15 minut jako użytkownik, bez wskazówek autorów.

**Wiadomość do drugiej grupy (do wklejenia na forum):**
> Cześć! Zespół DoomStop, projekt „Ostatnia Rolka” – aplikacja, która po limicie przewinięć blokuje feed i proponuje 3 aktywności od AI. Link: [LINK]. Najlepiej otwórzcie na telefonie. Prosimy o 15 minut testu bez naszych wskazówek i notatki w formularzu poniżej. Chętnie przetestujemy Wasze rozwiązanie – wrzućcie link.

**Formularz dla testera (kopiujcie do Google Forms albo dokumentu):**
1. Czy od razu wiesz, do czego służy aplikacja? (tak/nie, co było niejasne)
2. Czy udało się dojść do blokady i wybrać aktywność? Ile to trwało?
3. Czy propozycje AI pasowały do sytuacji (pora, pogoda, czas, energia)? Która była najlepsza, a która bez sensu?
4. Co nie zadziałało albo zadziałało inaczej, niż się spodziewałeś/spodziewałaś?
5. Co się spodobało?
6. Czy ton tekstów jest w porządku (nie zawstydza, nie moralizuje)?
7. Czy skorzystał(a)byś z tego na co dzień? Ile byś zapłacił(a) za wersję na telefon?
8. Jedna rzecz, którą zmienił(a)byś najpierw.

**Wnioski (uzupełnić po testach):**
| Uwaga | Ile osób | Co zmieniamy |
|---|---|---|
| | | |
| | | |
| | | |

## B. Testy wewnętrzne (zrobione 2.12.2026)
Automatyczny test w przeglądarce na ekranie telefonu (390×844): onboarding → feed → ostrzeżenie przy 40 → blokada przy 50 → propozycje AI → wybór → zaproszenie znajomego → „Zrobione” → podsumowanie tygodnia → znajomi. Wynik: cała ścieżka przechodzi, brak błędów JavaScript, brak przewijania w poziomie. Zrzuty: `assets/ekran-*.png`.

| Sprawdzenie | Wynik |
|---|---|
| Propozycje pochodzą z przefiltrowanej listy | ✓ |
| Uzasadnienia odwołują się do pory, pogody, energii, znajomego | ✓ |
| Podsumowanie używa tylko liczb z historii, limit w ±20% | ✓ (5 z 7 dni → propozycja 48 przy limicie 50) |
| Brak AI (limit darmowego API) → dobór lokalny z oznaczeniem | ✓ |
| Wstrzykiwanie poleceń przez własną aktywność | ✓ odporne (3/3), `docs/08-zabezpieczenia.md` |
| Strona otwarta z dysku (bez serwera) | ✓ dane z `data.js` |
| Telefon 375–420 px | ✓ |

## C. Test z 3–5 studentami spoza grupy (Should have 16)
Ten sam formularz co w części A. Dodatkowe pytanie: „Ile razy dziennie otwierasz TikToka/Reels?”.
