# Kindlewood

[English](README.md) | **Polski**

Przytulna wokselowa gra survivalowa na Windows — dla jednego gracza albo z przyjaciółmi w sieci lokalnej.
Zbuduj dom w żywej dolinie, broń świętego posągu, poznaj wieśniaków, eksploruj jaskinie i wyhoduj magiczną fasolę
aż do latających wysp.

> 🤖 **Vibecoded.** Kindlewood powstaje niemal w całości przy pomocy AI („vibe coding”): pomysły na grę są
> autora i graczy, a kod, modele z wokseli, dźwięki i większość zawartości tworzone są razem z asystentem AI (Claude).
> Gra zaczęła się jako prototyp w Godocie, potem trafiła do Unity 6, a teraz działa na własnym silniku napisanym w Rust.
> Mogą zdarzać się niedoróbki — gra zmienia się niemal codziennie.

To repozytorium zawiera tylko gotowe wersje gry do pobrania. Kod źródłowy nie jest tu publikowany.

![Wioska nad jeziorem](screenshots/village.jpg)

## Pobieranie i instalacja

1. Pobierz zip z [najnowszej wersji](https://github.com/damian5602/kindlewood/releases/latest).
2. Rozpakuj go w dowolnym miejscu i uruchom `Kindlewood.exe`.
3. Kolejne wersje gra pobiera sama — gdy pojawi się nowa, w prawym dolnym rogu menu głównego zobaczysz przycisk
   **Aktualizuj**.

**Wymagania:** Windows 10/11 (64-bit), karta graficzna z obsługą DirectX 12 albo Vulkan. Na słabszym komputerze wybierz
*Ustawienia → Grafika → Jakość grafiki → Niska*.

Masz starszą wersję (z Unity)? Zapisy i ustawienia przenoszą się same przy pierwszym uruchomieniu.

## Ostatnie nowości: 0.1.55–0.1.59-dev

- **Nowe głosy kaczek** — cztery zaakceptowane warianty kwakania z łagodniejszym brzmieniem i wyciszonymi końcówkami.

- **Przebudowane okna gry** — czytelniejszy ekwipunek, crafting, warsztat, handel, rozmowy, dziennik i skrzynie,
  wyszukiwanie w listach, filtr dostępnych receptur i **Napraw wszystko** z łącznym kosztem materiałów.
- **Gotowanie pozostaje widoczne** — wąski panel kuchni zostawia miejsce na siedzącą postać, ognisko i naczynie.
  Dolny HUD chowa się podczas gotowania i wraca po wstaniu.
- **Zwierzęta i animacje akcji** — płynniejsze czyszczenie piór i pływanie kaczki, bardziej
  poziomy lot sowy, kontakt siekiery z pniem dopasowany do uderzenia i krótkie zaczerwienienie brzegów ekranu po obrażeniach.

- **Narzędzia jednorącz z oczu** — siekiera, kilofy i pozostałe narzędzia są w prawej ręce w spoczynku, zamachu,
  ładowaniu mocnego ciosu i bloku. Lewa może trzymać pochodnię lub tarczę; łuk nadal korzysta z obu rąk.

- **Wygodniejsza eksploracja jaskiń** — szersze przejścia i szczeliny, wyższy strop korytarzy, większe drzwi podziemi
  i kamera, która przy przeszkodzie może przejść za drugie ramię. Generator sprawdza szeroką drogę do każdej sali.
- **Wybór łupów** — skrzynie w jaskiniach otwierają okno zawartości. Zabierz stos albo połowę; pustą skrzynię można
  spakować w całości i ponownie postawić młotkiem.
- **Poprawiony widok z oczu** — ręce i broń niżej, poprawiona siekiera, cięciwa i miejsce startu strzały,
  naturalniejsze nadgarstki i jedzenie. Widok rąk i przedmiotów można wyłączyć w ustawieniach rozgrywki.
- **477 animowanych efektów dźwiękowych** — łagodniejsze głosy zwierząt, kroki, materiały, walka, magia i otoczenie;
  mieszkańcy mają dłuższe, bardziej zróżnicowane frazy.
- **Mniej zbędnego renderowania** — rekwizyty jaskiń poza kadrem i nieużywane cienie są pomijane z zachowaniem
  oświetlenia i jakości obrazu. Większe wnętrza nadal mogą wymagać więcej pracy GPU.

W zapisach sprzed 0.1.55-dev wnętrza, łupy i stwory jaskiń odnawiają się według nowego układu. Odkryte wejścia i ekwipunek gracza zostają.
Wszyscy gracze LAN potrzebują tej samej wersji gry.

![Narzędzia jednorącz z oczu](screenshots/first_person_tools.jpg)

![Narzędzia i naprawa zbiorcza w warsztacie](screenshots/interface_workshop.jpg)

![Gotowanie przy ognisku](screenshots/cooking_sidebar.jpg)

![Eksploracja jaskini zza pleców](screenshots/caves_third_person.jpg)

## Wcześniejsze nowości: 0.1.51

- **Własny silnik gry** — Kindlewood nie działa już na Unity: szybciej się uruchamia i płynniej działa.
- **Święty posąg** — zbuduj go w ciągu pierwszych 2 dni. Dopóki stoi, odradzasz się przy łóżku (albo przy posągu);
  bez niego nie ma odrodzenia, a klątwa co dzień wzmacnia głód, zimno i potwory. Co 3. noc fala szkieletów idzie
  na posąg — broń go i naprawiaj.
  Cele świata prowadzą do pierwszego posągu. W nowym świecie możesz włączyć powrót do ostatniego świtu po śmierci całej drużyny bez posągu. Tracisz wtedy postępy od świtu.
- **Walka 2.0** — serie ciosów, mocny cios przełamujący gardę, blok i parowanie z kontratakiem, uniki, przyklejenie
  do celu, wytrzymałość, trafienia w głowę i plecy; przed ciosem wróg błyska na biało (blokuj) albo na czerwono (uskakuj).
- **Budowanie** — wyznacz młotkiem ściany, podłogi i dachy. Przytrzymaj LPM, by dostarczyć materiały. Możesz przerwać i wrócić do pracy. Wstawiaj drzwi i okna w plany lub gotowe ściany.
- **Nowe niebo** — chmury płynące z wiatrem i zmieniające się z pogodą, słońce, księżyc w aktualnej fazie, gwiazdy
  i droga mleczna, cienie chmur na ziemi.
- **Kamera** — klawisz V przełącza widok z oczu i zza pleców.
- **Studio stworów** — ustaw sygnały i trafienia na osi czasu, porównaj szkice i przećwicz parowanie z trzech kamer. Zablokuj cechy, wylosuj cztery odmiany i porównaj młode z dorosłym osobnikiem.

| | |
|---|---|
| ![Święty posąg nocą](screenshots/sacred_statue.jpg) | ![Nowe niebo o zachodzie słońca](screenshots/sky.jpg) |
| ![Walka 2.0 — parowanie tarczą](screenshots/combat.jpg) | ![Studio stworów — generator](screenshots/creature_studio.jpg) |

## Co jest w grze

- **Żywy wokselowy świat** — lasy, góry, pustynie, tropiki i jeziora generowane z ziarna; cztery pory roku ze śniegiem
  i zamarzniętymi jeziorami, pogoda (deszcz, burze, mgła), dzień i noc z płynącymi chmurami, fazy księżyca, gwiazdy
  i krwawy księżyc.
- **Święty posąg** — serce twojego świata: pozwala się odradzać i trzeba go bronić przed falami potworów.
- **Przetrwanie** — życie, energia, głód, pragnienie i ciepło; ubrania i zbroja; ogniska, gotowanie, wędzenie
  i suszenie jedzenia, które z czasem się psuje.
- **Wytwarzanie i narzędzia** — siekiery, kilofy, łuki, wędki, warsztat do napraw i ulepszeń, piec do rud.
- **Walka** — miecze, tarcze, łuki i magia; serie, mocne ciosy, bloki, parowania i uniki; klasy postaci z drzewkiem
  umiejętności i zdolnościami.
- **Budowanie** — weź młotek i buduj drewniane i kamienne domy element po elemencie (podłogi, ściany, okna, drzwi,
  schody, dachy), meble, płoty, furtki, mosty i zagrody dla zwierząt — albo wyznacz plan i pozwól postaci budować.
- **Zwierzęta** — ponad 40 gatunków: króliki, sarny, łosie, lisy, wilki, niedźwiedzie (brunatne, czarne i polarne),
  dziki, sowy, pszczoły i ule, ryby, motyle… ze szczegółowymi modelami z wokseli, młodymi i własnymi głosami.
  Oswajaj koty i wilki, hoduj owce, krowy i kury.
- **Potwory** — nocą szkielety, Leszy (strażnik lasu udający drzewo) i jego krzaczory, Grzybiec, pająki, skorpiony
  i inne. Wilki polują watahą. Stwory, które atakują, mają świecące czerwone oczy.
- **Wioski** — drewniane domy wokół studni; każdy wieśniak ma imię, zawód i własne towary na wymianę. Odważni walczą
  z potworami, reszta chowa się w domach. Możesz okraść ich skrzynie… jeśli nikt nie widzi.
- **Mieszkańcy** — zbuduj porządny pokój, a wprowadzi się Podróżnik albo Górnik: opowiada o świecie i handluje.
- **Jaskinie i podziemia** — pięć rodzajów jaskiń, rudy do wydobycia, skrzynie ze skarbami, opancerzone szkielety
  i strażnik podziemi.
- **Magiczna fasola i latające wyspy** — zasadź fasolę, wespnij się po łodydze ponad chmury i zwiedzaj wyspy z łąkami,
  kryształami, wodospadami i starożytnymi ruinami.
- **Balon** — zbuduj go, napełnij gorącym powietrzem i leć nad doliną.
- **Gra sieciowa** — załóż serwer albo dołącz do gry w sieci lokalnej.
- **Języki** — polski i angielski (można dodać kolejne, zob. niżej).

| | |
|---|---|
| ![Wieśniacy](screenshots/villagers.jpg) | ![Budowanie 2.0 — dom zbudowany młotkiem](screenshots/building2.jpg) |
| ![Latające wyspy z ruinami](screenshots/sky_islands.jpg) | ![Balon](screenshots/balloon.jpg) |

## Sterowanie

| Klawisz | Działanie |
|---|---|
| W A S D | ruch (względem kamery) · Shift — sprint · Spacja — skok / wynurzanie · Alt (albo boczny przycisk myszy) — unik · Ctrl — przysiad (w wodzie nurkowanie) |
| Mysz | obrót kamery · kółko — przybliżenie · celujesz celownikiem na środku ekranu |
| V | widok z oczu ↔ zza pleców (z oczu widać dłonie i trzymany przedmiot) |
| LPM | cios (przytrzymany — mocny cios) · użyj przedmiotu z ręki (ścinanie, kopanie, wędka, sadzenie, jedzenie, strzał) |
| PPM | blok bronią albo tarczą (od razu — parowanie, potem LPM — kontratak) |
| Młotek w ręce | Q albo przytrzymany PPM — koło budowli · LPM — postaw, przeciągnij — plan · X — rozbierz · G — przenieś · Ctrl+Z / Ctrl+Y — cofnij / ponów |
| E | otoczenie (podnieś, pij, rozmawiaj, otwórz, dołóż do ognia, napraw posąg) · przytrzymaj E — koło działań (zwierzęta) |
| 1–8 | pasek · T — pochodnia · Q — tarcza (lewa ręka) · Tab — przyklejenie do celu |
| I · C · K · M · F1 | ekwipunek · wytwarzanie · postać i drzewko umiejętności · mapa · dziennik |
| Z · F · B · R | zdolności klasy · H — tryb domu (pokoje i mieszkańcy) · R przy ognisku — gotowanie |
| Enter | czat (gra sieciowa) · G (przytrzymaj) — emotki |
| F2 · F5 · F8 · F9 · Esc | tryb zdjęć · informacje o wydajności · zapis · powrót do zapisu · pauza |

Czułość myszy, odwrócenie osi Y, widok z oczu jako domyślny i jego pole widzenia znajdziesz w ustawieniach. Łuk wokół celownika ostrzega przed wrogiem atakującym spoza pola widzenia (biały — blokuj, czerwony — uskakuj).

## Języki i tłumaczenia

Gra używa języka systemu (polski albo angielski). Zmienisz go w *Ustawienia → Rozgrywka → Język*.

Tłumaczenia to zwykłe pliki tekstowe w folderze `Assets/StreamingAssets/lang` (obok `Kindlewood.exe`):
`pl.lang`, `en.lang` i `example.lang` — wzór z krótkim opisem formatu (po angielsku).
Aby dodać język, skopiuj `example.lang`, nazwij kopię kodem języka (np. `de.lang`), wpisz nazwę języka w `"Lang"`
i przetłumacz teksty po prawej stronie:

```json
{
  "Lang": "Deutsch",
  "New_game": "Neues Spiel",
  "Load_game": "Spiel laden"
}
```

Brakujące teksty gra bierze z angielskiego. Tłumaczenie wciąż trwa — część gry jest na razie tylko po polsku.

## Uwagi i pomysły

Pomysły i zgłoszenia błędów są mile widziane — gra rośnie głównie z propozycji graczy.

---

*Kindlewood to projekt hobbystyczny. Wersje gry udostępniane są „tak jak są”, bez żadnej gwarancji.*
