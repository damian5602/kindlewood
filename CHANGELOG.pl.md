[Kindlewood](README.pl.md)　·　[English](CHANGELOG.md)　·　[Pobierz grę](https://github.com/damian5602/kindlewood/releases/latest)

# Historia zmian

Zdjęcia ilustrują opisane funkcje. Część pochodzi z nowszych wersji gry.

## [0.1.64-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.64-dev) · Obrona osady

**Najnowsza wersja**　·　02.01.2027

![Obrona osady](screenshots/defense-storm.jpg)

### Dodano

- Wybierz młotek i otwórz zakładkę Obrona. Podczas ustawiania i budowy zobaczysz zasięg ataku. Żółte oznaczenie ostrzega o braku zasilania z posągu.
- Oko Burzy razi najbliższego widocznego potwora na ziemi lub w powietrzu w promieniu 16 m. Kwiat Mrozu spowalnia naziemnych wrogów o połowę na 3 s. Obie budowle potrzebują posągu w promieniu 20 m.
- Balista strażnicza strzela na 22 m. Przytrzymaj E przez 2 s, żeby załadować 6 bełtów z 6 patyków i sztabki żelaza. Młot bramny odrzuca i ogłusza napastników. Przytrzymaj E przez 3 s, żeby nakręcić go na 4 uderzenia.
- Każda budowla ma własną animację i dźwięk. Czerwona chorągiewka wskazuje pustą balistę lub rozładowany młot.
- F6 → Budowanie → Budowanie bez materiałów. Gracz solo i gospodarz mogą też dokończyć istniejące zarysy bez kolejnych dostaw. Po wyłączeniu tej opcji wracają zwykłe koszty.

## [0.1.63-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.63-dev) · Skrzydła klątwy

01.01.2027

<details>
<summary>Pokaż zmiany · 0.1.63-dev</summary>

![Skrzydła klątwy](screenshots/winged.png)

### Dodano

- Nad światem lata dziewięć nowych potworów. Nocą polują nawet przy świętym posągu. Podczas Krwawego Księżyca przylatują częściej i możesz spotkać Żmija Cienia.
- Każdy gatunek ma własny atak specjalny, animacje i dźwięki. Obserwuj dłonie Strzygi przed piorunem i przeskocz falę uderzeniową Gargulca.
- W menu F6 wybierz zakładkę Potwory, aby obejrzeć 15 animacji każdego z latających stworów. Przywołany do pokazu stwór nie atakuje.

### Zmieniono

- Podczas klątwy szkielety pojawiają się także za dnia. Gdy postawisz święty posąg, szkielety na powierzchni znów będą pojawiać się tylko w nocy lub podczas burzy.
- Bez posągu latające potwory pojawiają się też w dzień. Wraz z nasileniem klątwy rośnie liczba i różnorodność przeciwników.
- Skrzynie mieszczą 40 stosów zamiast 20. Zawartość starych skrzyń zostaje zachowana.
- Podczas wydobywania kilofem dostajesz kamień partiami, proporcjonalnie do rozbitej części skały.

### Naprawiono

- Klawisz E wskazuje jedną interakcję. Przy stojących obok siebie skrzyni i warsztacie otworzysz bliższy obiekt. W ustawieniach możesz ukryć podpowiedź E przy kotach.
- Podgląd ogniska pokazuje jego model i kolorem wskazuje, czy możesz je tam postawić.

</details>

## [0.1.62-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.62-dev) · Studio stworów i menu Ognisko

29.12.2026

<details>
<summary>Pokaż zmiany · 0.1.62-dev</summary>

![Studio stworów i menu Ognisko](screenshots/trial.png)

### Dodano

- W Studiu stworów ustawisz moment sygnału, trafienia i odgłosu ciosu. Porównasz szkic z oryginałem i zapiszesz wybrane ustawienia do JSON.
- W próbie walki zobaczysz ten sam atak z trzech kamer. Zmień dystans, dodaj ścianę i naciśnij Q w zielonym oknie, żeby sparować cios.
- Generator pozwala zablokować cechy i wylosować cztery odmiany. Możesz przypiąć ulubione, sprawdzić położenie łap i porównać młode z dorosłym osobnikiem.
- Cele świata prowadzą od zbierania surowców do budowy świętego posągu. Dla nowego świata możesz włączyć powrót do ostatniego świtu po śmierci całej drużyny bez posągu.

### Zmieniono

- Menu główne ma nowy układ i logo. W menu pauzy sprawdzisz zasady odrodzenia i ochronę świata.
- Drzwi i okna możesz wstawić w istniejące ściany oraz ich zarysy. Podłogi mają widoczne deski i dopasowują wysokość do terenu.

### Naprawiono

- Rośliny nie odrastają pod podłogą. Przy ścinaniu i rozłupywaniu powalonych pni możesz się poruszać.

### Uwagi

- Ustawienia z Pracowni służą do prób. Eksport nie zmienia walki w zapisanych światach.

</details>

## [0.1.61-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.61-dev) · Budowanie, walka i jaskinie

27.12.2026

<details>
<summary>Pokaż zmiany · 0.1.61-dev</summary>

![Budowanie, walka i jaskinie](screenshots/blueprint.png)

### Dodano

- Łuki wokół celownika pokazują, skąd nadchodzi atak pająka, skorpiona i innych stworów, także za plecami.
- Na ekranie widać czas zatrucia, podpalenia, spowolnienia i złamania gardy.

### Zmieniono

- Kroki są cichsze na każdym podłożu, a świnie chrumkają w czterech różnych rytmach.
- W pierwszej osobie dłonie poruszają się niezależnie od przedramion, a łokcie zostają bliżej tułowia. Prawa ręka sięga po cięciwę dopiero przy naciąganiu łuku.
- Wyznacz wymiary ścian, podłóg i dachów. Przytrzymaj LPM z młotkiem przy zarysie, żeby dostarczać materiały. Po przerwie możesz dokończyć budowę.
- W jaskiniach znajdziesz dzbany i szkielety. Schody i drabiny prowadzące na powierzchnię przylegają do ściany.
- Zmieniliśmy animacje postaci i zwierząt, odgłosy stworzeń oraz dźwięki broni i narzędzi.

### Naprawiono

- Odnowienie zaklęć i kostura nie zeruje się już co kilka sekund.
- Podczas ładowania kostura nie można rzucić czaru. Celowanie zaklęciem i przywołanie blokują rozpoczęcie ładowania.
- Kreski celownika nie są już podwójne. W pierwszej osobie iskry ładowanego kostura skupiają się przy dłoni.
- W pierwszej osobie dłoń obejmuje rękojeść miecza poniżej jelca. Tarcza spoczywa z boku i unosi się przed postać przy bloku.
- Skały, schody i zamknięte drzwi zasłaniają paski zdrowia w jaskiniach.
- Kamienny bok podestu łączy się ze schodami. Postać nie wchodzi już w jego wnętrze, a szybki powrót na powierzchnię działa.
- Gra uruchamia się w systemie Windows bez dodatkowego okna konsoli.

### Uwagi

- W grze sieciowej wszyscy gracze powinni zaktualizować grę do tej samej wersji.

</details>

## [0.1.60-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.60-dev) · Ścinanie drzew i płynność gry

22.12.2026

<details>
<summary>Pokaż zmiany · 0.1.60-dev</summary>

![Ścinanie drzew i płynność gry](screenshots/chopping.png)

### Zmieniono

- Ścinanie drzew bez minigry. Podejdź z siekierą i kliknij LPM, aby uderzyć. Przytrzymaj, żeby rąbać dalej.
- Gra pomija więcej niewidocznych obiektów i roślin, zachowując szczegółowość świata oraz widoczne cienie.
- Przy podejściu do jaskini gra przygotowuje jej wnętrze w tle, żeby skrócić przerwę przy zejściu.

### Naprawiono

- Po chybieniu możesz od razu wrócić do ścinania. Jeśli podczas zamachu klikniesz ponownie, postać wykona kolejny cios w ten sam pień.
- W widoku z oczu siekiera uwzględnia obrót kamery już w chwili kliknięcia.
- Usunięto migoczące kreski między balami drewnianych domów podczas obracania kamery.

</details>

## [0.1.59-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.59-dev) · Nowe głosy kaczek

22.12.2026

<details>
<summary>Pokaż zmiany · 0.1.59-dev</summary>

![Nowe głosy kaczek](screenshots/duck.png)

### Naprawiono

- Cztery nowe, zaakceptowane warianty kwakania kaczek zastępują dotychczasowe dźwięki. Łagodniejsze brzmienie i wyciszone końcówki próbek.

</details>

## [0.1.58-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.58-dev) · Gotowanie i okna gry

22.12.2026

<details>
<summary>Pokaż zmiany · 0.1.58-dev</summary>

![Gotowanie i okna gry](screenshots/cooking_sidebar.jpg)

### Dodano

- Po otrzymaniu obrażeń brzegi ekranu na krótko czerwienieją. Siła efektu zależy od utraconego życia, a środek obrazu pozostaje czytelny.

### Zmieniono

- Przebudowany interfejs ekwipunku, wytwarzania, warsztatu, handlu, rozmów, gotowania, dziennika i skrzyń: wspólne układy, czytelniejsze przyciski i wyszukiwanie w listach.

### Naprawiono

- Kuchnia jest bocznym panelem bez przyciemniania sceny. Postać, ognisko i animacje gotowania są widoczne; dolny HUD wraca po wstaniu.
- Warsztat pokazuje sumę kosztów i pozwala naprawić wszystkie narzędzia jednym przyciskiem, bez częściowego zużycia materiałów przy brakach.
- Kaczka płynnie obraca głowę przy czyszczeniu piór i porusza nogami podczas pływania. Sowa przyjmuje bardziej poziomą pozycję w locie, z płynnym ustawieniem tułowia i głowy.
- Przy ścinaniu z oczu ostrze dochodzi do powierzchni pnia lub kłody w momencie uderzenia. Wybór celu pomija drzewa za kamerą, a siekiera pozostaje w jednej ręce. Pobliskie rośliny nie znikają w tym widoku przez efekt kamery zza pleców.

### Uwagi

- Nowe próbki kwakania pozostają poza wydaniem. Bank dźwięków jest taki jak w ostatniej wersji publicznej 0.1.56-dev.

</details>

## [0.1.56-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.56-dev) · Narzędzia jednorącz

22.12.2026

<details>
<summary>Pokaż zmiany · 0.1.56-dev</summary>

![Narzędzia jednorącz](screenshots/first_person_tools.jpg)

### Zmieniono

- Siekiera, kilofy i pozostałe narzędzia z pierwszej osoby są trzymane jedną prawą ręką, także przy zamachu, mocnym ciosie i bloku. Lewa ręka pozostaje wolna na pochodnię lub tarczę; łuk nadal korzysta z obu rąk.

</details>

## [0.1.55-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.55-dev) · Korytarze i skrzynie w jaskiniach

22.12.2026

<details>
<summary>Pokaż zmiany · 0.1.55-dev</summary>

![Korytarze i skrzynie w jaskiniach](screenshots/caves_third_person.jpg)

### Dodano

- W ustawieniach rozgrywki można wyłączyć widok rąk i trzymanych przedmiotów z pierwszej osoby. Wybór jest zapamiętywany; pochodnia nadal oświetla świat, a strzelanie działa normalnie.
- Skrzynie w jaskiniach mają okno zawartości: LPM zabiera stos, PPM połowę. Pustą drewnianą lub okutą skrzynię można zabrać w całości do plecaka i ponownie postawić młotkiem.

### Zmieniono

- Jaskinie mają szersze korytarze i szczeliny, wyższy strop przejść oraz większe drzwi podziemi. Generator sprawdza szeroką drogę do każdej sali, aby wygodniej eksplorować zza pleców.
- Cały zestaw 477 efektów ma miękkie, animowane brzmienie: głosy zwierząt, materiały, kroki, walka, magia i otoczenie. Mieszkańcy używają 10 różnych, dłuższych fraz, a pętle zachowują płynne przejścia.

### Naprawiono

- Kamera jaskiń prawidłowo przechodzi za drugie ramię lub środek przy przeszkodzie. Rekwizyty poza kadrem nie obciążają renderowania, a przy wyłączonych cieniach gra pomija ich rysowanie bez obniżania jakości obrazu.
- Strzała z pierwszej osoby startuje z widocznego łuku zamiast ręki postaci trzecioosobowej. Poprawiono też połączenie nadgarstka z przedramieniem, usuwając nienaturalne wygięcie rąk.
- Ręce i broń z pierwszej osoby są ustawione niżej; łuk jest odsunięty od linii celowania, zamachy mieczem i siekierą mają niższy tor, ostrze siekiery jest skierowane do celu, a jedzenie nie wykręca przedramienia. Smugi ciosów są krótsze i delikatniejsze.
- Widok z pierwszej osoby: dłoń naciąga ruchomą cięciwę łuku razem ze strzałą, wiadro wisi za uchwyt, a ostatni kęs pozostaje widoczny do końca animacji jedzenia. Rękawy nie urywają się w kadrze podczas zamachów, a wędka nie znika w ścianach.
- Z pierwszej osoby narzędzia chowają się podczas pływania i wspinaczki, a pochodnia zwalnia rękę do łuku. Powrót do widoku z oczu nie pokazuje starej smugi ostrza.
- Skrzynie w jaskiniach nie zabierają automatycznie całej zawartości. Stan częściowo opróżnionych i zabranych skrzyń jest zapisywany i synchronizowany w LAN, a pełny plecak nie powoduje utraty przedmiotów.
- Położenie skrzyń uwzględnia cały korpus i otwarte wieko, odsuwając je od ścian i innych skrzyń.
- Minigra ścinania zachowuje obsługę kliknięć, gdy w pobliżu pojawi się zagrożenie. Podejście do drzewa i kliknięcie w tej samej klatce nie uruchamia już przypadkowego ciosu bojowego.
- Dzikie kłody mają zaokrąglony wokselowy pień, korę, słoje i płaty mchu zamiast kanciastego, zielonkawego modelu. Dziupla pozostaje otwarta dla jeża.

### Uwagi

- Nowy układ odnowi wnętrza, łupy i stwory starych jaskiń. Odkryte wejścia i ekwipunek gracza zostają zachowane; do gry LAN wszyscy potrzebują tej samej wersji.

</details>

## [0.1.54-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.54-dev) · Dłonie i obrót kamery

20.12.2026

<details>
<summary>Pokaż zmiany · 0.1.54-dev</summary>

![Dłonie i obrót kamery](screenshots/hud.png)

### Naprawiono

- Z oczu ręce nie zasłaniają już dołu ekranu: przedramiona z rękawem wychodzą z prawego (i lewego) dolnego rogu ukosem ku przedmiotowi, nie leżą poziomo przy krawędziach, dłonie mają normalną wielkość i nie zachodzą na pasek przedmiotów ani paski życia — także w szerokim oknie.
- Siekierę i kilof z oczu trzymają obie dłonie na trzonku, jedna nad drugą, głowicą w górę i w prawo (wcześniej lewa dłoń wisiała obok ostrza, a trzonek przecinał cały ekran).
- Kamera zza pleców w jaskini znowu obraca się wokół postaci (wcześniej przy ruchu myszą obracała się w miejscu, jak z oczu, a postać uciekała z kadru); na powierzchni kamera nie wchodzi już w kopiec wejścia do jaskini.

</details>

## [0.1.53-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.53-dev) · Widok z oczu i ostrzeżenia

20.12.2026

<details>
<summary>Pokaż zmiany · 0.1.53-dev</summary>

![Widok z oczu i ostrzeżenia](screenshots/first_person_tools.jpg)

### Dodano

- Widok z oczu: klawisz V przełącza widok zza pleców ↔ z oczu (płynne przejście, działa na powierzchni, w jaskiniach i na latających wyspach). W ustawieniach (Rozgrywka) — „Widok z oczu” jako domyślny i własne pole widzenia.
- Z oczu widać własne dłonie z wokseli — palce zaciśnięte na rękojeści, kciuk, knykcie i paznokcie, mankiet rękawa z ubrania (skórzane karwasze i rękawice przy zbroi) — i szczegółowy przedmiot (miecz z zbroczem i oplotem rękojeści, słoje drewna na trzonkach, tarcza z desek z okuciem i guzem, owinięta pochodnia): osobne zamachy mieczem i siekierą, ładowanie mocnego ciosu, blok i parowanie, kontratak, kopanie kilofem, naciąg łuku, rzucanie czarów, młotek, jedzenie, zmiana przedmiotu, pochodnia i tarcza w lewej dłoni, wspinaczka po drabinie.
- Wskaźnik zagrożenia: łuk wokół celownika pokazuje wroga, który szykuje cios spoza pola widzenia albo czeka na swoją kolej za plecami (biały — można zablokować, czerwony — nie do zablokowania). Działa w obu widokach.
- Różdżka, kryształowy kostur i kostur z pradawnego drzewa mają własne modele w dłoni (wcześniej nie było ich widać) — zza pleców i z oczu.

### Zmieniono

- Z oczu unik szarpie kamerą w bok / w tył (przewrót w przód — szybkie zanurkowanie), a trafienie lekko nią wstrząsa.
- Cięcia mieczem i siekierą z oczu idą łukiem: zamach z boku, szybkie cięcie przez ekran ze smugą ostrza, powrót.

</details>

## [0.1.52-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.52-dev) · Jaskinie i uniki

20.12.2026

<details>
<summary>Pokaż zmiany · 0.1.52-dev</summary>

![Jaskinie i uniki](screenshots/caves_third_person.jpg)

### Zmieniono

- Spacja to zawsze skok (także w walce), a unik jest pod Altem — albo pod bocznym przyciskiem myszy. Kierunek uniku z WASD: w przód przewrót, w bok wypad, bez kierunku odskok do tyłu.
- Jaskinie od nowa: komory na kilku poziomach połączone pochylniami, różne rodzaje komór (sala z kolumnami, szczelina, toń z wodą albo lawą, kryształowa grota, krypta, kolumnada, skarbiec), pełne ściany i strop — ściany już nie znikają, kamera zostaje pod stropem, a skałę między kamerą a postacią przesłania okrągły prześwit.
- Szkielety i strażnik w jaskiniach znajdują drogę do gracza dookoła ścian i po pochylniach, słyszą go z bliska i nie gubią za rogiem.
- Jaskinie są jaśniejsze: w ciemności widać podłogę, ściany i potwory na kilka metrów, pochodnie wiszą gęściej w dużych komorach, grzyby i kryształy świecą mocniej, a bez pochodni w ręce wokół postaci jest słaby, ciepły blask. Pochodnia dalej robi różnicę.

### Naprawiono

- Leszy obudzony z drzewa już nie stoi w miejscu — rusza w pościg i atakuje.
- Szkielety w jaskiniach nie drgają już w miejscu przy pochodniach lochów: snują się po komorach, zauważają gracza, gdy go widzą (nie przez skałę), i idą tam, gdzie zniknął im z oczu.
- Napisy nad stworami, mieszkańcami, graczami, posągami i świętym posągiem są ostre i czytelne (równe piksele, obwódka), a z daleka gasną zamiast maleć.
- Unik w przód: postać robi szybki przewrót w przód — przysiad, kulka tuż nad ziemią i wyjście z przysiadu — zamiast zapadać się pod ziemię w połowie uniku.
- Kamera w ciasnych miejscach jaskini nie wjeżdża już w postać — zostaje co najmniej 2 m za nią (w razie potrzeby wyżej albo za drugim ramieniem), a skała przed obiektywem znika.

### Uwagi

- Stare zapisy: odkryte jaskinie zostają na mapie, ale ich wnętrza są nowe — skrzynie, żyły i potwory w środku zaczynają od nowa. Gra sieciowa wymaga tej samej wersji u wszystkich graczy.

</details>

## [0.1.51-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.51-dev) · Własny silnik i święty posąg

20.12.2026

<details>
<summary>Pokaż zmiany · 0.1.51-dev</summary>

![Własny silnik i święty posąg](screenshots/statue.png)

### Dodano

- Nowy silnik gry: Kindlewood działa teraz na własnym silniku zamiast na Unity. Gra szybciej się uruchamia i płynniej działa. Zapisy i ustawienia z poprzedniej wersji przenoszą się same.
- Święty posąg: trzeba go zbudować w ciągu 2 dni (koło budowli → Posąg; 20 kamieni, 10 drewna, 3 pochodnie). Dopóki stoi, odradzasz się przy łóżku, a bez łóżka przy posągu. Bez posągu nie ma odrodzenia, a gdy zginą wszyscy gracze, gra się kończy i świat przepada.
- Klątwa: po 2 dniach bez posągu co dzień jest gorzej — głód i zimno postępują szybciej, a potworów jest więcej i są silniejsze. Klątwa znika po postawieniu posągu.
- Fale potworów: co 3. noc szkielety idą prosto na święty posąg. O zmierzchu słychać ostrzeżenie, a HUD pokazuje, skąd idzie atak. Posąg naprawiasz pod E (kamień i patyki), a zniszczony można zbudować od nowa.
- Walka 2.0: seria ciosów (LPM), mocny cios (przytrzymany LPM przełamuje gardę), blok pod PPM z parowaniem w pierwszej chwili i kontratakiem, unik pod Spacją w walce (Alt zawsze), przyklejenie do celu pod Tab, wytrzymałość, trafienia w głowę i plecy, zachwianie wrogów.
- Zapowiedzi ataków: przed ciosem wróg błyska na biało (można zablokować) albo na czerwono (trzeba uskoczyć). Naraz atakuje najwyżej dwóch przeciwników, reszta krąży i czeka.
- Liczby obrażeń nad wrogami (trafienia krytyczne na żółto), do wyłączenia w ustawieniach.
- Budowanie 2.0: wystarczy wziąć młotek. Q albo przytrzymany PPM otwiera koło budowli, LPM stawia od razu, przeciągnięcie dodaje rząd ścian, prostokąt podłóg albo płot do planu, który postać buduje sama. Elementy przyciągają się do siebie. X rozbiera (w ciągu 10 s cały zwrot), G przenosi, Ctrl+Z / Ctrl+Y cofa i ponawia, Shift+1–5 to ostatnie budowle.
- Niebo: chmury płynące z wiatrem (ich ilość i kolor zależą od pogody), słońce, księżyc w aktualnej fazie, gwiazdy i droga mleczna. Cienie chmur na ziemi ruszają się razem z chmurami.
- Nowe animacje postaci: chodzenie w bok i tyłem, uniki w każdą stronę, blok, parowanie, reakcja na trafienie, zamach, zmęczenie, skok z lądowaniem, wspinanie po drabinie i łodydze, pływanie.
- Studio stworów (przycisk w menu głównym): przeglądarka wszystkich zwierząt, potworów i mieszkańców z animacjami, statystykami i odsłuchem dźwięków, generator nowych stworów i porównanie wielkości.
- Nowe głosy zwierząt: kaczka, kruk, wróbel, sikora, sarna, łoś, pantera, pająk, stonoga, skorpion, wąż, królik, kapibara, kanczyl, wielbłąd, jaszczurka, fenek i strażnik jaskini.
- Kaczka (samica) — brązowa w cętki, pojawia się obok kaczora.
- Dźwięki: otrzymywanie obrażeń, głód, pragnienie, zimno, ciosy przyjęte na tarczę, szczeble drabiny, świst uniku, trafienia w kość, futro i metal.
- Oswojone koty i wilki mają polecenie w kole akcji: „Nie walcz” albo „Pomagaj w walce”.

### Zmieniono

- Kamera jest teraz zawsze zza pleców: mysz obraca kamerę, a kółko przybliża i oddala. Z bronią albo narzędziem w ręce postać patrzy tam, gdzie celownik, a ścinanie, kopanie, budowanie i czary celujesz celownikiem. W ustawieniach jest czułość myszy i odwrócenie osi Y.
- Nie ma już automatycznego ataku ani doskoku do celu — każdy cios zadajesz sam.
- Tarcza chroni przed ciosami stworów: blok tarczą zatrzymuje 95% obrażeń w szerokim łuku, blok bronią 70%.
- Oswojone zwierzęta pomagają, ale nie walczą za ciebie: dołączają, gdy ty zaczniesz, gryzą rzadziej, częściej zachwiewają wroga i nie dobijają twojego celu.
- Wilki gonią dłużej i dalej (słyszą bieg, pamiętają ślad, wataha atakuje razem), a odpuszczają, gdy uciekniesz daleko, do wody albo wysoko.
- Młode zwierzęta (wilczęta, prosięta, warchlaki, jagnięta, cielęta, kurczęta, liski) mają pełne modele ze wszystkimi szczegółami i dziecięce proporcje.
- Nowe, dokładniejsze modele: koty, ryby, ptaki, owce, wiewiórki, kapibara, kanczyl, fenek, jaszczurka, wielbłąd, pantera i łoś (z łopatami poroża).
- Wszystkie dźwięki zwierząt, potworów i otoczenia nagrane od nowa — bardziej naturalne i w kilku wariantach.
- Kroki słychać w rytm stawianych stóp.
- Dalekie zwierzęta poruszają się płynnie, a zwierzęta pojawiają się w polu widzenia i wokół ciebie — nie ma już ustawienia zasięgu zwierząt.
- Drzewa, krzaki i rośliny płynnie przechodzą między poziomami szczegółów, bez przeskoków. Rośliny tuż przy kamerze stają się przezroczyste.
- Powiadomienia z lewej: najwyżej 3 naraz, podobne łączą się w jedno.

### Naprawiono

- Paski piany przy brzegach wody nie migają już i nie znikają.
- Strażnik i górnik w wiosce trzymają swoje narzędzia (wcześniej mieli puste ręce).
- Lis polarny, kolorowe wiewiórki i niedźwiedź polarny mają głowy w swoich kolorach.
- Głowa wielbłąda i ogony pantery, fenka i wiewiórki nie wiszą już w powietrzu.

### Usunięto

- Widok izometryczny (kamera z góry pod kątem) i osobny tryb budowy.

### Uwagi

- Gra sieciowa: obaj gracze muszą mieć tę samą, nową wersję.

</details>

## [0.1.50-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.50-dev) · Walka zza pleców i łucznictwo

08.12.2026

<details>
<summary>Pokaż zmiany · 0.1.50-dev</summary>

![Walka zza pleców i łucznictwo](screenshots/combat.jpg)

### Dodano

- Widok zza pleców do walki: V przełącza kamerę pod kątem na widok zza pleców (i z powrotem). Mysz obraca kamerę, na środku ekranu jest celownik, a cios i strzał idą tam, gdzie patrzysz.
- Celowanie zza pleców: przy naciąganiu łuku i ładowaniu różdżki / kostura widać linię lotu, odległość, na jaką doleci pocisk, i okrąg pokazujący, jak bardzo może zboczyć w bok.
- Naciąganie łuku: przytrzymaj LPM, żeby naciągnąć mocniej, a puść, żeby strzelić. Pełny naciąg strzela dalej, mocniej i celniej. Słaby strzał spada blisko i szeroko się rozrzuca.
- Różdżkę i kostury można ulepszać i naprawiać w warsztacie. Ulepszenie zwiększa celność, a kostur kryształowy i z pradawnego drewna strzelają celniej niż różdżka.
- Nowe pole maga w drzewku — Skupienie (3 stopnie, od poziomu 3, obok startu klasy): pociski kostura i różdżki celniejsze o 15% na stopień, a gdy stoisz w miejscu — o 24%.
- Celowanie w widoku z góry: przy naciąganiu łuku i ładowaniu kostura na ziemi widać linię do celu, dwie linie brzegowe rozrzutu (dokąd strzała może uciec w bok), łuk na końcu, odległość, pasek naciągu i blady łuk największego zasięgu. Im mocniejszy naciąg i lepsza celność, tym węższy wachlarz.

### Zmieniono

- Celność łuku zależy od naciągu, ulepszenia łuku w warsztacie i umiejętności „Strzał mierzony” w drzewku. W biegu strzały rozrzuca bardziej, w przykucnięciu mniej.
- Strzały (gracza i szkieletów) lecą po prawdziwym torze z opadaniem.
- Łuk z góry: pudło wbija się w okręgu rozrzutu pokazanym w podglądzie.

### Naprawiono

- Strzała i linia celowania wychodzą teraz z łuku w dłoni, a nie ze środka postaci (łuk w prawej, celownik po lewej).

</details>

## [0.1.49-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.49-dev) · Roślinność i dzikie zwierzęta

07.12.2026

<details>
<summary>Pokaż zmiany · 0.1.49-dev</summary>

![Roślinność i dzikie zwierzęta](screenshots/sky.jpg)

### Dodano

- Gęsty dywan trawy z wokselowych źdźbeł — od soczystej zieleni po słomkową żółć, w plamach jak na prawdziwej łące.
- Podszyt lasu: niskie krzewy i paprocie wokół pni drzew.
- Nowy atak niedźwiedzia: zamach łapą raz lewą, raz prawą, a czasem staje na tylnych łapach z rykiem i uderza obiema w ziemię (mocniej, ale da się odskoczyć).

### Zmieniono

- Przebudowane drzewa: wyższe pnie z prążkowaną korą i korzeniami przy ziemi, korony z kilku kłębów liści z cieniem w głębi i jaśniejszym wierzchem.
- Bujniejsze krzaki z grudek liści.
- Płynniejsze ciosy postaci: zamach, uderzenie i dociągnięcie całym ciałem (krok, skręt bioder, ugięte kolana); seria mieczem tnie raz z prawej, raz z lewej, a cios z góry ma wyraźny zamach.
- Szkielet-wojownik wyraźnie zapowiada cięcie (zamach z odchyleniem, chwila napięcia), potem tnie z wykrokiem.
- Wilk przy ataku przyczaja się i skacze na przednich łapach, dzik podrzuca łbem.
- Nowy wygląd niedźwiedzi (brunatny, czarny, polarny): garb nad łopatkami, kudłata sierść z siwymi końcówkami, kryza na karku, pysk z kłami i otwieraną paszczą, pazury i poduszki łap.
- Nowy wygląd szkieletów: osobne żebra z prześwitami, czaszka z żarem w oczodołach i kłapiącą żuchwą, strzępy ubrań. Wojownik ma zardzewiały miecz, połamaną tarczę i skórzany naramiennik, łucznik — kaptur i kołczan, opancerzony — kolczugę i hełm z nosalem, a strażnik podziemi — czarną zbroję ze złotem, rogaty hełm, pelerynę i miecz dwuręczny (odbija nim ciosy).

</details>

## [0.1.48-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.48-dev) · Wydajność gry

06.12.2026

<details>
<summary>Pokaż zmiany · 0.1.48-dev</summary>

![Wydajność gry](screenshots/building.jpg)

### Zmieniono

- Wydajność: gra działa wyraźnie szybciej, zwłaszcza w wioskach i lasach — napisy interfejsu rysują się jednym poleceniem zamiast litera po literze, rośliny, drzewa i leżące przedmioty są przeglądane porcjami, a gra tworzy o połowę mniej tymczasowych danych w pamięci (mniej krótkich przycięć). Wygląd i działanie bez zmian.

### Naprawiono

- Płynność: zniknęły krótkie przycięcia co ułamek sekundy w okolicach z dużą liczbą roślin i drzew (pola przy wioskach, lasy) — gra rozkłada teraz te obliczenia na kolejne klatki.
- Leżące kłody (brzozowe, świerkowe i tropikalne) nie drgają już na wietrze jak krzaki.

</details>

## [0.1.47-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.47-dev) · Interfejs i tłumaczenia

06.12.2026

<details>
<summary>Pokaż zmiany · 0.1.47-dev</summary>

![Interfejs i tłumaczenia](screenshots/interface_workshop.jpg)

### Naprawiono

- Paski na dole ekranu (życie, energia, doświadczenie, zdolności) nie zasłaniają już dziennika, ekwipunku ani innych okien — HUD jest zawsze pod nimi.
- Wersja angielska: dziennik (tytuł, zakładki, podpowiedzi), panel z dniem i porą roku, fazy księżyca, pogoda, nazwy jaskiń, komunikaty o świcie, nocy, pogodzie i porze roku oraz opis zapisów w menu są już przetłumaczone.

</details>

## [0.1.46-dev](https://github.com/damian5602/kindlewood/releases/tag/v0.1.46-dev) · Klasy, magia i umiejętności

06.12.2026

<details>
<summary>Pokaż zmiany · 0.1.46-dev</summary>

![Klasy, magia i umiejętności](screenshots/skills.png)

### Dodano

- Klasy postaci: Wojownik, Łucznik, Mag i Łowca — wybierasz raz, po pierwszym wejściu do świata (także w starych zapisach i na serwerze). Każda klasa ma darmową premię i broń na start (mag — różdżkę).
- Doświadczenie i poziomy (do 30): PD za pokonane stwory, ścięte drzewa, ryby, kruszec, odkryte jaskinie i stworzenia, wytwarzanie i budowę. Nowy poziom daje punkt umiejętności (co 5 poziomów — dwa).
- Okno postaci (K) z drzewkiem umiejętności: cztery strony — po jednej dla każdej klasy — i pierścień cech wspólnych. Pola kupujesz po kolei, obok już wykupionych; do umiejętności innych klas trzeba dojść. Są tu m.in.: życie, energia, odnawianie energii, szybkość, obrażenia wręcz i z łuku, wolniejszy głód i tańszy blok tarczą.
- Nad innymi graczami widać ich klasę i poziom.
- Pasek doświadczenia nad paskami życia: ikona klasy, poziom, postęp do następnego poziomu (PD / PD) i wolne punkty umiejętności (K).
- Zdolności aktywne pod klawiszami Z, F, B i ostateczna pod R (przypisanie w oknie postaci K): wojownik — szarża, wir, okrzyk bojowy (potwory atakują ciebie), z poziomu 20 niezłomność albo trzęsienie ziemi; łucznik — deszcz strzał albo strzała zagłady; łowca — instynkt (widać zwierzęta wokół), zew dziczy (3 wilki do pomocy) albo oko drapieżnika (naznaczony cel dostaje ×1,5).
- Czary maga: ognista kula, ściana ognia, lodowy pocisk, zamrożenie (lód spowalnia i zamraża wodę w most), lodowy pancerz, leczenie, kula światła (pali szkielety), przywołanie do domu, a z poziomu 20 meteor albo burza. Czary kosztują manę (pasek obok paska zdolności).
- Różdżka i kostury maga: LPM — darmowy pocisk many, przytrzymany przez sekundę — naładowany (×2,5, 10 many). Różdżka (patyk + kryształ), kostur z pradawnego drewna (mocniejszy, szybsza mana) i kostur kryształowy (najmocniejszy, tańsze czary). Napar z lilii przywraca 40 many.
- Kryształ zapomnienia (3 kryształy + kwiat lilii): w oknie postaci (K) zwraca wszystkie punkty umiejętności.
- Nowe umiejętności bierne: strzał mierzony i słaby punkt (krytyk ×2) łucznika, odskok (dalszy, tańszy unik), cichy krok, kamuflaż przy krzakach i cios z zaskoczenia łowcy.
- Zdolności specjalne (8) zdobywane wyczynami, nie punktami: Błogosławieństwo lasu (Leszy), Zarodnikowa chmura (Grzybiec zimą, klawisz N), Pieczęć strażnika (strażnik podziemi), Lekkość chmur (skrzynie na 3 latających wyspach), Krwawy szał (przetrwany krwawy księżyc), Przyjaciel wioski (handel w 3 wioskach — lepsze ceny, a strażnicy wioski biegną ci na pomoc), Pan zwierząt (5 oswojonych gatunków) i Wędrowiec (4 krainy i 5 stylów jaskiń). Działa jedna naraz.
- Szeptucha — zielarka w chacie na skraju każdej wioski (przed chatą suszarnia ziół). Budzi zdobytą zdolność specjalną: pierwszy wybór za darmo, każda zmiana za podarunek (2 plastry miodu albo kwiat lilii i suszony grzyb). Handluje naparem z lilii, kwiatami lilii, suszonymi grzybami i Kryształem zapomnienia.
- Dziennik: nowa zakładka „Zdolności” z opisem każdej zdolności specjalnej, warunkiem zdobycia i postępem.
- Pułapki łowcy: wnyki (łapią małe zwierzęta) i potrzask (rani i unieruchamia większe stwory i potwory). Postaw, poczekaj, E — zastaw ponownie albo zabierz.
- Specjalne strzały łucznika: ogniste (podpalają, Leszy dostaje podwójnie), przebijające (zawsze trafiają, mocniej w pancerne stwory) i z siecią (unieruchamiają i spowalniają). Łuk sam bierze pierwsze specjalne strzały z paska.
- Wszystkie pola drzewka umiejętności już działają — m.in. niezłomność i drugi oddech wojownika, inspiracja (premia dla graczy obok), szybsze naciąganie łuku, żar maga, węch i czytanie lasu (zwierzęta, nory i barcie na mapie), przyjaciel zwierząt i sfora łowcy oraz zielarstwo (jedzenie leczy mocniej).

### Zmieniono

- Nowe sterowanie myszą: kursor jest zawsze widoczny. Przytrzymany i przeciągnięty PPM obraca kamerę; kliknięcie PPM w miejsce — postać sama tam idzie, w stwora — wybiera go jako cel i podchodzi. LPM atakuje i wykonuje działania, a postać obraca się w stronę kursora. Kliknięcie w pole paska wybiera przedmiot. Widok z pierwszej osoby (V) działa po staremu.
- Blok tarczą: X albo boczny przycisk myszy (z pierwszej osoby także PPM).
- Chodzenie po kliknięciu PPM idzie najkrótszą drogą — omija drzewa, krzaki, kamienie, domy, płoty i wodę — i pokazuje ją na ziemi (kropki od postaci do celu, czerwone przy stworze) ze znacznikiem miejsca. Uciekającego stwora postać goni do skutku, a droga przelicza się na bieżąco. Po dojściu postać zostaje przy stworze, a gdy ten odejdzie, znów idzie za nim.
- Doświadczenie przyznawane w mniejszych ilościach: kruszec zależnie od rodzaju (węgiel najmniej, kryształ najwięcej), drzewa zależnie od twardości i wielkości, trafienia w walce, pokonane stwory zależnie od siły, dużo za bossów (Leszy, Krzaczor), po trochu za wytwarzanie, budowę i ryby.
- Zdolności ostateczne (poziom 20) zdobywa się z końca dowolnej gałęzi swojej klasy.

### Naprawiono

- Ścięte drzewa (zwłaszcza palmy i drzewa tropikalne) nie falują już na wietrze, gdy leżą.
- NPC nie przenikają przez siebie — rozsuwają się, gdy na siebie wejdą.
- Wejście do jaskini bez E nie wyrzuca już od razu z powrotem na powierzchnię (czarny ekran).
- Po zamknięciu okna (F6, ekwipunek, wytwarzanie, dziennik, mapa) kursor nie znika.
- Kliknięcie PPM w oswojone zwierzę (kot, wilk) nigdy nie robi z niego celu ataku — postać podchodzi i wybiera je do koła działań.
- Sprint (Shift) działa także przy chodzeniu po kliknięciu PPM.
- W walce LPM nie ścina już przypadkiem drzew, nie kopie i nie zbiera — przez kilka sekund po ciosie, strzale, otrzymaniu obrażeń albo gdy potwór jest blisko.
- Gra sieciowa: efekty czarów i zdolności (pociski, ogień, lód, meteor, burza, przywołanie) widzą teraz wszyscy gracze, nie tylko rzucający.
- Gra sieciowa: cichy krok i kamuflaż działają też dla graczy dołączonych, nie tylko dla gospodarza.
- W oknie postaci napis o zdolnościach specjalnych nie nachodzi już na pasek podpowiedzi.

</details>

[← Wiki](README.pl.md)　·　[GitHub Releases](https://github.com/damian5602/kindlewood/releases)
