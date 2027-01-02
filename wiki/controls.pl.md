[Kindlewood](../README.pl.md)　·　[Historia zmian](../CHANGELOG.pl.md)　·　[English](controls.md)　·　[Pobierz grę](https://github.com/damian5602/kindlewood/releases/latest)

# Sterowanie i ustawienia

![Sterowanie i ustawienia](../screenshots/hud.png)

## Sterowanie

| Klawisz | Działanie |
|---|---|
| W A S D | ruch (względem kamery) · Shift — sprint · Spacja — skok / wynurzanie · Alt (albo boczny przycisk myszy) — unik · Ctrl — przysiad (w wodzie nurkowanie) |
| Mysz | obrót kamery · kółko — przybliżenie · celujesz celownikiem na środku ekranu |
| V | widok z oczu ↔ zza pleców (z oczu widać dłonie i trzymany przedmiot) |
| LPM | cios (przytrzymany — mocny cios) · użyj przedmiotu z ręki (ścinanie, kopanie, wędka, sadzenie, jedzenie, strzał) |
| PPM | blok bronią lub tarczą. Naciśnij tuż przed ciosem, by sparować, a potem LPM, by skontrować |
| Młotek w ręce | Q albo przytrzymany PPM — koło budowli · LPM — postaw, przeciągnij — plan · X — rozbierz · G — przenieś · Ctrl+Z / Ctrl+Y — cofnij / ponów |
| E | otoczenie (podnieś, pij, rozmawiaj, otwórz, dołóż do ognia, napraw posąg) · przytrzymaj E — koło działań (zwierzęta) |
| 1–8 | pasek · T — pochodnia · Q — tarcza (lewa ręka) · Tab — namierzanie celu |
| I · C · K · M · F1 | ekwipunek · wytwarzanie · postać i drzewko umiejętności · mapa · dziennik |
| Z · F · B · R | zdolności klasy · H — tryb domu (pokoje i mieszkańcy) · R przy ognisku — gotowanie |
| Enter | czat (gra sieciowa) · G (przytrzymaj) — emotki |
| F2 · F5 · F8 · F9 · Esc | tryb zdjęć · informacje o wydajności · zapis · powrót do zapisu · pauza |

Czułość myszy, odwrócenie osi Y, widok z oczu jako domyślny i jego pole widzenia znajdziesz w ustawieniach. Łuk wokół celownika ostrzega przed wrogiem atakującym spoza pola widzenia (biały — blokuj, czerwony — uskakuj).

Gdy skrzynia stoi obok warsztatu, **E** otwiera bliższy obiekt. W ustawieniach wyłącz **Pokazuj podpowiedź E przy kotach**, żeby ukryć komunikat i zachować koło poleceń.

## Języki i tłumaczenia

Gra używa języka systemu (polski albo angielski). Zmienisz go w *Ustawienia → Rozgrywka → Język*.

Tłumaczenia to zwykłe pliki tekstowe w folderze `Assets/StreamingAssets/lang` (obok `Kindlewood.exe`):
`pl.lang`, `en.lang` i `example.lang` — wzór z krótkim opisem formatu (po angielsku).
Aby dodać język, skopiuj `example.lang`, nazwij kopię kodem języka (np. `de.lang`), wpisz nazwę języka w `"Lang"`
i przetłumacz teksty po prawej stronie.

```json
{
  "Lang": "Deutsch",
  "New_game": "Neues Spiel",
  "Load_game": "Spiel laden"
}
```

Brakujące teksty gra bierze z angielskiego. Tłumaczenie wciąż trwa — część gry jest na razie tylko po polsku.

**F6 → Budowanie** pozwala graczowi solo i gospodarzowi włączyć budowanie bez materiałów. Przytrzymaj **E** przy [baliście lub młocie bramnym](defenses.pl.md), żeby przygotować mechanizm.

---

[← Studio stworów](studio.pl.md)　·　[Wiki gracza](../README.pl.md)　·　[Pierwsze dwa dni →](first-days.pl.md)
