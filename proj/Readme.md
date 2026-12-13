# Projekt: Darwin World

Niniejsza treść została zaadaptowana przez Aleksandra Smywińskiego-Pohla na podstawie opisu oraz ilustracji przygotowanych przez Wojciecha Kosiora. Inspiracją dla niego była z kolei książka "Land of Lisp" Conrada Barskiego, który zaś zainspirował się artykułem w "Scientific American". A na końcu modyfikacje wprowadził Radosław Łazarz, bazując częściowo na książce "Algorytmy genetyczne i ich zastosowania" Davida E. Goldberga. Aktualną wersję przeredagował i rozszerzył Michał Idzik.

## Cel projektu

Stwórzmy grę! Nie będzie to jednak gra, w którą my gramy. Zamiast tego będzie to świat, który ewoluuje na naszych oczach! Stworzymy środowisko stepów i dżungli ze zwierzakami, które biegają, buszują w zaroślach, jedzą i rozmnażają się. A po kilku milionach lat zobaczymy, że wyewoluowały w różne gatunki!

<p align="center"><img src="zwierzak.jpg" style="width:600px" /></p>

Świat naszej gry jest dość prosty. Składa się ze zwykłej, prostokątnej połaci podzielonej na kwadratowe pola. Większość świata pokrywają stepy, na których rośnie niewiele roślin stanowiących pożywienie zwierzaków. Niektóre rejeony porasta jednak dżungla, gdzie rośliny rosną dużo szybciej. Rośliny będą wyrastały w losowych miejscach, ale ich koncentracja będzie większa w dżungli niż na stepie.

<p align="center"><img src="dzungla.jpg" style="width:600px" /></p>

Nasze zwierzaki, które są roślinożercami, będą przemierzały ten świat w poszukiwaniu pożywienia. Każdy zwierzak ma określoną energię, która zmniejsza się co dnia. Znalezienie i zjedzenie rośliny zwiększa poziom energii o pewną wartość.

## Anatomia zwierzaka

<p align="center"><img src="zwierzak2.jpg" style="width:400px" /></p>

Musimy śledzić kilka cech każdego zwierzaka. Po pierwsze, zarówno w przypadku rośliny jak i tych, którzy je zjadają, musimy znać koordynaty `x` i `y`. Wskazują nam one, gdzie dany zwierzak lub roślina jest na mapie.

Musimy także wiedzieć, ile energii ma dany zwierzak. To darwinowska gra o przetrwanie, więc jeśli zwierzak nie zdoła zdobyć odpowiedniej ilości pożywienia, będzie głodować i zdechnie...  Energia mówi nam o tym, ile dni funkcjonowania zostało jeszcze danemu zwierzakowi. Musi ono koniecznie znaleźć więcej jedzenia, zanim jej zapas się wyczerpie.

<p align="center"><img src="kierunki.jpg" style="width:600px" /></p>

Musimy również pamiętać, w którą stronę zwierzak jest zwrócony. Jest to ważne, ponieważ każdego dnia będzie ono poruszać się na mapie w tym właśnie kierunku. Istnieje osiem różnych możliwych pozycji i tyle samo możliwych obrotów. Obrót `0` oznacza, że zwierzak nie zmienia swojej orientacji, obrót `1` oznacza, że zwierzak obraca się o 45°, `2`, o 90°, itd. Przykładowo: jeśli zwierzak był skierowany na północ i obrót wynosi `1`, to zwierzak skierowany jest teraz na północny wschód.

Na koniec musimy także przechowywać geny zwierzaka. Każdy zwierzak ma N genów, z których każdy jest jedną liczbą z zakresu od `0` do `7`. Geny te opisują (w bardzo uproszczony sposób) schemat zachowania danej istoty. Egzystencja naszych zwierzaków ma cykliczną naturę. Każdy z nich przechowuje informację o tym, z którego fragmentu swojego genomu będzie korzystał najbliższego dnia. Podczas każdego ruchu zwierzak zmienia najpierw swoje ustawienie, obracając się zgodnie z aktualnie aktywnym genem, a potem porusza się o jedno pole w wyznaczonym kierunku. Następnie gen ulega dezaktywacji, a aktywuje się gen na prawo od niego (będzie sterował zwierzakiem kolejnego dnia). Gdy geny skończą się, to aktywacja wraca na początek ich listy. Przykładowo - genom:
`0 0 7 0 4`
oznacza, że żyjątko będzie kolejno: szło przed siebie, szło przed siebie, szło nieco w lewo, szło przed siebie, zawracało, szło przed siebie, ... - itd.

W domyślnym wariancie projektu mapa działa jak kula ziemska, tzn. po dotarciu do lewej krawędzi mapy, zwierzak wychodzi z prawej strony. Po dotarciu do jednego z biegunów (północnego lub południowego) odbija się od nich, zmieniając zwrot swojego wektora ruchu na przeciwny.

## Roślinność

Nowe rośliny pojawiają się na mapie każdego dnia. Lokalizacja nowych roślin jest losowa, ale z większym prawdopodobieństwem roślina pojawi się na preferowanym polu (dżungli). W domyślnym wariancie projektu dżungla to obszar zlokalizowany wokół równika. Równik definiujemy jako ciag rzędów mapy zlokalizowany w jej centrum. Zajmuje on 20% wysokości mapy. Zakładamy, że rozrost roślin działa zgodnie z zasadą Pareto: istnieje 80% szans, że roślina wyrośnie w dżungli, zajmującej 20% mapy.

## Konsumpcja i rozmnażanie

Jedzenie jest prostym procesem. Zakładamy, że zwierzak zjada roślinę, gdy stanie na jej polu, a jego energia wzrasta wtedy o z góry zdefiniowaną wartość.

Rozmnażanie jest zwykle najciekawszą częścią każdej symulacji ze zwierzakami. Zdrowe młode może mieć tylko zdrowa para rodziców, dlatego nasze zwierzaki będą się rozmnażać tylko jeśli mają odpowiednią ilość energii. Przy reprodukcji rodzice tracą na rzecz młodego pewną część swojej energii - ta energia będzie rónocześnie stanowić startową energię ich potomka.

Urodzone zwierzę otrzymuje genotyp będący krzyżówką genotypów rodziców. Udział genów jest proporcjonalny do energii rodziców i wyznacza miejsce podziału genotypu. Przykładowo, jeśli jeden rodzic ma 50, a  drugi 150 punktów energii, to dziecko otrzyma 25% genów pierwszego oraz 75% genów drugiego rodzica. Udział ten określa miejsce przecięcia genotypu, przyjmując, że geny są uporządkowane. W pierwszym kroku losowana jest strona genotypu, z której zostanie wzięta część osobnika silniejszego, np. *prawa*. W tym przypadku dziecko otrzymałoby odcinek obejmujący 25% *lewych* genów pierwszego rodzica oraz 75% *prawych* genów drugiego rodzica. Jeśli jednak wylosowana byłaby strona *lewa*, to dziecko otrzymałoby 75% *lewych* genów silniejszego osobnika oraz 25% *prawych* genów. Na koniec mają zaś miejsce mutacje: losowa liczba (wybranych również losowo) genów potomka zmienia swoje wartości na zupełnie nowe.


## Symulacja

Symulacja każdego dnia składa się z poniższej sekwencji kroków:

1. Usunięcie martwych zwierzaków z mapy.
2. Skręt i przemieszczenie każdego zwierzaka.
3. Konsumpcja roślin, na których pola weszły zwierzaki.
4. Rozmnażanie się najedzonych zwierzaków znajdujących się na tym samym polu.
5. Wzrastanie nowych roślin na wybranych polach mapy.

Daną symulację opisuje szereg parametrów:

* wysokość i szerokość mapy,
* wariant mapy/rośliności/zachowania (zależne od wariantu projektu, wyjaśnione niżej),
* startowa liczba roślin,
* energia zapewniana przez zjedzenie jednej rośliny,
* liczba roślin wyrastająca każdego dnia,
* startowa liczba zwierzaków,
* startowa energia zwierzaków,
* energia tracona przez zwierzaka na koniec dnia,
* energia konieczna, by uznać zwierzaka za najedzonego (i gotowego do rozmnażania),
* energia rodziców zużywana by stworzyć potomka,
* minimalna i maksymalna liczba mutacji u potomków (może być równa `0`),
* długość genomu zwierzaków.

## Wymagania dla aplikacji

Na potrzeby projektu każda para zakłada nowe repozytorium (prywatne!) o nazwie `PO_[rok]_[dzień][godzina]_[nazwisko1]_[nazwisko2]` (np. `PO_2026_PN1315_WOKULSKI_ŁĘCKA`) i dodaje do niego swojego prowadzącego. 

Aplikacja ma być realizowana z użyciem graficznego interfejsu użytkownika z wykorzystaniem biblioteki JavaFX. Można skorzystać z kodu, przygotowanego podczas laboratorium i go rozwinąć. Nie jest dozwolone korzystanie z cudzych prac (z obecnej lub poprzednich edycji). Wykrycie niesamodzielnej pracy będzie traktowane jak plagiat i poskutkuje brakiem zaliczenia przedmiotu!

Wymagania projektu dzielimy na **część podstawową**, z którą można otrzymać **maksymalnie połowę punktów (16xp)** oraz rozszerzenia, które można dobrać w dowolnej ilości. Każde rozszerzenie daje określoną liczbę punktów. **Sumarycznie za cały projekt można otrzymać 32xp  (powiększone o ewentualne bonusy wynikające z zgromadzonych pietruszek).**. W przypadku zrealizowania rozszerzeń w sumie przekraczającej maksymalną liczbę punktów nadal można otrzymać maks. 32xp, ale przyznawana jest również dodatkowa **srebrna skrzynka**.

### Część podstawowa (maks. 16xp)

1. Umożliwienie uruchamiania symulacji o wybranych konfiguracjach.
   1. Konfiguracja to zestaw wartości parametrów opisanych powyżej. Każdy parametr można określić z poziomu interfejsu graficznego.
   1. Aplikacja powinna zapewniać domyślną konfigurację oraz możliwość zmiany parametrów.
   1. Niektóre z wariantów projektów wymagają zdefiniowania dodatkowych parametrów.
   1. Można założyć, że mapa ma określoną maksymalną wysokość i szerokość (tak by mieściła się sensownie na ekranie).

2. Uruchomienie symulacji powinno skutkować pojawieniem się nowego okna obsługującego daną symulację.

3. Sekcja symulacji ma wyświetlać animację pokazującą pozycje zwierzaków i innych obiektów na mapie tak, by dało się rozróżnić różne typy obiektów.

4. Program musi umożliwiać zatrzymywanie oraz wznawianie animacji w dowolnym momencie.

5. Program ma pozwalać na śledzenie następujących statystyk dla aktualnej sytuacji w symulacji:
   * liczby wszystkich zwierzaków,
   * liczby wszystkich roślin,
   * liczby wolnych pól,
   * najpopularniejszych genotypów,
   * średniego poziomu energii dla żyjących zwierzaków,
   * średniej długości życia zwierzaków dla martwych zwierzaków (wartość uwzględnia wszystkie nieżyjące zwierzaki - od początku symulacji),
   * średniej liczby dzieci dla żyjących zwierzaków (wartość uwzględnia wszystkie powstałe zwierzaki, a nie tylko zwierzaki powstałe w danej epoce).

6. Program powinien realizować wariant projektu wylosowany na pierwszych zajęciach. Wariant jest związany z alternatywnym przebiegiem symulacji i powinien być wybierany jako jeden z elementów konfiguracji. Opis wszystkich wariantów [znajduje się w sekcji poniżej](#Warianty-projektu).

### Rozszerzenia (maks. 16xp)

 Można wybrać dowolne z podanej listy w dowolnej liczbie:

- Uruchamianie wielu symulacji jednocześnie w osobnych okienkach **(+2xp)**
- Wizualizowanie energii zwierzaków (np. kolor/pasek pod obiektem) na żywo w trakcie symulacji **(+2xp)**
- Zapisywanie i wczytywanie konfiguracji symulacji do pliku oraz zapewnienie listy "presetów" **(+2xp)**
- Podglądanie statystyk danego zwierzaka **(+3xp)**
  Po zatrzymaniu symulacji można zaznaczyć zwierzaka jako wybranego do śledzenia. Od tego momentu (do zatrzymania śledzenia) UI powinien przekazywać nam informacje o jego statusie i historii:
  - jaki ma genom,
  - która jego część jest aktywowana,
  - ile ma energii,
  - ile zjadł roślin,
  - ile posiada dzieci,
  - ile posiada potomków (niekoniecznie będących bezpośrednio dziećmi),
  - ile dni już żyje (jeżeli żyje),
  - którego dnia zmarło (jeżeli żywot już skończyło).
- Wyróżnianie wizualne zwierzaków z dominującym (najpopularniejszym) genotypem oraz pozycji preferowanych przez rośliny **(+2xp)**
- Zapisywanie statystyk symulacji do pliku CSV po każdym dniu **(+2xp)** - plik powinien być możliwy do otworzenia np. w Excelu w celu wizualizacji przebiegu wartości danej statystyki.
- Wizualizacja wybranej statystyki na wykresie, zmieniającym się w trakcie symulacji **(+2xp)** - ważne, by dało się określić w aplikacji, którą statystykę śledzimy (np. średnia energia zwierzaków albo średnia długość życia)
- Skalowanie rozmiaru mapy w zależności od rozmiaru **(+2xp)** - np. mapa o dużych wymiarach powinna mieć bardziej zagęszczoną wizualnie siatkę.
- Przewijanie krokowe symulacji w przód i w tył **(+3xp)**
- Własny, **zaakceptowany przez prowadzącego** pomysł **(+2xp)**

## Ocenianie

Podczas oceniania uwzględniane będą następujące czynniki:
1. Funkcjonalność - kompletność programu i pokrycie wszystkich wymagań, a także (przynajmniej minimalnie przyzwoita) ergonomia interfejsu użytkownika.
2. Kod programu 
   - Architektura - dekompozycja problemu, projekt modelu aplikacji, zastosowawnie wzorców projektowych;
   - Clean code - estetyka kodu, czytelność, stosowanie zasad SOLID, poprawne nazewnictwo itp;
   - Wydajność i techniczna realizacja - dobieranie odpowiednich narzędzi i algorytmów do problemów, prawidłowa obsługa wątków itp.
   - Obsługa błędów i zasobów zewnętrznych
   - Testy - powinny weryfikować przynajmniej kluczowe fragmenty logiki aplikacji

## Warianty projektu

Każdy zespół otrzyma od prowadzącego wariant projektu, który może wpływać na różne aspekty symulacji (np. typy obiektów na mapie, zachowanie roślinności itp). Projekt należy zrealizować tak, by dało się uruchomić symulację w wariancie podstawowym oraz w wariancie przydzielonym przez prowadzącego. Powinien być to element konfiguracji programu.

| Oznaczenie | Nazwa wariantu | Opis                                                         | Parametry                                                    |
| ---------- | -------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| A          | Szarańcza      | Świat symulacji pozwala teraz roślinom gromadzić ładunki, gdy kolejna wyrośnie na danym polu, przez co wystarczają na wiele posiłków. W odpowiedzi zwierzęta dzielą się wiedzą o najlepszych miejscach, ale nie każde chce słuchać innych. Każde zwierzę pamięta 1 miejsce, które dotychczas odwiedziło - to, gdzie było najwięcej ładunków roślin. <br />W każdym ruchu zwierzę losuje czy porusza się zgodnie ze swoim genomem (**żądza przygód**), zmierza do miejsca, gdzie pamięta najwięcej ładunków roślin (**nostalgia**), czy do miejsca, gdzie cały rój zwierząt znalazł najwięcej ładunków w poprzedniej iteracji (**towarzyskość**) z prawdopodobieństwem proporcjonalnym do odpowiednich parametrów.<br />Aplikacja powinna wizualizować ładunki roślin i pozwalać podglądać aktualne zachowanie każdego zwierzaka w danym dniu. | - Maksymalna liczba ładunków jednej rośliny<br /><br />Parametry zachowania (sumują się do 1): <br /> - żądza przygód<br/> - nostalgia<br/> - towarzyskość<br/> |
| B          | Epidemia       | Co jakiś czas w trakcie symulacji pojawia się **zakażona roślina**, po zjedzeniu której zwierzak zaczyna **chorować**. Niestety choroba jest silnie zakaźna, więc każdy zwierzak który nawet na chwilę znajdzie się na jednym polu z zarażonym również może zachorować. Prawdopodobieństwo zachorowania rośnie wraz z wiekiem zwierzaka. <br> Choroba powoduje, że zwierzak zużywa więcej energii na koniec dnia i nie może się rozmnażać. Zjedzenie rośliny pozwala wyzdrowieć z określonym prawdopodobieństwem. Zwierzaki, które przebyły już chorobę zyskują częściową **odporność** na potencjalne kolejne zachorowania.<br>Aplikacja powinna wizualizować chore zwierzaki, zakażone rośliny i odporność zwierzaka. | - prawdopodobieństwo pojawienia się zakażonej rośliny<br />- energia tracona przez chorobę<br />- prawdopodobieństwo wyzdrowienia po zjedzeniu rośliny<br />- odporność po przebyciu choroby (wartość obniżająca prawdopodobieństwo zachorowania) |
| C          | Drogi          | Często uczęszczane pola na mapie po jakimś czasie zostają wydeptane i stają się **drogą**. Po wejściu na drogę zwierzak dostaje premię do poruszania się - może wykonać dodatkowy ruch w tym samym dniu (zgodnie ze swoim genotypem). <br />Rzadko uczęszczane drogi ulegają stopniowej degradacji i po jakimś czasie znów stają się normalną ziemią. <br />W tym wariancie należy umożliwić podmienianie sposobu rozrastania się roślin. Oprócz domyślnego równika dostępna jest również opcja, w której rośliny rosną oddalonych od siebie **skupiskach** (80% szans że roślina wyrośnie obok innej rośliny, 20% że na pozostałych polach). <br>Drogi i ich stopień degradacji powinny być wizualizowane w aplikacji. | - próg popularności, po przekroczeniu którego pole staje się drogą<br />- próg popularności, po przekroczeniu którego droga degraduje się do zwykłego pola<br />- startowa liczba skupisk rośliny (dla opcji z roślinami rosnącymi w skupiskach) |
| D          | Instynkty       | Genom to już nie tylko obroty. Oprócz genów 0–7 istnieją dwa geny specjalne, czyli **instynkty**:<br> - **głód**: zwierzak obraca się w stronę najbliższej rośliny w zasięgu zmysłów i robi krok,<br> - **popęd**: tak samo, ale celem jest najbliższy najedzony zwierzak.<br>Jeśli w zasięgu nie ma celu, gen specjalny działa jak gen 0. Każde wykonanie genu specjalnego kosztuje dodatkową energię, także wtedy, gdy zwierzak niczego nie znalazł. Odległość liczymy w krokach zwierzaka (ruch po skosie to jeden krok), a remisy rozstrzygamy losowo. <br>Na starcie genomy składają się wyłącznie z genów 0–7. Instynkty powstają tylko przez mutacje: zmutowany gen z zadanym prawdopodobieństwem staje się genem specjalnym. Dalej dziedziczą się jak wszystkie inne geny. O tym, czy zwierzaki nauczą się szukać jedzenia, decyduje więc ewolucja, a nie parametr symulacji.<br>Aplikacja powinna pokazywać udział każdego instynktu w genach populacji oraz wyróżniać zwierzaki, które danego dnia użyły zmysłów. |- zasięg zmysłów<br />- koszt energii użycia zmysłów<br />- prawdopodobieństwo, że mutacja da gen specjalny |
| E          | Metamorfoza | Zwierzak przechodzi w życiu przez trzy stadia: larwę, poczwarkę i postać dorosłą. <br> - **Larwa** rusza się i je jak zwykły zwierzak, ale się nie rozmnaża. Gdy zgromadzi energię potrzebną do przepoczwarczenia, zostaje poczwarką.<br> - **Poczwarka** przez zadaną liczbę dni nie rusza się, nie je i się nie rozmnaża. Energię traci jak zwykle.<br>- **Dorosły** rusza się i rozmnaża, ale już nie je. Żyje z zapasów zgromadzonych jako larwa.<br>Larwa korzysta tylko z pierwszej połowy genomu, a dorosły tylko z drugiej (przy nieparzystej długości środkowy gen należy do larwy). Jeden genom opisuje więc dwa sposoby poruszania się: jeden do szukania jedzenia, drugi do szukania partnera. Zwierzaki startowe i nowo narodzone są larwami.<br>Aplikacja powinna rozróżniać stadia na mapie i pokazywać liczbę zwierzaków w każdym stadium. | - energia potrzebna do przepoczwarczenia<br />- liczba dni w stadium poczwarki |
| F          | Deus Ex Machina | Instrukcja obiecuje, że nie będzie to gra, w którą gramy. W tym wariancie trochę jednak gramy: użytkownik może ingerować w działającą symulację, klikając na mapie. Do wyboru są trzy interwencje:<br>- **manna z nieba**: na wszystkich wolnych polach w zadanym promieniu od klikniętego pola wyrastają rośliny,<br>- **meteoryt**: w tym samym promieniu znikają wszystkie rośliny i giną wszystkie zwierzaki,<br>- **susza**: w tym promieniu przez zadaną liczbę dni nie rosną nowe rośliny.<br>Każda interwencja kosztuje **boską energię**, która odnawia się o stałą wartość każdego dnia. Interwencje nie wymagają zatrzymania symulacji: są wykonywane w kolejności zgłoszenia na początku najbliższego dnia. Jest też tryb kapryśnego bóstwa, w którym aplikacja sama zleca losowe interwencje z zadanym prawdopodobieństwem na dzień, więc symulacja może działać bez udziału użytkownika.<br>Aplikacja powinna pokazywać stan boskiej energii, wyróżnienie pól objętych suszą i statystykę liczby boskich interwencji każdego rodzaju. | - promień interwencji<br />- koszt interwencji<br />- dzienny przyrost boskiej energii<br />- czas trwania suszy<br />- prawdopodobieństwo losowej interwencji |
| G          | Wieloświat | Symulacje przestają być od siebie odizolowane. Wszystkie symulacje uruchomione z tej samej konfiguracji tworzą **pierścień światów**. Zwierzak, który próbuje wyjść poza biegun północny, nie odbija się, tylko przechodzi do następnego świata w pierścieniu: pojawia się tam przy biegunie południowym, w tej samej kolumnie. Przez biegun południowy przechodzi się tak samo do poprzedniego świata. Jeśli działa tylko jeden świat, jest on własnym sąsiadem.<br>Wędrowiec zachowuje genom, wiek i liczbę dzieci, a za przejście płaci zadaną energią. Światy działają niezależnie: każdy w swoim tempie, każdy można zatrzymać. Przybysze czekają na granicy i wchodzą na mapę na początku najbliższego dnia świata docelowego. Zamknięcie okna usuwa świat z pierścienia razem ze zwierzakami, które czekały na jego granicy.<br>Aplikacja powinna wyróżniać przybyszów i pokazywać w każdym świecie, ile zwierzaków przybyło, ile odeszło i ile czeka na granicy.<br />**Uwaga**: w tym wariancie konieczne jest wykonanie rozszerzenia z wieloma symulacjami. Nadal jednak otrzymuje się za nie dodatkowe **2xp**. | energia tracona przy przejściu między światami  |
| H          | Influencerzy | Zwierzak, którego energia przekroczy próg popularności, zostaje **influencerem**. Inne zwierzaki w zadanym promieniu od influencera mogą go zaobserwować z określonym prawdopodobieństwem. Każdy zwierzak może obserwować tylko jednego influencera naraz.<br>Obserwujący w każdym ruchu z prawdopodobieństwem **podatności na trendy** ignoruje swój genotyp i kopiuje ruch swojego idola. W zamian influencer dostaje **prowizję za lokowanie produktu**: określoną liczbę punktów energii za każdym razem, gdy któryś z jego obserwujących zje roślinę.<br>Gdy energia influencera spadnie poniżej **progu popularności**, traci on status, a wszyscy obserwujący automatycznie się od niego odcinają i przestają obserwować. To samo dzieje się po śmierci influencera. Zwierzaki wracają do normalnego zachowania i mogą zaobserwować kogoś nowego.<br>Aplikacja powinna wyróżniać influencerów i ich obserwujących oraz pokazywać liczbę obserwujących każdego influencera i największego influencera w historii symulacji. | - próg popularności<br />- promień zasięgu<br />- prawdopodobieństwo zaobserwowania<br />- podatność na trendy<br />- wysokość prowizji |
| I          | Hipsterzy    | Każdy zwierzak ma dziedziczny **kolor futra** (z puli dostępnych kolorów). Na starcie kolory są losowane. Potomek dziedziczy kolor po losowo wybranym rodzicu, a z małym prawdopodobieństwem kolor mutuje na inny.<br>Zwierzaki są **hipsterami**. Nie chcą się rozmnażać z partnerem, którego kolor jest *mainstreamowy*, czyli ma udział w populacji większy niż **próg mainstreamu**. Jeśli na polu jest kilku kandydatów do rozmnażania, wybierany jest ten o najrzadszym kolorze.<br>Udziały kolorów są liczone raz dziennie, na koniec dnia, i obowiązują przez cały następny dzień. Kiedy kolor staje się modny, jego nosiciele mają więcej potomstwa, więc kolor rośnie, aż przekroczy próg i przestanie być atrakcyjny. Spodziewamy się więc cyklicznych fal mody.<br>Aplikacja powinna rysować zwierzaki w ich kolorach oraz pokazywać wykres udziału kolorów w czasie, aktualnie najmodniejszy kolor i kolory uznane za mainstream | - liczba kolorów<br />- prawdopodobieństwo mutacji koloru<br />- próg mainstreamu |
| J          | Testament        | Zwierzaki odkładają na starość. Przy każdym posiłku określony procent zdobytej energii trafia do **skarbonki** zamiast na bieżące potrzeby. Energii ze skarbonki nie można zużyć za życia.<br>Po śmierci zwierzaka zawartość skarbonki trafia do żyjących dzieci. Jeśli żadne dziecko nie żyje, spadek przechodzi na wnuki, potem na prawnuki. Jeśli nie ma żadnego żyjącego potomka, spadek przepada na rzecz **Skarbu Państwa**: na polu śmierci i wokół niego wyrastają rośliny o łącznej wartości zbliżonej do spadku.<br>Sposób podziału jest dziedziczną cechą: **po równo** albo **wszystko dla ulubieńca**, czyli potomka o największej energii. Potomek dziedziczy tę cechę po rodzicu z większą energią.<br>Jeśli w dniu podziału co najmniej dwóch spadkobierców stoi na tym samym polu, dochodzi do kłótni o spadek i określona część spadku przepada na koszty sądowe.<br>Aplikacja powinna pokazywać stan skarbonki zwierzaka, liczbę rozdzielonych spadków, łączną energię przekazaną Skarbowi Państwa i liczbę kłótni o spadek. | - procent oszczędzania<br>- koszty sądowe |



## FAQ

(A właściwie odpowiedzi na nie)

* Nowo narodzony (lub wygenerowany) zwierzak jest ustawiony w losowym kierunku. Ma też aktywowany losowy gen (niekoniecznie pierwszy).
* Narodzone dziecko pojawia się na tym samym polu co jego rodzice.
* UI nie musi pozwalać na wprowadzanie dowolnych wartości parametrów. Lepiej ograniczyć dopuszczalne zakresy (w szczególności do takich, które nie spowodują natychmiastowego zawieszenia aplikacji).
* Energię traktujemy całkowitoliczbowo. Pilnujemy jednak, by jej jedynym źródłem były rośliny (po rozmnażaniu się suma energii organizmów na danym polu powinna być taka sama jak przed rozmnażaniem).
* Jeżeli na jednym polu kilka zwierzaków rywalizuje o roślinę (albo o możliwość rozmnażania), to konflikt ten jest rozwiązywany w następujący sposób:
  - pierwszeństwo mają organizmy o największej energii,
  - jeżeli to nie pozwala rozstrzygnąć, to pierwszeństwo mają organizmy najstarsze,
  - jeżeli to nie pozwala rozstrzygnąć, to pierwszeństwo mają organizmy o największej liczbie dzieci,
  - jeżeli to nie pozwala rozstrzygnąć, to wśród remisujących organizmów wybieramy losowo.
* Rośliny mogą rosnąć tam, gdzie stoją zwierzaki. Zjadanie ma miejsce w momencie wchodzenia na pole. Potem zwierzak nie przeszkadza już w istnieniu rośliny.
* Nowe rośliny nie pojawiają się, jeżeli nie ma już dla nich miejsca na mapie.
* Statystyki nie muszą być prezentowane w formie wykresu (choć na pewno byłoby to ciekawe usprawnienie).
* Powyższa specyfikacja może różnić się trochę (lub bardzo) od analogicznych dokumentów znanych ubiegłym rocznikom. Zaleca się czujność i unikanie dróg na skróty. :)

# Przykładowe implementacje

Uwaga: przedstawione implementacje niekoniecznie spełniają tegoroczne wymagania.

* https://www.youtube.com/watch?v=4FangGEpwe4
