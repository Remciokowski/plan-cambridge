# Cambridge+ — instalacja krok po kroku

Dwie części: **GitHub** (loguje się i pobiera dane) oraz opcjonalnie **bikowski.media**
(ładny panel pod Twoją domeną). Najpierw GitHub — bez niego nie ma danych.

---

## CZĘŚĆ 1 — GitHub (silnik + darmowy panel)

### 1. Załóż konto i repozytorium
1. Wejdź na https://github.com i załóż konto (jeśli nie masz).
2. Prawy górny róg → **+** → **New repository**.
3. **Repository name:** `plan-cambridge` (dowolna nazwa, zapamiętaj ją).
4. **Private** (prywatne — zalecane).
5. Zaznacz **Add a README file**.
6. **Create repository**.

### 2. Wgraj pliki projektu
1. Na stronie repo: **Add file → Upload files**.
2. Z folderu `cambridge-plus` przeciągnij do okna:
   - pliki: `sync.py`, `scrape_core.js`, `config.json`, `requirements.txt`, `README.md`
   - **cały folder `public`** (przeciągnij folder — struktura się zachowa).
   - `.github` i `.gitignore` pomiń — folder `.github` jest ukryty, zrobimy go ręcznie w kroku 3.
3. Na dole **Commit changes**.

### 3. Dodaj plik automatu (ręcznie)
1. **Add file → Create new file**.
2. W polu nazwy wpisz dokładnie: `.github/workflows/sync.yml`
   (po wpisaniu `/` GitHub sam utworzy foldery).
3. Wklej całą zawartość pliku `.github/workflows/sync.yml` z projektu.
4. **Commit changes**.

### 4. Wpisz login i hasło (sekrety)
1. **Settings** (górne menu repo) → po lewej **Secrets and variables → Actions**.
2. **New repository secret**:
   - **Name:** `AZURE_EMAIL`  → **Secret:** Twój szkolny e-mail → **Add secret**.
3. Jeszcze raz **New repository secret**:
   - **Name:** `AZURE_PASSWORD` → **Secret:** hasło do logowania uczelni → **Add secret**.

> Hasło widzi tylko GitHub (szyfrowane). Nie ma go w kodzie ani na stronie.

### 5. Włącz zapis dla automatu
1. **Settings → Actions → General**.
2. Zjedź na dół do **Workflow permissions**.
3. Zaznacz **Read and write permissions** → **Save**.

### 6. Uruchom po raz pierwszy
1. Górne menu → **Actions**. Jeśli pojawi się komunikat o włączeniu workflow —
   kliknij **I understand my workflows, go ahead and enable them**.
2. Po lewej kliknij **Sync Cambridge** → po prawej **Run workflow** → **Run workflow**.
3. Poczekaj 2–4 minuty (odśwież stronę). Zielony ptaszek = sukces.
4. (Kontrola) Kliknij zakończony przebieg → **sync** → rozwiń
   **„Pobranie danych z Cambridge”**. Powinny być liczby pobranych zajęć.
   Jeśli czerwony krzyżyk — sprawdź, czy e-mail i hasło w sekretach są poprawne.

### 7. Włącz stronę (GitHub Pages)
> Rób to **po** pierwszym udanym przebiegu — dopiero wtedy istnieje gałąź `gh-pages`.
1. **Settings → Pages**.
2. **Source:** Deploy from a branch.
3. **Branch:** wybierz **gh-pages**, katalog **/(root)** → **Save**.
4. Odśwież po minucie — na górze pojawi się adres strony.

### 8. Gotowe
- Panel: `https://TWOJA-NAZWA.github.io/plan-cambridge/`
- Kalendarz (do subskrypcji): `https://TWOJA-NAZWA.github.io/plan-cambridge/plan_zajec.ics`

Dane odświeżają się same kilka razy dziennie. Chcesz wymusić teraz —
**Actions → Sync Cambridge → Run workflow**.

---

## CZĘŚĆ 2 — Panel pod bikowski.media/cambridge (opcjonalnie)

Panel stoi na Twoim hostingu, a dane bierze z GitHuba.

1. Otwórz plik `public/config.js` i wpisz swój adres z kroku 8:
   ```js
   window.CAMBRIDGE_DATA = "https://TWOJA-NAZWA.github.io/plan-cambridge/data.json";
   window.CAMBRIDGE_ICS  = "https://TWOJA-NAZWA.github.io/plan-cambridge/plan_zajec.ics";
   ```
2. FileZillą wgraj **zawartość folderu `public/`** do `www/cambridge/` na OVH.
3. Wejdź na https://bikowski.media/cambridge/ — gotowe.

(Jeśli wgrywałeś kiedyś starą wersję PHP do `www/cambridge/`, usuń stare pliki przed wgraniem nowych.)

---

## iPhone — jak aplikacja
W Safari otwórz panel → przycisk **Udostępnij** → **Do ekranu początkowego**.
Otworzy się pełnoekranowo, bez paska przeglądarki.

## Dodawanie innych kierunków (opcjonalnie)
W pliku `config.json`, w sekcji `programs`, dodajesz wpisy z filtrami wyszukiwarki Cambridge.
Identyfikatory kierunków i trybów podejrzysz w zakładce „Kierunki” (lista `options` w danych).
Po zmianie `config.json` uruchom ponownie workflow.
