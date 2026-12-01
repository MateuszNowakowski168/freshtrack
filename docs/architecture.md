# Architektura FreshTrack

Ten dokument opisuje stan wynikający z kodu i konfiguracji repozytorium. Sekcja „Możliwy plan rozwoju” jest propozycją, a nie opisem wdrożonych funkcji.

## Jak działa aplikacja obecnie

### Frontend i spiżarnia

- Cloudflare Workers Assets serwuje statyczne pliki z `public/` (HTML, CSS i JavaScript). Konfiguracja w `wrangler.jsonc` kieruje żądania `/api/*` najpierw do Workera.
- Dane produktów są zapisywane w `localStorage` przeglądarki pod kluczem `freshtrack.products.v1`. Obejmuje to produkty, ich ilości, kategorie, notatki, daty i status zużycia.
- Spiżarnia nie jest zapisywana na serwerze. Aplikacja nie ma kont użytkowników ani synchronizacji między urządzeniami. Usunięcie danych przeglądarki może usunąć lokalną kopię; dostępny eksport pobiera plik JSON.
- Historia czatu (`chatHistory`) istnieje tylko w pamięci bieżącej karty. Nie trafia do `localStorage`; odświeżenie strony ją usuwa. Przycisk „Nowa rozmowa” czyści ją od razu.

### Żądanie czatu i dane

Gdy użytkownik wysyła wiadomość, frontend wywołuje `POST /api/chat` i buduje kontekst z:

- maksymalnie 40 niewykorzystanych produktów, których data ważności przypada dziś lub później; przekazuje wyłącznie nazwę, ilość i datę,
- maksymalnie 8 ostatnich wiadomości z bieżącej rozmowy.

Nie wysyła notatek, całej spiżarni ani produktów zużytych lub po terminie. Wysłane wiadomości tekstowe mogą zawierać dane wpisane przez użytkownika.

Worker sprawdza metodę i typ treści, ogranicza surowe ciało żądania do 64 KiB i waliduje strukturę, zanim skorzysta z usługi AI. Walidacja dopuszcza do 40 produktów (nazwa do 80 znaków, poprawna data dziś lub później, ilość całkowita od 1 do 999) i od 1 do 8 wiadomości. Wiadomość użytkownika może mieć do 1200 znaków, wiadomość asystenta do 5000, a łączny tekst historii do 16 000 znaków. Ostatnia wiadomość musi pochodzić od użytkownika. Nieprawidłowe żądanie jest odrzucane.

Po walidacji Worker przekazuje OpenRouterowi prompt systemowy FreshTrack, dane wybranych produktów i wiadomości z historii, używając endpointu chat completions i routera `openrouter/free`. Klucz `AI_API_KEY` jest konfigurowany jako sekret Workera (`wrangler secret put AI_API_KEY`); kod przeglądarki go nie otrzymuje. FreshTrack akceptuje odpowiedź tylko wtedy, gdy identyfikator modelu zwrócony przez usługę kończy się na `:free`. To sprawdzenie nie jest deklaracją zasad przechowywania ani wykorzystywania danych przez OpenRouter i samo nie stanowi gwarancji właściwości dostawcy.

Odpowiedź wraca przez Worker do przeglądarki i jest dopisywana do historii w pamięci karty. Żądanie do dostawcy ma limit czasu 45 sekund; odpowiedź dostawcy jest odczytywana z limitem 24 KiB, a zwracany tekst ograniczony do 5000 znaków. Asystent nie wykonuje wyszukiwania w internecie. Ustawienie `max_tokens: 900` ogranicza generowanie po stronie żądania, ale nie oznacza, że dostawca gwarantuje cenę lub dostępność.

### Przepływ danych

```mermaid
flowchart LR
    Browser["Przeglądarka<br/>UI i historia czatu w pamięci karty"]
    Local["localStorage<br/>pełna lokalna spiżarnia, w tym notatki"]
    Assets["Cloudflare Workers Assets<br/>statyczny frontend"]
    Worker["Cloudflare Worker<br/>POST /api/chat<br/>limit 64 KiB i walidacja"]
    Limiter["UsageLimiter Durable Object<br/>SQLite: identyfikator HMAC i czasy żądań"]
    OpenRouter["OpenRouter API<br/>openrouter/free"]

    Browser -->|"zapis/odczyt produktów"| Local
    Browser -->|"GET strony, JS i CSS"| Assets
    Browser -->|"do 40 produktów (nazwa, ilość, data)<br/>i do 8 wiadomości"| Worker
    Worker -->|"sprawdzenie limitu"| Limiter
    Worker -->|"prompt, wybrane produkty i wiadomości"| OpenRouter
    OpenRouter -->|"tekst odpowiedzi"| Worker
    Worker -->|"odpowiedź"| Browser
```

### Limity i przechowywanie po stronie serwera

Cloudflare Worker korzysta z jednego Durable Object `UsageLimiter` z trwałym SQLite. Przed sprawdzeniem limitu Worker tworzy HMAC-SHA-256 adresu klienta z użyciem sekretu `AI_API_KEY`; do Durable Object przesyła skrót, a nie sam adres. Tabela `ai_requests` przechowuje skróty klientów oraz znaczniki czasu, nie zawartość czatu ani produkty.

Limity są kroczące i egzekwowane atomowo w Durable Object:

| Zakres | Limit |
| --- | --- |
| Jeden klient | 5 żądań w 15 minut |
| Jeden klient | 25 żądań w 24 godziny |
| Wszyscy klienci łącznie | 300 żądań w 24 godziny |

Wiersze starsze niż 24 godziny są usuwane podczas sprawdzania limitu. Kod ogranicza też liczbę klientów widzianych w ostatnich 24 godzinach do 10 000; kolejny nowy identyfikator otrzymuje odmowę z ponowieniem po 60 sekundach. Limiter opiera się na adresie IP widzianym przez Cloudflare, nie na koncie użytkownika.

### Uruchamianie lokalne

`npm start` uruchamia serwer Node z `server.mjs`, który udostępnia pliki `public/` i obsługuje `/api/chat`. W tym trybie limiter jest w pamięci procesu, a nie w Durable Object; po restarcie jego stan znika. Wdrożeniową konfigurację Cloudflare opisuje `wrangler.jsonc`, a testy uruchamia `npm test`.

## Aktualne ograniczenia i wyzwania

- Produkty są związane z konkretną przeglądarką i urządzeniem; brak konta oznacza brak synchronizacji, współdzielenia i serwerowego odzyskiwania spiżarni.
- Lokalny `localStorage` nie jest kopią zapasową. Eksport jest ręcznym pobraniem JSON, a aplikacja nie ma automatycznego importu/odtwarzania.
- Dane wysłane do czatu opuszczają przeglądarkę i są przekazywane OpenRouterowi. Kod ogranicza zakres danych wysyłanych przez aplikację, ale nie określa ani nie potwierdza polityki retencji, użycia, lokalizacji czy dostępu po stronie dostawcy.
- `openrouter/free` może zależeć od dostępności usług i modeli dostawcy. Kod sprawdza zwrócony sufiks `:free`, ale nie gwarantuje dostępności ani zachowania dostawcy.
- Limit 300 żądań na 24 godziny jest wspólny dla wszystkich użytkowników; przy większym ruchu może ograniczyć korzystanie przez całą aplikację. Limiter Durable Object i jego SQLite służą wyłącznie do limitowania, nie do przechowywania produktów.
- Worker zwraca błędy czatu przy braku sekretu, przekroczeniu limitu, timeoutach lub błędach dostawcy. Kod zapisuje część błędów do `console.error`; repozytorium nie definiuje osobnego dashboardu, alertów ani procedury backupu.
- `wrangler.jsonc` ustawia `workers_dev: true`. W repozytorium nie ma skonfigurowanej domeny produkcyjnej ani osobnego środowiska stagingowego.

## Możliwy plan rozwoju — rekomendacje, nie stan wdrożony

1. **Pozostać przy lokalnej spiżarni, jeśli wystarcza jedno urządzenie.** Utrzymywać jasną informację o `localStorage` i ręcznym eksporcie; nie dodawać bazy ani kont bez konkretnej potrzeby.
2. **Jeśli potrzebna będzie synchronizacja lub odzyskiwanie danych:** najpierw określić model danych, własność spiżarni i proces importu z obecnego eksportu JSON. Dopiero wtedy dodać D1 jako serwerową bazę produktów. Sama baza D1 nie zapewnia synchronizacji ani kontroli dostępu.
3. **Dodać uwierzytelnianie i synchronizację tylko razem z wymaganiami produktu.** Przed udostępnieniem danych między urządzeniami zaprojektować powiązanie użytkownik–spiżarnia, autoryzację każdego odczytu i zapisu, zachowanie przy konfliktach oraz sposób usunięcia konta i danych. Zmiany powinny być opt-in i uwzględniać migrację oraz eksport danych użytkownika.
4. **Przed większym ruchem wdrożyć obserwowalność:** mierzyć zagregowane kody odpowiedzi, timeouty, wykorzystanie limitu globalnego i błędy Durable Object/dostawcy. Nie logować treści czatu, nazw produktów, sekretów ani niepotrzebnych identyfikatorów; ustalić retencję logów.
5. **Ustalić proces wdrożeń i odtwarzania:** oddzielić preview/staging od produkcji, sprawdzić konfigurację sekretów i ścieżkę rollbacku. Jeśli D1 zostanie dodane, skonfigurować i regularnie testować kopie zapasowe oraz odtworzenie. Dla obecnej lokalnej spiżarni przypominać użytkownikowi o eksporcie; Durable Object SQLite limitera nie jest kopią danych spiżarni.
