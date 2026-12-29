# HOGWARTS: TAJEMNICE MAGII
## Dokumentacja projektu i pamięć robocza

**Ostatnia aktualizacja:** 29.12.2026  
**Cel dokumentu:** ograniczyć powtarzanie inspekcji, zachować decyzje projektowe i umożliwić wznowienie pracy bez ponownego rozpoznawania całego projektu.

---

## 1. Zasady pracy

1. Przed rozpoczęciem zadania sprawdź tę dokumentację oraz aktualny stan plików, jeśli są dostępne.
2. Nie wykonuj ponownie pełnej inspekcji zasobów, których zawartość została już sprawdzona. Wróć do inspekcji tylko wtedy, gdy pojawiła się nowa wersja, nowy plik albo konkretna niepewność.
3. Korzystaj z istniejących grafik, ikon, ramek, animacji i dźwięków. Nie twórz zastępczych ilustracji, jeśli odpowiedni asset już istnieje.
4. Nie deklaruj, że plik, asset, licencja lub funkcja zostały sprawdzone, jeśli nie zostały faktycznie sprawdzone.
5. Po każdej istotnej zmianie aktualizuj ten dokument: wersję gry, strukturę, wykorzystane assety, decyzje, znane problemy i następne kroki.
6. Zachowuj zgodność z urządzeniami mobilnymi. Użytkownik pracuje przede wszystkim na Androidzie i chce ograniczać ręczne przenoszenie plików oraz przełączanie aplikacji.
7. Nie obiecuj bezpośredniego zapisu do GitHuba, jeśli aktywne narzędzie GitHub nie jest dostępne w danej rozmowie.

## 2. Cel i koncepcja gry

**Hogwarts: Tajemnice Magii** to mobilna gra RPG/przygoda w świecie inspirowanym uniwersum Harry’ego Pottera. Ma łączyć eksplorację, fabułę, rozwój postaci, kolekcjonowanie zaklęć i taktyczne pojedynki.

Kierunek wizualny:
- kolekcjonerskie karty zaklęć i czytelny interfejs fantasy;
- atmosfera Hogwartu, tajemnic i magii;
- dopracowane portrety, ramki, ikony, animacje i efekty;
- inspiracje estetyką gier Hogwarts Magic Awakened i Hogwarts Legacy, bez kopiowania ich chronionych grafik, muzyki, modeli ani innych assetów.

Priorytetem jest spójna, przyczynowo-skutkowa fabuła oraz mechanika, która ma znaczenie dla przebiegu przygody.

## 3. Aktualny stan prototypu

### Znana wersja
- Prototyp `hogwarts_tajemnice_magii_v0_3_1.html` / `index.html` (w treści widnieje wersja 0.3.1.1).
- Jest to samodzielny plik HTML, uruchamiany bez instalacji.
- W rozmowie przygotowano również prototyp 0.4 jako plik `hogwarts_duel_v04.html`, ale nie potwierdzono, że został wgrany do repozytorium.

### Funkcje obecne w prototypie 0.3.1.1
- zakładki: Wyprawa, Pojedynek, Postać;
- demonstracyjna scena „Sala prób”;
- uczeń: 24/24 HP, 6/6 energii;
- kamienny strażnik: 30/30 HP;
- wybór celu jako osobny krok;
- talia zaklęć i przycisk rzucenia zaklęcia;
- dziennik pojedynku;
- przełącznik dźwięku i reset próby;
- demonstracyjna karta postaci i umiejętności;
- lokalny zapis wskazany w interfejsie.

To nadal prototyp. Nie należy przedstawiać demonstracyjnych elementów jako ukończonego systemu kampanii.

## 4. Repozytorium i publikacja

Repozytorium GitHub:
`SegiwGP/hogwarts-tajemnice-magii`

Wcześniej widziana zawartość katalogu głównego:
- `README.md`
- `hogwarts_tajemnice_magii_v0_3_1.html`
- `index.html`

GitHub Pages był konfigurowany dla gałęzi `main` i katalogu głównego.

**Ograniczenie workflow:** połączenie aplikacji GitHub w ChatGPT jest widoczne na koncie użytkownika, ale w części rozmów narzędzia GitHub nie są udostępniane modelowi. Nie zakładaj, że można wykonać commit/push. Jeśli narzędzie nie jest aktywne, przygotuj gotowy plik i jasno opisz najkrótszy sposób ręcznego przeniesienia.

## 5. Biblioteka assetów

Poniższe archiwa zostały wcześniej dodane przez użytkownika do Biblioteki. Pięć z nich zostało ponownie zmaterializowanych do środowiska roboczego 29.12.2026. Materializacja potwierdza dostęp do archiwum, ale nie jest równoznaczna z ponownym audytem każdego pliku wewnątrz.

### Archiwa z potwierdzoną materializacją
| Archiwum | Rola / wcześniejszy opis | Status |
|---|---|---|
| `kenney_fantasy-ui-borders.zip` | Ramki i obramowania UI; wcześniej podawano ok. 302 elementy | Archiwum dostępne |
| `Dark-Fantasy-Monsters-Bosses-Free-Starter-v1.0.zip` | Portrety potworów i bossów; wcześniej podawano 12 portretów | Archiwum dostępne |
| `Dark-Fantasy-RPG-Free-Starter-v1.0.zip` | Ikony, elementy UI, animacje i SFX | Archiwum dostępne |
| `fantasy_icons.zip` | Ikony fantasy, w tym pliki źródłowe PSD i podglądy | Archiwum dostępne |
| `Magic_Spells_FREE_Sampler.zip` | Dźwięki/efekty zaklęć WAV/OGG | Archiwum dostępne |

### Pozostałe archiwa wymienione przez użytkownika
| Archiwum | Przeznaczenie | Status |
|---|---|---|
| `Basic Spell Impacts.zip` | Efekty trafień/uderzeń zaklęć | W Bibliotece według historii; nie materializowano w tej sesji |
| `OGG Files.zip` | Dodatkowe dźwięki OGG | W Bibliotece według historii; nie materializowano w tej sesji |
| `WAV SFX.zip` | Dodatkowe efekty dźwiękowe WAV | W Bibliotece według historii; nie materializowano w tej sesji |

### Zasady wykorzystania assetów
- Najpierw przeszukaj istniejący katalog assetów i wykorzystaj odpowiednie zasoby.
- Nie importuj całych dużych paczek do aplikacji bez potrzeby. Wybieraj tylko używane pliki i optymalizuj je.
- Zachowuj oryginalne nazwy i źródła, a w projekcie prowadź mapę: plik → zastosowanie w grze.
- Przed dystrybucją komercyjną sprawdź licencję każdego wykorzystanego zasobu i zachowaj wymagane informacje o autorze/licencji.
- Nie zakładaj licencji na podstawie samej nazwy paczki. Weryfikuj dokument licencyjny konkretnego archiwum.
- Nie zastępuj dostępnych assetów tymczasowymi SVG/emoji bez uzasadnienia. Tymczasowe grafiki mogą służyć wyłącznie do testów, gdy odpowiedni asset nie jest dostępny.

## 6. Założenia mechaniki pojedynków

Docelowy pojedynek ma być taktyczny i czytelny na ekranie telefonu.

- Plansza/arena pokazuje postać gracza i przeciwników.
- Dotknięcie przeciwnika wybiera cel; cel nie powinien być automatycznie zmieniany bez działania gracza.
- Karta zaklęcia pokazuje ilustrację, nazwę, koszt energii, zasięg, opis efektu, rzadkość i poziom.
- Gracz wybiera kartę, następnie cel/obszar, widzi walidację, a potem potwierdza rzucenie.
- System tur i inicjatywy musi być jednoznaczny.
- Efekty wizualne i dźwiękowe powinny odpowiadać typowi zaklęcia i wynikowi akcji.
- Kategorie zaklęć: ofensywne, defensywne, kontrolujące, wsparcia i przywołania.
- W dalszym rozwoju: statusy, odporności, zasięgi, obszary działania, reakcje przeciwników i rozwój umiejętności.

## 7. Moduły docelowe

1. Pojedynek i talia zaklęć.
2. Karta postaci i rozwój.
3. Ekwipunek i przedmioty.
4. Mapa oraz eksploracja Hogwartu i okolic.
5. Dziennik, zadania i odkrycia.
6. Relacje i postacie niezależne.
7. Silnik przygody oraz prowadzenie fabuły przez AI Mistrza Gry.
8. Zapis, eksport i import postępu.

## 8. Kierunek techniczny

Rozważana architektura docelowa: React + TypeScript, CSS, własny silnik reguł RPG, warstwa zapisu danych i opcjonalna integracja AI. Nie traktuj tego jako już wdrożonej architektury. Aktualny prototyp HTML jest punktem wyjścia, a decyzję o migracji należy podejmować etapami, bez niepotrzebnego przepisywania działających elementów.

Priorytet: najpierw dopracować grywalny pojedynek, następnie rozwijać pozostałe moduły.

## 9. Plan najbliższych prac

1. Ustalić rzeczywisty plik bazowy, od którego kontynuujemy (repozytorium vs. prototyp 0.4).
2. Przygotować uporządkowany katalog wybranych assetów i mapę ich zastosowania.
3. Dopracować wygląd kart zaklęć z wykorzystaniem istniejących ramek i ikon.
4. Podmienić tymczasowe portrety na dostępne ilustracje pasujących przeciwników.
5. Podłączyć właściwe dźwięki i efekty zaklęć.
6. Rozwinąć walidację akcji, tury i zachowanie przeciwnika.
7. Po każdej iteracji przetestować działanie na ekranie telefonu.

## 10. Dziennik zmian

### 29.12.2026
- Zebrano w jednym dokumencie znane założenia gry, stan prototypu, repozytorium i inwentarz assetów.
- Potwierdzono dostępność pięciu archiwów ZIP przez materializację z Biblioteki.
- Nie wykonano pełnego audytu zawartości wszystkich archiwów ani wszystkich licencji.
- Ustalono, że nie należy ponawiać inspekcji tych samych zasobów bez konkretnej potrzeby.
