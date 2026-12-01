# Kindlewood

[English](README.md) | **Polski**

Przytulna wokselowa gra survivalowa na Windows — dla jednego gracza albo z przyjaciółmi w sieci lokalnej.
Zbuduj dom w żywej dolinie, poznaj wieśniaków, eksploruj jaskinie i wyhoduj magiczną fasolę aż do latających wysp.

> 🤖 **Vibecoded.** Kindlewood powstaje niemal w całości przy pomocy AI („vibe coding”): pomysły na grę są
> autora i graczy, a kod, modele z wokseli, dźwięki i większość zawartości tworzone są razem z asystentem AI (Claude).
> Gra zaczęła się jako prototyp w Godocie, teraz powstaje w Unity 6. Mogą zdarzać się niedoróbki — gra zmienia się
> niemal codziennie.

To repozytorium zawiera tylko gotowe wersje gry do pobrania. Kod źródłowy nie jest tu publikowany.

![Wioska nad jeziorem](screenshots/village.jpg)

## Pobieranie i instalacja

1. Pobierz zip z [najnowszej wersji](https://github.com/damian5602/kindlewood/releases/latest).
2. Rozpakuj go w dowolnym miejscu i uruchom `Kindlewood.exe`.
3. Kolejne wersje gra pobiera sama — gdy pojawi się nowa, w prawym dolnym rogu menu głównego zobaczysz przycisk
   **Aktualizuj**.

**Wymagania:** Windows 10/11 (64-bit), karta graficzna z obsługą DirectX 11. Na słabszym komputerze wybierz
*Ustawienia → Grafika → Jakość grafiki → Niska*.

## Co jest w grze

- **Żywy wokselowy świat** — lasy, góry, pustynie, tropiki i jeziora generowane z ziarna; cztery pory roku ze śniegiem
  i zamarzniętymi jeziorami, pogoda (deszcz, burze, mgła), dzień i noc, pełnie i krwawy księżyc.
- **Przetrwanie** — życie, energia, głód, pragnienie i ciepło; ubrania i zbroja; ogniska, gotowanie, wędzenie
  i suszenie jedzenia, które z czasem się psuje.
- **Wytwarzanie i narzędzia** — siekiery, kilofy, łuki, wędki, warsztat do napraw i ulepszeń, piec do rud.
- **Budowanie** — drewniane i kamienne domy element po elemencie (podłogi, ściany, okna, drzwi, schody, dachy),
  meble, płoty, furtki, mosty i zagrody dla zwierząt.
- **Zwierzęta** — ponad 40 gatunków: króliki, sarny, łosie, lisy, wilki, niedźwiedzie (brunatne, czarne i polarne),
  dziki, sowy, pszczoły i ule, ryby, motyle… Oswajaj koty i wilki, hoduj owce, krowy i kury.
- **Potwory** — nocą szkielety, Leszy (strażnik lasu udający drzewo) i jego krzaczory, Grzybiec, pająki, skorpiony
  i inne. Stwory, które atakują, mają świecące czerwone oczy.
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
| ![Wieśniacy](screenshots/villagers.jpg) | ![Budowa domu](screenshots/building.jpg) |
| ![Latające wyspy z ruinami](screenshots/sky_islands.jpg) | ![Balon](screenshots/balloon.jpg) |

## Sterowanie

| Klawisz | Działanie |
|---|---|
| W A S D | ruch · Shift — sprint · Spacja — skok / wynurzanie · Ctrl — przysiad (w wodzie nurkowanie) · Alt — unik |
| LPM | użyj przedmiotu z ręki (ścinanie, rzut, wędka, sadzenie, jedzenie, budowanie) · PPM — obrona |
| E | otoczenie (podnieś, pij, rozmawiaj, otwórz, dołóż do ognia) · przytrzymaj E — koło działań (zwierzęta) |
| 1–8 | pasek · T — pochodnia · Q — tarcza (lewa ręka) · Tab — następny cel |
| I · C · M · F1 | ekwipunek · wytwarzanie · mapa · dziennik |
| H | tryb domu (pokoje i mieszkańcy) · R przy ognisku — gotowanie |
| Mysz / strzałki | obrót kamery · kółko — przybliżenie · V — tryb kamery (z góry / swobodna / z pierwszej osoby) |
| Enter | czat (gra sieciowa) · G (przytrzymaj) — emotki |
| F2 · F5 · F8 · F9 · Esc | tryb zdjęć · informacje o wydajności · zapis · powrót do zapisu · pauza |

## Języki i tłumaczenia

Gra używa języka systemu (polski albo angielski). Zmienisz go w *Ustawienia → Rozgrywka → Język*.

Tłumaczenia to zwykłe pliki tekstowe w folderze `Kindlewood_Data/StreamingAssets/lang`:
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
