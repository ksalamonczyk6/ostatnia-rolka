# Ostatnia Rolka – automatyzacja w Make (opcjonalna)

Aplikacja działa bez Make: podsumowanie tygodnia pisze AI w zakładce „Podsumowanie”. Poniższe scenariusze realizują zadania 7 i 12 z backlogu, jeśli zespół chce je pokazać.

## Scenariusz 1: zapis wyniku dnia (webhook → arkusz)
1. Make → Create a new scenario → moduł **Webhooks › Custom webhook** → Add → skopiuj adres.
2. W aplikacji: Ustawienia → „Dane i automatyzacja” → wklej adres w pole „Webhook Make” → Zapisz.
3. W panelu demo kliknij „Następny dzień”: aplikacja wyśle JSON `{"data","przewiniecia","limit","aktywnosc","zrobione"}`. Make rozpozna strukturę.
4. Dodaj moduł **Google Sheets › Add a Row**: arkusz „Ostatnia Rolka”, karta „Historia”, kolumny zmapowane 1:1.
5. Włącz scenariusz (Scheduling: Immediately).

## Scenariusz 2: podsumowanie tygodnia e-mailem
1. Trigger: **Schedule** – co niedzielę o 18:00.
2. **Google Sheets › Search Rows** – karta „Historia”, sortowanie po dacie malejąco, limit 7.
3. **Tools › Text aggregator** – złącz wiersze w tekst `data;przewiniecia;limit;aktywnosc;zrobione`.
4. **OpenAI (albo HTTP do Pollinations)** – system prompt: treść `PROMPT_SUMMARY` z `app.js`; user: `LIMIT: {{limit}}\nHISTORIA: {{tekst}}`.
5. **JSON › Parse JSON** – pola `podsumowanie`, `nowy_limit`, `uzasadnienie_limitu`.
6. **Email › Send an email** – temat „Twój tydzień z Ostatnią Rolką”, treść: 3 zdania i propozycja limitu z informacją, że zmienia się dopiero po akceptacji w aplikacji.

Moduł HTTP dla Pollinations: POST `https://text.pollinations.ai/openai`, nagłówek `Content-Type: application/json`, body `{"model":"openai","response_format":{"type":"json_object"},"messages":[{"role":"system","content":"…"},{"role":"user","content":"…"}]}`.
