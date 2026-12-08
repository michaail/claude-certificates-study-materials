# 📘 Kompendium do egzaminu CCDV-F (Claude Certified Developer – Foundations)

Ten dokument stanowi zbiorczą ściągawkę z **wszystkich 8 domen** egzaminu **CCDV-F**, ze szczególnym uwzględnieniem kluczowych mechanizmów, decyzji architektonicznych oraz typowych pułapek egzaminacyjnych.

---

## 🗺️ Struktura egzaminu i wagi domen

> **Uwaga o zmianie blueprintu:** Od **7 grudnia 2026 r.** wyraźnie wzrosły wagi domen **Eval, Testing, and Debugging** (do 10%) oraz **Claude Code** (do 8%). Poniższa tabela uwzględnia oba punkty odniesienia.

| # | Domena | Waga (do 6.12.2026) | Zmiana od 7.12.2026 |
| :--- | :--- | :---: | :--- |
| 1 | **Applications and Integration** | 33,1% | Nadal największa domena |
| 2 | **Model Selection and Optimization** | 16,8% | Trzon optymalizacji |
| 3 | **Agents and Workflows** | 14,7% | Trzon architektury |
| 4 | **Prompt and Context Engineering** | 11,0% | Jakość i kontekst |
| 5 | **Tools and MCPs** | 10,6% | Integracje i skalowanie |
| 6 | **Security and Safety** | 8,1% | Bezpieczeństwo (Defense in Depth) |
| 7 | **Claude Code** | 3,1% | **Rośnie do 8%** |
| 8 | **Eval, Testing, and Debugging** | 2,6% | **Rośnie do 10%** |

---

## ⚙️ 1. Applications and Integration

### 📡 Kontrakt Messages API (`POST /v1/messages`)
API jest **bezstanowe** — w każdym żądaniu przesyłasz historię rozmowy w tablicy `messages` z naprzemiennymi rolami `user` i `assistant`.

* **Nagłówki HTTP:** `x-api-key`, `anthropic-version` (wymagany), `content-type: application/json`, opcjonalny `anthropic-beta`.
* **Pola wymagane:** `model`, `max_tokens` (`0` pozwala rozgrzać Prompt Cache bez generowania tekstu), `messages`.
* **Kluczowe pola opcjonalne:**
  * `system` — zawsze na **głównym poziomie** JSON (nie jako rola w `messages`), z opcjonalnym `cache_control` (`ephemeral`, `ttl`: `5m` lub `1h`).
  * `tools` i `tool_choice` (`auto`, `any`, `tool`, `none`).
  * `thinking` (`enabled`, `adaptive`, `disabled` + `budget_tokens`).
  * `stream: true` — wymagane przez SDK przy dużych limitach `max_tokens` (ochrona przed timeoutami HTTP).
  * `stop_sequences` — własne ciągi zatrzymujące generowanie.
* **Nowe modele (Claude 4.7+ / API od 2026-10-21):** Parametry próbkowania (`temperature`, `top_p`, `top_k`) nie są obsługiwane i zwracają błąd `400`.

### 📥 Odpowiedź (Response) i `stop_reason`
* **Metadane:** `id`, `role` (`"assistant"`), `content` (tablica bloków: `thinking`, `text`, `tool_use`), `usage` (`input_tokens`, `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`) oraz nagłówek HTTP `request-id`.
* **Wartości `stop_reason`:**
  * `end_turn` — naturalny koniec odpowiedzi.
  * `tool_use` — model zleca wywołanie narzędzia; wynik `tool_result` odsyłasz jako wiadomość `user`.
  * `max_tokens` — odpowiedź ucięta mimo HTTP `200` (ryzyko urwanego JSON-a).
  * `stop_sequence` — trafienie na ciąg z `stop_sequences`.
  * `pause_turn` — wstrzymanie długiej tury serwerowej do wznowienia.
  * `refusal` — odmowa bezpieczeństwa (szczegóły w `stop_details`).

### 🌊 Streaming SSE (`stream: true`)
Kolejność zdarzeń w strumieniu:
1. `message_start` — metadane + początkowe `usage`.
2. `content_block_start` — start bloku (`index`, typ: `thinking`, `text` lub `tool_use`).
3. `content_block_delta` — fragmenty:
   * `text_delta` (`delta.text`),
   * `input_json_delta` (`delta.partial_json`) — **buforuj jako string i parsuj dopiero po `content_block_stop`**,
   * `thinking_delta` (`delta.thinking`) + końcowa `signature_delta`.
4. `content_block_stop` — zamknięcie bloku (wiadomość może mieć wiele bloków).
5. `message_delta` — końcowy `stop_reason` oraz **skumulowane** `usage` (nie sumuj po chunkach).
6. `message_stop` — koniec strumienia.
* Zdarzenia dodatkowe: `ping` (ignoruj) i `error` (np. `overloaded_error`).

### 🧭 Dobór interfejsu Claude

| Interfejs | Kto zarządza pętlą / runtime'em | Kiedy wybrać |
| :--- | :--- | :--- |
| **Messages API / Client SDK** *(Python, TS, Go, Java, C#, PHP, Ruby)* | **Ty** (pełna kontrola w kodzie) | Pojedyncze zapytania, deterministyczne workflowy, własny stan w bazie, języki poza Python/TS |
| **Message Batches API** | **Anthropic** (kolejka do 24h) | Masowe przetwarzanie w tle i evals (**50% taniej**), brak wymogu ZDR |
| **Claude Agent SDK** *(Python, TS)* | **Pętla: SDK / Infra: Ty (VPC/CI)** | Autonomiczni agenci z plikami, Bash, MCP, hookami i subagentami we własnym środowisku |
| **Claude Managed Agents** | **Anthropic** (hostowany harness) | Długotrwałe, asynchroniczne sesje bez utrzymywania własnej infrastruktury kontenerowej |
| **Claude Code CLI** | **Człowiek** lub skrypt (`claude -p`) | Praca w terminalu lub szybkie wywołanie pętli agenta z CI (`-p --output-format json`) |

### ⚠️ Pułapki egzaminacyjne (Domena 1)
* **Idempotencja:** Kluczem idempotencji musi być **deterministyczny hash z identyfikatorów biznesowych** — nigdy `tool_use.id` ani losowy UUID.
* **Podwójny retry:** Przy własnej pętli ponowień ustaw `max_retries=0` w SDK, **nie ponawiaj HTTP `400`** i dodawaj jitter **powyżej** wartości z nagłówka `Retry-After`.
* **Typy hooków:** Lokalna, deterministyczna blokada w `.claude/settings.json` to hook **`command`**, a wysyłka zdarzeń do systemu audytowego to hook **`http`**.

---

## 🎛️ 2. Model Selection and Optimization

* **Routing modeli:**
  * **Haiku:** guardrails, klasyfikacja, ekstrakcja, subagenty o prostych zadaniach (niski koszt i latencja).
  * **Sonnet:** domyślny wybór produkcyjny — najlepszy balans jakości, szybkości i ceny.
  * **Opus:** najtrudniejsze rozumowanie, złożona architektura i krytyczne analizy.
* **Prompt Caching:** Obniża koszt i latencję powtarzalnych prefiksów (`tools` → `system` → `messages`). Wymaga **deterministycznej kolejności** definicji — każda zmiana w prefiksie unieważnia cache.
* **Message Batches API:** 50% rabatu dla zadań asynchronicznych (do 24h).
* **Extended Thinking:** Zwiększa jakość rozumowania przez budżet tokenów (`budget_tokens`).
* **Structured Outputs:** Gwarantuje zgodność odpowiedzi ze schematem JSON (`strict: true`).

### ⚠️ Pułapki egzaminacyjne (Domena 2)
* **Extended Thinking + `tool_choice`:** Wymuszone tryby `any` oraz `tool` zwracają błąd API przy włączonym Extended Thinking — dozwolone są wyłącznie `auto` oraz `none`.
* **ZDR (Zero Data Retention):** Zarówno **Files API**, jak i **Message Batches API** przechowują dane po stronie dostawcy, więc kolidują ze ścisłym ZDR (używaj dokumentów inline w Messages API).

---

## 🤖 3. Agents and Workflows

Fundamentem jest **Augmented LLM** (model + wyszukiwanie + narzędzia + pamięć). **Złota zasada:** zawsze zaczynaj od najprostszego przewidywalnego **Workflow**, zanim zbudujesz autonomicznego agenta.

### 🛤️ Wzorce Workflow vs Autonomous Agent

| Wzorzec | Mechanizm | Kiedy stosować |
| :--- | :--- | :--- |
| **Prompt Chaining** | Liniowa sekwencja kroków z opcjonalnymi bramkami walidacji (*gates*) w kodzie | Stałe, przewidywalne etapy (np. plan → tekst → tłumaczenie) |
| **Routing** | Klasyfikator kieruje zapytanie do wyspecjalizowanego promptu lub modelu | Rozłączne kategorie zapytań, optymalizacja kosztów (Haiku vs Sonnet) |
| **Parallelization (Sectioning)** | Podział na **z góry znane, niezależne** podzadania uruchamiane równolegle | Guardrail + główna odpowiedź; tłumaczenie na wiele języków naraz |
| **Parallelization (Voting)** | Wielokrotna równoległa ocena **tego samego wejścia** + próg zgodności | Krytyczne decyzje (audyt bezpieczeństwa, moderacja treści) |
| **Orchestrator-Workers** | Centralny LLM dynamicznie wyznacza **nieznaną z góry** liczbę podzadań i syntetyzuje wynik | Zmiany w wielu plikach repozytorium o nieznanym wcześniej zakresie |
| **Evaluator-Optimizer** | Pętla: Generator tworzy wynik, Ewaluator ocenia według kryteriów i odsyła feedback | Gdy istnieją **mierzalne kryteria** i kolejne rundy poprawiają wynik (wymagany limit pętli!) |
| **Autonomous Agent** | Otwarta pętla: planowanie → narzędzia → sygnał ze środowiska (testy/API) → korekta | Otwarte problemy, których liczby kroków nie da się zaprogramować z góry |

### 🛠️ Zasady ACI (Agent-Computer Interface) i Poka-yoke
* **Poka-yoke** = odporność na błędy przez samą konstrukcję narzędzia (zamiast dopisywania ostrzeżeń w prompcie):
  * Wymagaj **ścieżek bezwzględnych** zamiast względnych.
  * Zastępuj ręczne liczenie numerów linii podmianą po unikalnym fragmencie tekstu.
  * Zawężaj parametry przez `enum`, `strict: true` i jednoznaczne opisy (`description`).
  * Zwracaj `is_error: true` ze **zwięzłym, naprawczym komunikatem** (nie 180-liniowym stack trace'em) oraz stosuj twardy limit iteracji pętli.

### 🔐 6-etapowy łańcuch uprawnień (Claude Agent SDK)
Kolejność ewaluacji przy każdym wywołaniu narzędzia:
1. **`PreToolUse` (Hook)** — może natychmiast zablokować (`deny`), wstrzymać (`defer`) lub zatwierdzić (`allow`).
2. **Reguły `deny`** (`disallowed_tools`, `settings.json`, `managed-settings.json`) — **zawsze wygrywają**, nawet z `allow` z hooka.
3. **Reguły `ask`** — sprawdzane **przed** `permissionMode`.
4. **`permissionMode`** (`default`, `acceptEdits`, `dontAsk`, `bypassPermissions`).
5. **Reguły `allow`** (`allowed_tools`).
6. **Callback `can_use_tool`** — ostateczna weryfikacja programistyczna lub interakcja z człowiekiem.

### ⚠️ Pułapki egzaminacyjne (Domena 3)
* **`bypassPermissions` (etap 4.):** Omija `allowed_tools` (5.) i `can_use_tool` (6.), ale **nie omija** `PreToolUse` (1.), `deny` (2.) ani `ask` (3.).
* **Asymetria `PreToolUse`:** Jawne `allow` w hooku **pomija** `can_use_tool` (dla pozostałych przypadków zwracaj pusty obiekt `{}`), ale **nie nadpisze** twardej reguły `deny` z etapu 2.
* **Reguła `ask` w bezinteraktywnym CI:** Bez obsługi callbacka kończy się automatyczną odmową (proces się nie zawiesza). Rozwiązania: `setting_sources=[]` (odcina lokalne `.claude/settings.json`, ale **nie wyłącza** `managed-settings.json`), `can_use_tool`, lub `permissionDecision: "defer"` w `PreToolUse` (`stop_reason: "tool_deferred"`).
* **Subagenty:** Mają **izolowane okno kontekstowe** (chronią orkiestratora przed *context rot*), ale **dziedziczą `bypassPermissions`** po agencie głównym.

---

## 📝 4. Prompt and Context Engineering

* **Struktura promptu:** Używaj tagów XML do separacji danych od instrukcji, przykładów **few-shot** dla precyzji formatu oraz jawnych reguł uziemienia (*grounding* — odpowiadaj wyłącznie na podstawie dostarczonego kontekstu, inaczej przyznaj brak danych).
* **Zarządzanie kontekstem:**
  * Szacuj rozmiar żądania przed wysłaniem za pomocą **`count_tokens`**.
  * Przeciwdziałaj ***context rot*** (spadkowi jakości wraz ze wzrostem długości historii) przez: kompakcję/streszczanie historii, izolację kontekstu w subagentach oraz zwięzłe zwrotki narzędzi.

---

## 🔌 5. Tools and MCPs (Model Context Protocol)

### 🧩 Architektura i 3 prymitywy MCP
MCP (JSON-RPC 2.0) rozwiązuje problem integracji $M \times N$. **Host MCP** utrzymuje klientów MCP połączonych **1:1** z serwerami.

| Prymityw | Kto steruje? | Rola |
| :--- | :--- | :--- |
| **Tools** | **Model (LLM)** | Wykonywanie akcji i operacji z efektami ubocznymi |
| **Resources** | **Aplikacja (Host)** | Dane tylko do odczytu wstrzykiwane jako kontekst (schematy, logi) |
| **Prompts** | **Użytkownik** | Szablony poleceń wywoływane świadomie przez człowieka |

### 📡 Transporty MCP
* **`stdio`:** Serwer lokalny jako podproces (`stdin`/`stdout`), brak narzutu sieci.
* **`Streamable HTTP`:** Serwer zdalny/wielodostępny (zastąpił starszy HTTP+SSE), uwierzytelnianie **OAuth 2.1** per użytkownik + walidacja nagłówka **`Origin`** (ochrona przed DNS rebinding).

### 📈 Skalowanie dużej liczby narzędzi i danych

| Mechanizm | Rozwiązywany problem | Jak działa |
| :--- | :--- | :--- |
| **Tool Search** (`defer_loading: true`) | Dziesiątki definicji schematów (np. 80+ narzędzi MCP) spalających tokeny od 1. tury | Dociąga na żądanie tylko kilka pasujących schematów |
| **Programmatic Tool Calling (PTC)** (`allowed_callers`) | Wielokrotne rundy modelu i ogromne surowe `tool_result` (pętle, filtrowanie, agregacja) | Skrypt Pythona działa w **sandboxie Anthropic**, ale **Twoje narzędzia nadal wykonują się w Twoim backendzie**; API wstrzykuje `tool_result` z `container.id` prosto do sandboxa (0 tokenów surowego JSON-a w kontekście LLM) |
| **Agent Skills** (`SKILL.md`) | Rozbudowane procedury i playbooki firmowe | Progresywne ładowanie: na start tylko metadane (`name`, `description`), pełna treść dopiero po dopasowaniu |

```json
{
  "tools": [
    { "type": "tool_search_tool_regex_20251119", "name": "tool_search_tool_regex" },
    { "type": "code_execution_20250825", "name": "code_execution" },
    {
      "name": "get_customer_invoices",
      "description": "Pobiera listę faktur JSON dla customer_id.",
      "input_schema": {
        "type": "object",
        "properties": { "customer_id": { "type": "string" } },
        "required": ["customer_id"],
        "additionalProperties": false
      },
      "defer_loading": true,
      "allowed_callers": ["code_execution_20250825"]
    }
  ]
}
```

---

## 🛡️ 6. Security and Safety

**Zasada naczelna: Defense in Depth (Obrona w głąb).** Nigdy nie opieraj twardego bezpieczeństwa wyłącznie na instrukcji w prompcie.

* **Wektory ataku:**
  * *Direct Prompt Injection* — próba nadpisania zasad wprost przez użytkownika.
  * *Indirect Prompt Injection* — złośliwe polecenia ukryte w zewnętrznych danych (e-mail, PDF, strona WWW, wynik MCP).
  * *XML Tag Spoofing* — wstawienie fałszywego tagu zamykającego sekcję danych (ograniczaj przez escapowanie, np. `html.escape`, lub losowe separatory).
* **Trzy warstwy Guardrails:**
  1. **Prompt (probabilistyczna):** separacja XML, uziemienie, reguły odmowy.
  2. **Klasyfikator Guardrail (probabilistyczna):** szybki model (np. Haiku) uruchamiany równolegle (*Sectioning*) lub jako filtr wejścia/wyjścia.
  3. **Kod i uprawnienia (deterministyczna):** zasada najmniejszych uprawnień, walidacja w backendzie, hooki `PreToolUse`, reguły `deny` i akceptacja człowieka (**HITL**).
* **Klucze API i PII:**
  * `ANTHROPIC_API_KEY` wyłącznie w **Backend Proxy** (menedżer sekretów, osobne klucze `dev`/`prod`, limity wydatków, rotacja) — nigdy w buildzie SPA/mobile.
  * Maskuj PII przed logowaniem (zapisuj `request-id` i `stop_reason`, nie pełne prompty); przy wymogach regulacyjnych włącz **ZDR**.

### ⚠️ Pułapki egzaminacyjne (Domena 6)
* Równoległy guardrail na Haiku działa dla generowania tekstu, ale **nie zatrzyma efektu ubocznego narzędzia** (np. `issue_refund`) — przy akcjach zapisu kontrola musi zadziałać **przed** wykonaniem.

---

## 💻 7. Claude Code

### 📂 5-warstwowa hierarchia konfiguracji (od najwyższego priorytetu)

| Priorytet | Warstwa | `settings.json` (**nadpisywanie**) | `CLAUDE.md` (**sumowanie addytywne**) |
| :---: | :--- | :--- | :--- |
| **1** | **Managed (IT / MDM)** | `managed-settings.json` (nie do nadpisania) | Polityki firmowe ładowane zawsze |
| **2** | **Flagi CLI (sesja)** | `--model`, `--permission-mode`, `--allowedTools` | `-p`, `--append-system-prompt` |
| **3** | **Project Local** *(gitignored)* | `.claude/settings.local.json` | `CLAUDE.local.md` |
| **4** | **Project Shared** *(Git)* | `.claude/settings.json` | `CLAUDE.md`, `.claude/rules/*.md`, podkatalogi (**leniwe**) |
| **5** | **User Global** | `~/.claude/settings.json` | `~/.claude/CLAUDE.md` |

* **Skills (`.claude/skills/nazwa/SKILL.md`):** Progresywne ładowanie procedur (wywoływane automatycznie lub przez `/nazwa`).
* **Auto Memory (`MEMORY.md`):** Automatyczne notatki zapisywane przez samego Claude między sesjami (w odróżnieniu od ręcznie redagowanego `CLAUDE.md`).
* **Tryby uruchomienia:**
  * **Plan Mode (`--permission-mode plan` / `Shift+Tab`):** tryb **tylko do odczytu** do analizy i planowania bez edycji plików.
  * **Headless Mode (`claude -p "..."`):** tryb bezinteraktywny do CI/CD (`--output-format json` / `stream-json`). Wymaga jawnych `--allowedTools` i `--max-turns`, bo brak człowieka automatycznie odrzuca pytania o zgodę.

---

## 🧪 8. Eval, Testing, and Debugging

### ⚖️ Rodzaje ewaluacji i hierarchia graderów
Łącz **capability evals** (trudne przypadki, nowe funkcje) z **regression evals** (ochrona przed spadkiem jakości przed wdrożeniem *canary*).

1. **Grader kodowy (Code-based):** Pierwszy wybór — JSON Schema, regex, testy jednostkowe, **stan końcowy środowiska (*outcome*)**. Szybki, tani, deterministyczny.
2. **Grader modelowy (LLM-as-a-judge):** Ocena otwartych cech (ton, wierność faktom) według jawnej **rubryki** (uzasadnienie przed oceną). Wymaga kontroli *position bias* i kalibracji z ludźmi.
3. **Grader ludzki (Human grading):** Złoty standard do budowy *golden dataset* i kalibracji sędziego LLM.

### 🔍 Metryki i analiza śladów (*Traces*)
* **`pass^k` vs `pass@k`:** Dla stabilności produkcyjnej liczy się **`pass^k`** (wszystkie $k$ prób zakończone sukcesem), a nie samo `pass@k` (przynajmniej 1 udana próba).
* **Oceniaj rezultat końcowy (*outcome*)**, a nie sztywną kolejność wywołań narzędzi.
* **Izolacja błędów w śladach (`prompt → thinking → tool_use → tool_result → stop_reason`):**
  * *Integracja:* `stop_reason: max_tokens` przy HTTP `200`, błędy parsera SSE, brak retry.
  * *Narzędzia (ACI):* niejasne parametry, ścieżki względne, brak `is_error: true`.
  * *Model / Prompt:* brak uziemienia, sprzeczne instrukcje, dryf po zmianie snapshotu.

---

## ✅ Checklista błyskawicznej powtórki przed egzaminem

- [ ] Czy potrafisz z pamięci wymienić **6 etapów łańcucha uprawnień** i wskazać, co omija `bypassPermissions` oraz jawne `allow` w `PreToolUse`?
- [ ] Czy pamiętasz, że **Extended Thinking** wyklucza `tool_choice: any` i `tool_choice: tool`?
- [ ] Czy rozróżniasz, kiedy użyć **Tool Search** (za dużo definicji), **PTC** (za dużo rund i surowych wyników) oraz **Skills** (wiedza proceduralna)?
- [ ] Czy wiesz, że w **PTC** skrypt działa w sandboxie Anthropic, ale Twoje narzędzia wykonują się w Twoim backendzie?
- [ ] Czy pamiętasz o **deterministycznym hashu biznesowym** jako kluczu idempotencji i `max_retries=0` przy własnej pętli retry?
- [ ] Czy potrafisz rozróżnić **nadpisywanie** `settings.json` od **addytywnego** `CLAUDE.md` oraz nieprzekraczalność `managed-settings.json`?
- [ ] Czy pamiętasz o **`pass^k`** (stabilność), ocenianiu ***outcome*** oraz kalibracji sędziego **LLM-as-a-judge**?