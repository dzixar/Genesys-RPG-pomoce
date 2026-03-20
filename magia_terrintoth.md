

# Magia w Terrinoth — Kompletny Przewodnik

---

## Spis treści

1. [Trzy tradycje magiczne](#1-trzy-tradycje-magiczne)
2. [Jak działa magia — krok po kroku](#2-jak-działa-magia--krok-po-kroku)
3. [Akcje magiczne — pełna lista](#3-akcje-magiczne--pełna-lista)
   - [3.1 Atak (Attack)](#31-atak-attack)
   - [3.2 Wzmocnienie (Augment)](#32-wzmocnienie-augment)
   - [3.3 Bariera (Barrier)](#33-bariera-barrier)
   - [3.4 Przywołanie (Conjure)](#34-przywołanie-conjure)
   - [3.5 Klątwa (Curse)](#35-klątwa-curse)
   - [3.6 Rozproszenie (Dispel)](#36-rozproszenie-dispel)
   - [3.7 Leczenie (Heal)](#37-leczenie-heal)
   - [3.8 Transformacja (Transform)](#38-transformacja-transform)
   - [3.9 Użyteczność (Utility)](#39-użyteczność-utility)
4. [Wydawanie symboli przy zaklęciach](#4-wydawanie-symboli-przy-zaklęciach)
5. [Narzędzia magiczne — implementy](#5-narzędzia-magiczne--implementy)
6. [Talenty magiczne](#6-talenty-magiczne)
7. [Mroczna magia — Ynfernael](#7-mroczna-magia--ynfernael)
8. [Kamienie Runiczne (Runebound Shards)](#8-kamienie-runiczne-runebound-shards)
9. [Przykłady budowy zaklęć](#9-przykłady-budowy-zaklęć)
10. [Ściągawka magii](#10-ściągawka-magii)

---

## 1. Trzy tradycje magiczne

W Terrinoth istnieją trzy odrębne tradycje magiczne, z których każda korzysta z innej umiejętności i innej cechy.

### Przegląd tradycji

| Tradycja | Umiejętność | Cecha | Źródło mocy |
|---|---|---|---|
| **Magika** (Arcana) | Arcana | **Intelekt** | Runy, naukowe badanie magii, Kamienie Runiczne |
| **Boska** (Divine) | Divine | **Siła woli** | Wiara, modlitwy do bogów (Kellos, Aris, Nordros i inni) |
| **Pierwotna** (Primal) | Primal | **Spryt** | Duchy natury, siły żywiołów, szamanizm |

### Dostępne akcje magiczne wg tradycji

| Akcja magiczna | Magika (Arcana) | Boska (Divine) | Pierwotna (Primal) |
|---|:---:|:---:|:---:|
| Atak (Attack) | ✅ | ✅ | ✅ |
| Wzmocnienie (Augment) | ✅ | ✅ | ✅ |
| Bariera (Barrier) | ✅ | ✅ | ✅ |
| Przywołanie (Conjure) | ✅ | ✅ | ✅ |
| Klątwa (Curse) | ✅ | ✅ | ✅ |
| Rozproszenie (Dispel) | ✅ | ✅ | ✅ |
| **Leczenie (Heal)** | ❌ | ✅ | ✅ |
| **Transformacja (Transform)** | ✅ | ❌ | ✅ |
| Użyteczność (Utility) | ✅ | ✅ | ✅ |

> **Kluczowe ograniczenia:**
> - **Magika nie może leczyć** — uczeni-runiści manipulują energią, nie ciałem
> - **Tradycja boska nie może transformować** — bogowie kształtują ducha, nie ciało
> - **Tradycja pierwotna ma dostęp do wszystkiego** — natura jest wszechogarniająca

### Smak narracyjny każdej tradycji

#### 🔷 Magika (Arcana)

- **Jak wygląda:** Świecące runy, geometryczne wzory, iskrzące się glify, magiczne pieczęcie
- **Kto korzysta:** Runiści z akademii w Greyhaven, uczeni Verto Magica, mistrzowie runów
- **Klimat:** Precyzyjny, intelektualny, naukowy — magia jako rzemiosło i nauka
- **Typowe zaklęcia:** Pociski runiczne, bariery z glifów, przywołanie konstruktów, transmutacja

#### ☀ Tradycja boska (Divine)

- **Jak wygląda:** Złote światło, aureole, boska energia, błogosławieństwa, promienie
- **Kto korzysta:** Kapłani Kellosa, paladyni, duchowni Aris, wyrocznie
- **Klimat:** Pobożny, charyzmatyczny, heroiczny — magia jako dar i modlitwa
- **Typowe zaklęcia:** Leczenie przez wiarę, boskie promienie, ochronne błogosławieństwa, klątwy na niegodziwych

#### 🌿 Tradycja pierwotna (Primal)

- **Jak wygląda:** Korzenie wyrastające z ziemi, wicher, języki ognia, zwierzęce duchy, mgła
- **Kto korzysta:** Szamani, druidzi z Bloodwood, wędrowni uzdrowiciele, barbarzyńscy czarownicy
- **Klimat:** Dziki, intuicyjny, instynktowny — magia jako dialog z naturą
- **Typowe zaklęcia:** Ciernie oplatające wroga, przemiana w wilka, leczenie ziołami i duchami, przywołanie żywiołaków

---

## 2. Jak działa magia — krok po kroku

Magia w Genesys/Terrinoth jest **modularna** — nie ma listy zaklęć do zapamiętania. Zamiast tego **budujesz zaklęcie** z komponentów przy każdym rzucie.

### Procedura rzucania zaklęcia

```
KROK 1: Wybierz AKCJĘ MAGICZNĄ
         (Atak, Leczenie, Bariera, itd.)
              ↓
KROK 2: Zanotuj BAZOWĄ TRUDNOŚĆ
         (np. Atak = Łatwa/1🟣)
              ↓
KROK 3: Dodaj MODYFIKATORY (dodatkowe efekty)
         Każdy modyfikator zwiększa trudność o +1🟣 (lub więcej)
         (większy zasięg, więcej celów, dodatkowe właściwości itd.)
              ↓
KROK 4: Zbuduj PULĘ KOŚCI
         Wyższa(Cecha, Umiejętność) = 🟢 zdolności
         Niższa wartość → ulepsz tyle 🟢 do 🟡 biegłości
         + 🔵 za sprzyjające okoliczności
         + ⚫ za niesprzyjające warunki
              ↓
KROK 5: RZUĆ KOŚCI i oblicz wynik
         ✦ vs ✧ → Sukces/Porażka (zaklęcie działa lub nie)
         ⚡ vs ⚠ → Dodatkowe efekty lub komplikacje
         🏆 / 💀 → Wyjątkowe wydarzenia
              ↓
KROK 6: OPISZ EFEKT narracyjnie
         Co dokładnie się dzieje w fikcji?
```

### Ważne zasady ogólne

| Zasada | Opis |
|---|---|
| **Akcja** | Rzucanie zaklęcia to **Akcja** (jedna na turę) |
| **Cechy obrażeń/leczenia** | Bazowe obrażenia/leczenie = wartość **cechy powiązanej** z umiejętnością magiczną |
| **Sukcesy dodają moc** | Każdy netto ✦ dodaje +1 do obrażeń/leczenia (analogicznie do broni) |
| **Implementy** | Większość tradycji wymaga narzędzia magicznego (kostur, różdżka, symbol święty) |
| **Zmęczenie** | Nadmierne czarowanie może powodować **zmęczenie** (zwłaszcza z ⚠) |
| **Brak „slotów"** | Nie ma limitu zaklęć na dzień — możesz czarować, dopóki dajesz radę |
| **Prowizacja** | Gracz i MG wspólnie decydują, jak zaklęcie wygląda narracyjnie |

### Cecha magiczna a obrażenia/leczenie

| Tradycja | Cecha | Bazowe obrażenia Ataku / Bazowe leczenie |
|---|---|---|
| Magika (Arcana) | Intelekt | Obrażenia/leczenie = wartość Intelektu |
| Boska (Divine) | Siła woli | Obrażenia/leczenie = wartość Siły woli |
| Pierwotna (Primal) | Spryt | Obrażenia/leczenie = wartość Sprytu |

> Np. runista z Intelektem 4 rzucający Atak zadaje bazowo **4 obrażenia + netto sukcesy**.

---

## 3. Akcje magiczne — pełna lista

### 3.1 Atak (Attack)

> *Cisnąć pociskiem energii, ognistą kulą, promieniem światła, cierniami — zranić wroga magią.*

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Łatwa (1🟣) |
| **Bazowy zasięg** | Bliski (Short) |
| **Bazowe cele** | 1 cel |
| **Bazowe obrażenia** | Cecha magiczna + netto ✦ |
| **Czas trwania** | Natychmiastowy |
| **Dostępność** | Arcana ✅ · Divine ✅ · Primal ✅ |

#### Modyfikatory ataku

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Zwiększ zasięg do Średniego** | +1🟣 | Trafisz cel dalej |
| **Zwiększ zasięg do Dalekiego** | +2🟣 (od bazy) | Trafisz cel dużo dalej |
| **Zwiększ zasięg do Ekstremalnego** | +3🟣 (od bazy) | Na horyzoncie |
| **Dodatkowy cel** | +1🟣 za każdy cel | Każdy dodatkowy cel w zasięgu |
| **Eksplozja (Blast)** | +1🟣 | Wszyscy w **zwarciu** z celem otrzymują obrażenia = cecha magiczna |
| **Ogień (Burn)** | +1🟣 | Cel otrzymuje właściwość **Burn 2** (2 obrażenia na początku swojej następnej tury) |
| **Oplątanie (Ensnare)** | +1🟣 | Cel otrzymuje **Ensnare 2** (musi zdać test Atletyki/Koordynacji o trudności 2🟣 lub jest unieruchomiony) |
| **Przebicie (Pierce)** | +1🟣 | Zaklęcie ignoruje 2 punkty pochłaniania celu |
| **Ogłuszenie (Stagger)** | +1🟣 | Cel traci swoją następną akcję (nie manewr) |
| **Powalenie (Knockdown)** | +1🟣 | Cel zostaje powalony na ziemię |
| **Podwójne obrażenia (zwiększona moc)** | +1🟣 | Dodaj ponownie cechę magiczną do obrażeń (efektywnie ×2 bazy) |

#### Smak narracyjny ataku wg tradycji

| Tradycja | Przykładowy opis |
|---|---|
| Magika | Runiczny glyf eksploduje pod stopami wroga; lodowy pocisk z wygrawerowanymi runami |
| Boska | Promień oślepiającego boskiego światła; kara Kellosa spada na bezbożnika |
| Pierwotna | Kolce skalne wyrywają się z ziemi; piorun uderza z bezchmurnego nieba |

---

### 3.2 Wzmocnienie (Augment)

> *Wzmocnić sojusznika magiczną mocą — uczynić go szybszym, silniejszym, mądrzejszym.*

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Średnia (2🟣) |
| **Bazowy zasięg** | Bliski (Short) |
| **Bazowe cele** | 1 cel (może być caster) |
| **Bazowy efekt** | +1 do jednej cechy celu |
| **Czas trwania** | Do końca **następnej tury** rzucającego (~1 runda) |
| **Dostępność** | Arcana ✅ · Divine ✅ · Primal ✅ |

#### Modyfikatory wzmocnienia

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Dodatkowy cel** | +1🟣 za cel | Wzmocnij więcej osób |
| **Zasięg: Średni** | +1🟣 | |
| **Dodatkowy bonus +1** | +1🟣 za każdy +1 | Cecha rośnie o więcej (maks. +3) |
| **Dodatkowa cecha** | +1🟣 za cechę | Wzmocnij więcej niż jedną cechę |
| **Czas trwania: +1 runda** | +1🟣 | Trwa dłużej |
| **Czas trwania: do końca spotkania** | +2🟣 (od bazy) | Trwa do końca walki/sceny |
| **Wzmocnienie umiejętności** | +1🟣 | Zamiast cechy, dodaj rangę umiejętności |

#### Ważne zasady

- Cecha **nie może przekroczyć 7** dzięki wzmocnieniu
- Wzmocnienie wpływa na wartości pochodne (próg ran z Krzepy, pochłanianie z Krzepy itd.)
- Kumulowanie wzmocnień: **nie kumulują się** — nowe zaklęcie zastępuje stare na tej samej cesze

#### Przykłady narracyjne

| Tradycja | Opis |
|---|---|
| Magika | Runiczne glify obiegają ramiona wojownika, wzmacniając jego mięśnie |
| Boska | Złote światło przenika ciało sojusznika, wypełniając go boską siłą |
| Pierwotna | Duch niedźwiedzia wchodzi w ciało wojownika, dając mu niedźwiedzią krzepę |

---

### 3.3 Bariera (Barrier)

> *Stworzyć magiczną osłonę chroniącą przed atakami.*

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Łatwa (1🟣) |
| **Bazowy zasięg** | Bliski (Short) |
| **Bazowe cele** | 1 cel (może być caster) |
| **Bazowy efekt** | +1 obrona wręcz **i** +1 obrona dystansowa |
| **Czas trwania** | Do końca następnej tury rzucającego |
| **Dostępność** | Arcana ✅ · Divine ✅ · Primal ✅ |

> **Przypomnienie:** Każdy punkt obrony = +1⚫ dodana do puli atakującego.

#### Modyfikatory bariery

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Dodatkowy cel** | +1🟣 za cel | Osłoń więcej osób |
| **Zasięg: Średni** | +1🟣 | |
| **Dodatkowy +1 obrony** | +1🟣 za +1 | Grubsza osłona (maks. obrona 4) |
| **Czas trwania: +1 runda** | +1🟣 | |
| **Czas trwania: do końca spotkania** | +2🟣 (od bazy) | Trwa do końca walki/sceny |
| **Pochłanianie zamiast obrony** | +1🟣 | Zamiast obrony, daj +1 pochłaniania (Soak) |
| **Dodatkowe pochłanianie +1** | +1🟣 za +1 | Większe pochłanianie |
| **Odbijanie (Reflect)** | +1🟣 | Przy Rozpaczy 💀 atakującego, atak odbija się na niego |

#### Różnica: obrona vs pochłanianie

| Mechanizm | Efekt |
|---|---|
| **Obrona +1** | Dodaje **⚫** do puli atakującego — atakujący ma szansę pudłować/mieć ⚠ |
| **Pochłanianie +1** | Zmniejsza **obrażenia po trafieniu** — atak trafia, ale boli mniej |

> Obrona jest lepsza przeciw wielu słabym atakom, pochłanianie przeciw pojedynczym mocnym.

#### Przykłady narracyjne

| Tradycja | Opis |
|---|---|
| Magika | Półprzezroczysta tarcza z runicznych symboli wiruje wokół celu |
| Boska | Złota aureola otacza chronionego, odchylając ciosy |
| Pierwotna | Kora drzewna wyrasta na skórze chronionego, lub wicher odpycha strzały |

---

### 3.4 Przywołanie (Conjure)

> *Stworzyć przedmiot z niczego lub przywołać istotę, by walczyła u twego boku.*

#### Wariant A: Przywołanie przedmiotu

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Łatwa (1🟣) |
| **Bazowy efekt** | Stwórz prosty, niemagiczny przedmiot (lina, pochodnia, narzędzie) |
| **Czas trwania** | Do końca spotkania (potem znika) |
| **Dostępność** | Arcana ✅ · Divine ✅ · Primal ✅ |

#### Wariant B: Przywołanie istoty

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Trudna (3🟣) |
| **Bazowy efekt** | Przywołaj 1 istotę typu **poplecznik** (Minion), sylwetka 0–1 |
| **Czas trwania** | Do końca spotkania |
| **Dostępność** | Arcana ✅ · Divine ✅ · Primal ✅ |

#### Modyfikatory przywołania

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Złożony przedmiot** (broń, pancerz) | +1🟣 | Przedmiot jest bardziej skomplikowany |
| **Dodatkowy przedmiot** | +1🟣 za sztukę | Więcej przedmiotów |
| **Istota → Rywal** (zamiast Poplecznika) | +2🟣 | Znacznie potężniejsza istota |
| **Istota → Nemezis** | +4🟣 | Wyjątkowo potężna istota (heroiczna trudność!) |
| **Dodatkowa istota** | +1🟣 za istotę | Więcej przywołanych istot |
| **Większa sylwetka (+1)** | +1🟣 za +1 | Większa istota (koń, niedźwiedź, żywiołak) |
| **Trwałość: permanentna** | +2🟣 | Przedmiot/istota nie znika (bardzo trudne!) |
| **Bojowa istota** (lepsza broń/pancerz) | +1🟣 | Istota jest lepiej uzbrojona |
| **Zasięg: Średni** | +1🟣 | Istota pojawia się dalej |

#### Przywołane istoty — zasady

- Istota **działa w turze przywołującego** (potrzebuje Manewru rzucającego, by działać, lub działa samodzielnie — MG decyduje)
- Istota ma **własne statystyki** ustalone przez MG na podstawie trudności zaklęcia
- Istota **znika** gdy czas trwania minie, lub gdy zostanie pokonana
- Przywołujący może **wydać Manewr**, by dać istotom polecenie

#### Przykłady narracyjne

| Tradycja | Przedmiot | Istota |
|---|---|---|
| Magika | Runiczny miecz wykuty z czystej energii | Golem z kamieni powiązanych runami |
| Boska | Złoty kielich z uzdrawiającą wodą | Anielski posłaniec ze świetlistymi skrzydłami |
| Pierwotna | Kolczasty bicz z cierniowej łozy | Wilk duchowy, żywiołak ziemi |

---

### 3.5 Klątwa (Curse)

> *Osłabić wroga, spowolnić go, utrudnić mu działanie.*

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Średnia (2🟣) |
| **Bazowy zasięg** | Bliski (Short) |
| **Bazowe cele** | 1 cel |
| **Bazowy efekt** | **Ulepsz trudność** następnego testu celu raz (🟣→🔴) |
| **Czas trwania** | Do końca następnej tury rzucającego |
| **Dostępność** | Arcana ✅ · Divine ✅ · Primal ✅ |

> **Uwaga:** Klątwa nie zadaje obrażeń — utrudnia życie. To jest zaklęcie **kontroli i debuffu**.

#### Modyfikatory klątwy

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Dodatkowy cel** | +1🟣 za cel | Przeklnij więcej wrogów |
| **Zasięg: Średni** | +1🟣 | |
| **Zasięg: Daleki** | +2🟣 (od bazy) | |
| **Dodatkowe ulepszenie trudności** | +1🟣 za ulepszenie | Więcej 🟣→🔴 w testach celu |
| **Czas trwania: +1 runda** | +1🟣 | Klątwa działa dłużej |
| **Czas trwania: do końca spotkania** | +2🟣 (od bazy) | |
| **Obniżenie cechy o 1** | +1🟣 za -1 | Zmniejsz cechę celu (np. Krzepa -1) |
| **Unieruchomienie (Immobilize)** | +1🟣 | Cel nie może się przemieszczać |
| **Oślepienie** | +2🟣 | Cel dodaje ⚫⚫ do testów opartych na wzroku |
| **Strach** | +1🟣 | Cel dodaje ⚫ do testów walki (przerażony) |

#### Klątwa a test przeciwstawny

Klątwa **nie jest testem przeciwstawnym** — cel nie rzuca w obronie. Trudność wynika z budowy zaklęcia. Jeśli MG uzna, że cel aktywnie się opiera (silna wola, magiczna ochrona), może dodać ⚫ lub ulepszyć trudność zaklęcia.

Wyjątek: Jeśli cel ma aktywną **Barierę** lub **Rozproszenie**, te efekty mogą przeciwdziałać.

#### Przykłady narracyjne

| Tradycja | Opis |
|---|---|
| Magika | Ciemne runy pojawiają się na ciele wroga, zakłócając jego ruchy |
| Boska | Boski sąd spada na grzesznika — ciężar winy spowalnia go |
| Pierwotna | Ciernie wyrastają wokół stóp wroga; mgła zaciemnia mu wzrok |

---

### 3.6 Rozproszenie (Dispel)

> *Rozwiać cudze zaklęcie, usunąć magiczny efekt, przerwać koncentrację.*

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Średnia (2🟣) |
| **Bazowy zasięg** | Bliski (Short) |
| **Bazowy efekt** | Usuń **1 trwający efekt magiczny** na jednym celu/obszarze |
| **Czas trwania** | Natychmiastowy |
| **Dostępność** | Arcana ✅ · Divine ✅ · Primal ✅ |

#### Modyfikatory rozproszenia

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Zasięg: Średni** | +1🟣 | |
| **Zasięg: Daleki** | +2🟣 (od bazy) | |
| **Dodatkowy efekt do usunięcia** | +1🟣 za efekt | Usuń więcej zaklęć naraz |
| **Kontratak magiczny** | +1🟣 | Po udanym rozproszeniu, cel otrzymuje zmęczenie = twoja cecha magiczna |

#### Zasady rozproszenia

- Jeśli rozpraszasz zaklęcie **konkretnego rzucającego** (znanego), MG może wymagać **testu przeciwstawnego** — twoja umiejętność magiczna vs umiejętność magiczna oryginalnego rzucającego
- Jeśli rozpraszasz zaklęcie nieznanego źródła (magiczna pułapka, starożytna klątwa), MG ustala trudność na podstawie mocy zaklęcia
- Rozproszenie **nie wpływa** na magiczne przedmioty trwale zaczarowane (tylko na aktywne, podtrzymywane efekty)

#### Przykłady narracyjne

| Tradycja | Opis |
|---|---|
| Magika | Rysujesz kontrrruny, które pochłaniają wrogą magię jak gąbka |
| Boska | Boskie światło wypala mroczne zaklęcie z ciała sojusznika |
| Pierwotna | Naturalny porządek zostaje przywrócony — nienaturalna magia zwiędnie jak chwast |

---

### 3.7 Leczenie (Heal)

> *Zaleczyć rany, usunąć zmęczenie, uleczyć obrażenia krytyczne.*

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Łatwa (1🟣) |
| **Bazowy zasięg** | Zwarcie (Engaged) — musisz dotykać celu |
| **Bazowe cele** | 1 cel (**nie możesz leczyć siebie!**) |
| **Bazowy efekt** | Cel leczy rany = cecha magiczna + netto ✦ |
| **Czas trwania** | Natychmiastowy |
| **Dostępność** | Arcana ❌ · Divine ✅ · Primal ✅ |

> ⚠ **Magika (Arcana) NIE MA dostępu do leczenia!** Runiści muszą polegać na medycynie lub sojusznikach.

#### Modyfikatory leczenia

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Zasięg: Bliski** | +1🟣 | Lecz na odległość |
| **Zasięg: Średni** | +2🟣 (od bazy) | |
| **Dodatkowy cel** | +1🟣 za cel | Lecz więcej osób |
| **Leczenie zmęczenia** | +1🟣 | Zamiast ran (lub oprócz), lecz zmęczenie = cecha + ✦ |
| **Leczenie obrażenia krytycznego** | specjalna | Patrz tabela poniżej |
| **Leczenie siebie** | +1🟣 | Normalnie nie możesz — ten modyfikator na to pozwala |

#### Leczenie obrażeń krytycznych

Zamiast leczyć rany, możesz próbować wyleczyć obrażenie krytyczne. Trudność zależy od dotkliwości:

| Dotkliwość obrażenia | Trudność leczenia magicznego |
|---|---|
| Łagodne (01–25) | Łatwa (1🟣) |
| Średnie (26–50) | Średnia (2🟣) |
| Poważne (51–75) | Trudna (3🟣) |
| Ciężkie (76–100) | Przytłaczająca (4🟣) |
| Wyniszczające (101–120) | Heroiczna (5🟣) |
| Masakrujące/Śmierć (121+) | Zazwyczaj niemożliwe bez wyjątkowych okoliczności |

> Leczenie krytycznego to **osobne użycie** akcji magicznej — nie łączy się z normalnym leczeniem ran w jednym rzucie (chyba że MG postanowi inaczej).

#### Przykłady narracyjne

| Tradycja | Opis |
|---|---|
| Boska | Ręce kapłana promieniują ciepłym, złotym światłem; rany zasklepiają się pod dotykiem |
| Pierwotna | Zielona energia natury przepływa przez ziemię do ciała rannego; liście i mech oplatają ranę |

---

### 3.8 Transformacja (Transform)

> *Zmienić swoją lub cudzą formę fizyczną — stać się zwierzęciem, urosnąć, wyhodować skrzydła.*

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | Trudna (3🟣) |
| **Bazowy zasięg** | Sam rzucający (Self) |
| **Bazowe cele** | Sam rzucający |
| **Bazowy efekt** | Zmiana **kosmetyczna** — wygląd, głos, drobne cechy fizyczne |
| **Czas trwania** | Do końca następnej tury rzucającego |
| **Dostępność** | Arcana ✅ · Divine ❌ · Primal ✅ |

> ⚠ **Tradycja boska NIE MA dostępu do transformacji!** Bogowie nie zmieniają formy ciała.

> **Uwaga:** Bazowa transformacja jest już Trudna (3🟣)! To potężna i wymagająca magia. Dopisanie modyfikatorów szybko podnosi trudność do Przytłaczającej lub Heroicznej.

#### Modyfikatory transformacji

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Naturalna broń** (pazury, kły) | +1🟣 | Zyskujesz broń wręcz (obrażenia: Krzepa +1, Kryt 4) |
| **Lepsza naturalna broń** | +1🟣 za poziom | Większe obrażenia, niższy Kryt |
| **Zmiana sylwetki (+1 lub -1)** | +1🟣 za zmianę | Możesz urosnąć lub skurczyć się |
| **Nowy tryb ruchu (lot)** | +1🟣 | Zyskujesz zdolność latania |
| **Nowy tryb ruchu (pływanie)** | +1🟣 | Zyskujesz zdolność oddychania pod wodą i pływania |
| **Pancerz naturalny (+1 pochłanianie)** | +1🟣 za +1 | Gruba skóra, łuski, chityna |
| **Modyfikacja cechy (+1 Krzepa)** | +1🟣 za +1 | W nowej formie masz wyższą cechę |
| **Cel: inna osoba** (zamiast self) | +1🟣 | Możesz transformować kogoś w zwarciu |
| **Dodatkowy cel** | +1🟣 za cel | |
| **Czas trwania: +1 runda** | +1🟣 | |
| **Czas trwania: do końca spotkania** | +2🟣 (od bazy) | |
| **Pełna zmianokształtność** | +2🟣 | Zmień się w konkretne zwierzę z pełnymi statystykami |

#### Tabela kosztów typowych transformacji

| Chcę się zamienić w... | Przybliżona łączna trudność | Modyfikatory |
|---|---|---|
| Innego człowieka (kosmetycznie) | 3🟣 (baza) | Tylko baza |
| Wilka (z kłami, szybkiego) | 5🟣 | +naturalna broń, +tryb ruchu (szybki bieg) |
| Niedźwiedzia (dużego, silnego) | 6🟣 | +naturalna broń, +sylwetka, +Krzepa |
| Ptaka (latającego) | 5🟣 | +lot, -sylwetka |
| Smoka (latającego, dużego, z bronią) | 8🟣+ | Praktycznie niemożliwe bez talentów/triumfów |

#### Przykłady narracyjne

| Tradycja | Opis |
|---|---|
| Magika | Runy wypalają się na skórze, ciało przeistacza się geometrycznie; transmutacja materii |
| Pierwotna | Futro wyrasta na ciele, kości trzeszczą i zmieniają kształt; duch wilka prowadzi przemianę |

---

### 3.9 Użyteczność (Utility)

> *Wszystko inne — światło, telekineza, wykrywanie magii, komunikacja, niewidzialność...*

Użyteczność to **kategoria otwarta** — obejmuje wszystkie efekty magiczne, które nie pasują do pozostałych ośmiu akcji.

| Parametr | Wartość |
|---|---|
| **Bazowa trudność** | **Zależy od efektu** (od Prostej do Trudnej) |
| **Bazowy zasięg** | Zależy od efektu |
| **Bazowe cele** | Zależy od efektu |
| **Dostępność** | Arcana ✅ · Divine ✅ · Primal ✅ |

#### Tabela typowych efektów użyteczności

| Efekt | Trudność | Zasięg | Opis |
|---|---|---|---|
| **Światło** | Prosta (—) | Bliski | Stwórz magiczne źródło światła (pochodnia) |
| **Podgrzanie/Ochłodzenie** | Prosta (—) | Zwarcie | Podgrzej jedzenie, ochłodź napój |
| **Drobna telekineza** | Łatwa (1🟣) | Bliski | Przesuń mały przedmiot (do 1 kg) |
| **Wiadomość telepatyczna** | Łatwa (1🟣) | Średni | Wyślij krótką myśl do jednej osoby |
| **Wykrycie magii** | Łatwa (1🟣) | Bliski | Wyczuj obecność magii w okolicy |
| **Średnia telekineza** | Średnia (2🟣) | Bliski | Przesuń średni przedmiot (do 20 kg), zamknij drzwi |
| **Oddychanie pod wodą** | Średnia (2🟣) | Zwarcie | Cel może oddychać pod wodą do końca spotkania |
| **Ciemność** | Średnia (2🟣) | Bliski | Stwórz strefę ciemności w jednym paśmie |
| **Widzenie w ciemności** | Średnia (2🟣) | Zwarcie | Cel widzi w ciemnościach |
| **Iluzja (mała)** | Średnia (2🟣) | Bliski | Stwórz prostą iluzję wizualną (obraz, nie dźwięk) |
| **Niewidzialność** | Trudna (3🟣) | Zwarcie | Cel staje się niewidzialny (dodaje ⚫⚫⚫ lub więcej do prób wykrycia) |
| **Lot** | Trudna (3🟣) | Zwarcie | Cel może latać do końca spotkania |
| **Telekineza ciężka** | Trudna (3🟣) | Średni | Przesuń ciężki obiekt (ponad 100 kg) |
| **Iluzja (duża, złożona)** | Trudna (3🟣) | Bliski | Kompletna iluzja z dźwiękiem, zapachem |
| **Ściana siły** | Trudna (3🟣) | Bliski | Fizyczna bariera blokująca przejście |

#### Modyfikatory użyteczności (ogólne)

| Modyfikator | Dodatkowa trudność | Efekt |
|---|---|---|
| **Zwiększ zasięg** | +1🟣 za pasmo | |
| **Dodatkowy cel** | +1🟣 za cel | |
| **Zwiększ skalę efektu** | +1🟣 | Większe światło, cięższy przedmiot, etc. |
| **Wydłuż czas trwania** | +1🟣 za rundę / +2🟣 do końca spotkania | |

> **Kluczowa zasada:** Efekty Użyteczności są **negocjowane między graczem a MG**. Gracz mówi „chcę zrobić X", MG ustala trudność. Nie ma zamkniętej listy — kreatywność jest mile widziana!

---

## 4. Wydawanie symboli przy zaklęciach

### Przewagi ⚡ i Triumfy 🏆 (gracz wydaje)

| Koszt | Efekt | Dotyczy |
|---|---|---|
| ⚡ | Odzyskaj 1 zmęczenie | Wszystkie zaklęcia |
| ⚡ | Zaklęcie wygląda szczególnie spektakularnie (efekt narracyjny) | Wszystkie |
| ⚡ | Dodaj 🔵 do następnego testu sojusznika (powiązanego) | Wszystkie |
| ⚡⚡ | Zaklęcie trwa **1 dodatkową rundę** (bez zwiększania trudności) | Wzmocnienie, Bariera, Klątwa |
| ⚡⚡ | Cel otrzymuje **1 dodatkowe zmęczenie** | Atak, Klątwa |
| ⚡⚡ | Cel zostaje **powalony** na ziemię | Atak |
| ⚡⚡ | Dodaj ⚫ do następnego testu konkretnego wroga | Atak, Klątwa |
| ⚡⚡⚡ | **Ulepsz** następny test sojusznika (🟢→🟡) | Wszystkie |
| ⚡⚡⚡ | Cel zostaje **odepchnięty** o jedno pasmo zasięgu | Atak |
| ⚡ × Kryt | Zadaj **obrażenie krytyczne** (przy udanym Ataku) | Atak |
| 🏆 | Zadaj **obrażenie krytyczne** (przy udanym Ataku) | Atak |
| 🏆 | Zaklęcie trwa **do końca spotkania** (bez dodatkowej trudności) | Wzmocnienie, Bariera, Klątwa |
| 🏆 | **Natychmiast rzuć kolejne zaklęcie** jako wolną czynność | Wszystkie (MG musi się zgodzić) |
| 🏆 | Znaczący pozytywny efekt narracyjny | Wszystkie |
| 🏆 | Odkryj ważną informację o magicznym efekcie/przedmiocie | Rozproszenie, Użyteczność |

### Zagrożenia ⚠ i Rozpacz 💀 (MG wydaje)

| Koszt | Efekt | Dotyczy |
|---|---|---|
| ⚠ | Rzucający otrzymuje **1 zmęczenie** (wysiłek magiczny) | Wszystkie |
| ⚠ | Zaklęcie wywołuje drobny **efekt uboczny** (drżenie ziemi, błysk światła zdradzający pozycję) | Wszystkie |
| ⚠⚠ | Rzucający otrzymuje **2 zmęczenie** | Wszystkie |
| ⚠⚠ | Zaklęcie trafia **mniej celnie** — cel zostaje trafiony, ale w nie do końca właściwym miejscu | Atak |
| ⚠⚠ | Magiczna **emisja** przyciąga uwagę — wrogowie wiedzą, skąd czarujesz | Wszystkie |
| ⚠⚠⚠ | Zaklęcie **osłabia implementy** — +⚫ do następnego zaklęcia | Wszystkie |
| ⚠⚠⚠ | **Ulepsz trudność** następnego testu magicznego rzucającego (🟣→🔴) | Wszystkie |

### 💀 Rozpacz przy zaklęciach — SPECJALNE KONSEKWENCJE

Rozpacz przy magii jest **znacznie poważniejsza** niż przy zwykłych testach. Magia jest niebezpieczna!

| Koszt | Efekt |
|---|---|
| 💀 | **Implementy uszkodzone** — kostur pęka, różdżka traci moc do naprawy |
| 💀 | **Zaklęcie trafia nie ten cel** — sojusznik zamiast wroga (Atak), wróg zamiast sojusznika (Leczenie/Wzmocnienie) |
| 💀 | **Magiczna eksplozja** — rzucający i wszyscy w zwarciu otrzymują obrażenia = cecha magiczna |
| 💀 | **Przyciągnięcie uwagi istot z innego planu** — coś mrocznego zauważyło magiczny rozbłysk (narracyjne konsekwencje) |
| 💀 | **Utrata kontroli** — zaklęcie działa, ale w zupełnie nieoczekiwany sposób (Bariera więzi sojuszników, Przywołanie sprowadza wrogą istotę) |
| 💀 | **Magiczna kontuzja** — rzucający otrzymuje **obrażenie krytyczne** |

> **W Terrinoth:** Rozpacz przy zaklęciach często przyciąga uwagę **Ynfernaelu** (demonicznego planu) lub **Mroku** — MG powinien to wykorzystywać narracyjnie.

---

## 5. Narzędzia magiczne — implementy

### Co to jest implement?

Implement (narzędzie magiczne) to przedmiot potrzebny do kanalizowania magii. W Terrinoth większość tradycji wymaga implementu do rzucania zaklęć.

### Zasady implementów

| Zasada | Opis |
|---|---|
| **Wymagany?** | MG może wymagać implementu. Bez niego: +⚫⚫ do testów magicznych (lub brak możliwości) |
| **Jedna ręka** | Implement zajmuje jedną rękę (wyjątek: tatuaż, amulet — zależy od MG) |
| **Broń + implement** | Kostur może pełnić obie funkcje — jest bronią wręcz I implementem |
| **Uszkodzenie** | 💀 może uszkodzić implement — wymaga naprawy |

### Implementy w Terrinoth

#### Magika (Arcana)

| Implement | Opis | Specjalne |
|---|---|---|
| **Kostur runiczny** | Drewniany lub metalowy kostur z wyrytymi runami | Broń wręcz (Krzepa+3, Kryt 4, Obronny 1) + implement |
| **Różdżka runiczna** | Krótka pałeczka z runicznym rdzeniem | Lekka, jedna ręka |
| **Księga runów** | Potężny grimuarze z zapisanymi formułami | Może dawać 🔵 do określonych zaklęć |
| **Runiczny medalion** | Amulet z wyrytą runą | Nie zajmuje ręki, ale słabszy |

#### Tradycja boska (Divine)

| Implement | Opis | Specjalne |
|---|---|---|
| **Symbol święty** | Medalion, krzyż, spirala boga | Nie zajmuje ręki (noszony na szyi) |
| **Kadzidło / relikwiarz** | Naczynie ze świętymi dymami | Wymaga przygotowania |
| **Kostur kapłański** | Ozdobny kostur z symbolem boga | Broń wręcz + implement |
| **Święta księga** | Zbiór modlitw i rytuałów | Może dawać 🔵 do leczenia |

#### Tradycja pierwotna (Primal)

| Implement | Opis | Specjalne |
|---|---|---|
| **Totem** | Rzeźbiona figurka ducha natury | Jedna ręka |
| **Szamański kostur** | Ozdobiony piórami, kośćmi, kryształami | Broń wręcz + implement |
| **Krąg naturalny** | Krąg z kamieni/grzybów — do rytuałów | Stacjonarny, daje 🔵🔵 do długich zaklęć |
| **Żywy implement** | Gałąź, która wciąż rośnie; żywy pnącze | Odradza się po uszkodzeniu |

---

## 6. Talenty magiczne

Poniżej najważniejsze talenty wspierające magię w Terrinoth. Nie jest to pełna lista — jedynie kluczowe pozycje.

### Talenty ogólne (wszystkie tradycje)

| Talent | Ranga | Typ | Efekt |
|---|---|---|---|
| **Zaangażowany** (Concentration) | 1 | Pasywny | Wzmocnienie/Bariera/Klątwa: przedłuż czas trwania o 1 rundę za darmo (bez +🟣) |
| **Kreator** (Creative Caster) | 2 | Pasywny | Raz na sesję: dodaj 1 modyfikator do zaklęcia bez zwiększania trudności |
| **Kanał mocy** (Channel) | 2 | Aktywny (Manewr) | Wydaj Manewr: dodaj obrażenia/leczenie = połowa cechy magicznej do następnego zaklęcia |
| **Szybkie czary** (Quick Cast) | 3 | Aktywny (Story Point) | Wydaj 1 ☀: rzuć proste zaklęcie jako Manewr zamiast Akcji (max trudność Łatwa/1🟣) |
| **Naturalny czarodziej** (Natural Caster) | 3 | Pasywny | Raz na sesję: przerzuć test magiczny |
| **Mistrz żywiołu** (Signature Spell) | 2 | Pasywny | Wybierz jedno ulubione zaklęcie: zmniejsz trudność o 1🟣 (min. 1🟣) |
| **Potężna magia** (Empowered) | 3 | Pasywny | Dodaj +1 obrażeń/leczenia do wszystkich zaklęć |
| **Żelazna wola** | 2 | Pasywny | Zmęczenie z zaklęć zmniejszone o 1 (min. 0) |

### Talenty tradycji Magiki (Arcana)

| Talent | Ranga | Efekt |
|---|---|---|
| **Runiczna ekspertyza** | 2 | Dodaj 🔵 do zaklęć Arcana, gdy używasz implementu runicznego |
| **Wiedza tajemna** | 1 | Dodaj 🔵 do testów identyfikacji magii i magicznych przedmiotów |
| **Runiczne wiązanie** | 3 | Możesz „zapisać" zaklęcie w runie i aktywować je później jako Manewr |
| **Transmutacja** | 3 | Transformacja na sobie: zmniejsz trudność o 1🟣 |

### Talenty tradycji boskiej (Divine)

| Talent | Ranga | Efekt |
|---|---|---|
| **Wiara uzdrawia** | 2 | Leczenie: dodaj 🔵; leczone zmęczenie dodatkowo |
| **Boski gniew** | 2 | Atak magiczny vs Nieumarli/Demony: +2 obrażenia |
| **Błogosławieństwo** | 2 | Wzmocnienie: koszt obniżony o 1🟣 |
| **Orędownik** | 3 | Raz na spotkanie: automatycznie zdaj test magii boskiej z 1✦ (bez rzutu) |

### Talenty tradycji pierwotnej (Primal)

| Talent | Ranga | Efekt |
|---|---|---|
| **Mowa natury** | 1 | Komunikuj się ze zwierzętami i roślinami (prosta wymiana intencji) |
| **Zmiennokształtność** | 3 | Transformacja w zwierzę: zmniejsz trudność o 1🟣, czas trwania automatycznie do końca spotkania |
| **Duchy przodków** | 2 | Przywołanie: przywołane duchy natury mają +1 do cech |
| **Łączność z ziemią** | 2 | Na naturalnym terenie (las, góry, rzeka): dodaj 🔵 do wszystkich zaklęć Primal |

> **Uwaga:** Dokładne nazwy i efekty mogą się różnić w zależności od wersji/eraty. Powyższe reprezentują ducha systemu.

---

## 7. Mroczna magia — Ynfernael

### Czym jest Ynfernael?

Ynfernael to **demoniczny plan istnienia** w świecie Terrinoth. Jest źródłem mrocznej, zakazanej magii. Demony z Ynfernaelu kuszą magów obietnicami potęgi, ale za straszliwą cenę.

### Mechanika mrocznej magii

#### Dostęp

- Mroczna magia to **opcjonalna warstwa** — MG decyduje, czy gracze mogą z niej korzystać
- Zazwyczaj wymaga specjalnych talentów lub **paktu z demonem**
- Może być dostępna przez dowolną tradycję (runista badający zakazane runy, kapłan odwracający się od bogów, szaman wchodzący w pakt z duchami ciemności)

#### Korzyści

| Korzyść | Mechanika |
|---|---|
| **Większa moc** | Dodaj automatycznie ✦ lub ⚡ do zaklęcia |
| **Łatwiejsze zaklęcia** | Zmniejsz trudność zaklęcia o 1🟣 (min. 1🟣) |
| **Zakazane efekty** | Dostęp do efektów niedostępnych normalnie (natychmiastowa śmierć, kontrola umysłu, nekromancja) |

#### Cena — Korupcja

| Efekt | Mechanika |
|---|---|
| **Zmęczenie** | Każde użycie mrocznej magii = **dodatkowe zmęczenie** (zazwyczaj 2+) |
| **Korupcja narracyjna** | Ciało i dusza maga ulegają zmianie — MG opisuje fizyczne i psychiczne skutki |
| **Zaostrzone Rozpaczy** | 💀 przy mrocznej magii ma **podwójnie straszne skutki** |
| **Uzależnienie** | MG może wymagać testów Opanowania (Discipline), by nie sięgnąć po mroczną magię w trudnej sytuacji |

#### Tabela korupcji (opcjonalna reguła)

MG może prowadzić **ścieżkę korupcji** — każde użycie mrocznej magii dodaje punkt korupcji:

| Punkty korupcji | Efekt |
|---|---|
| 1–3 | **Kosmetyczne**: Dziwne sny, oczy zmieniają kolor, cienie zachowują się nienaturalnie |
| 4–6 | **Drobne**: +⚫ do testów społecznych (ludzie czują, że coś jest nie tak), zwierzęta unikają postaci |
| 7–9 | **Poważne**: Siła woli spada o 1, ataki mrocznej magii przyciągają demony, NPC reagują strachem |
| 10–12 | **Krytyczne**: Cechy spadają, fizyczne mutacje, demony aktywnie polują na maga |
| 13+ | **Utrata postaci**: Postać staje się sługą Ynfernaelu — przechodzi pod kontrolę MG |

### Nekromancja

Nekromancja to specyficzna gałąź mrocznej magii:

| Zaklęcie nekromanckie | Bazowa akcja | Dodatkowa trudność | Efekt |
|---|---|---|---|
| **Wskrzeszenie nieumarłego** | Przywołanie (Conjure) | +2🟣 ponad normę + punkt korupcji | Przywołujesz szkieleta/zombie jako poplecznika |
| **Drenaż życia** | Atak + Leczenie | +2🟣 ponad normę + punkt korupcji | Zadajesz obrażenia wrogowi i leczysz siebie |
| **Rozmowa z umarłymi** | Użyteczność | Trudna (3🟣) + punkt korupcji | Zadajesz pytanie duchowi zmarłego |

---

## 8. Kamienie Runiczne (Runebound Shards)

### Czym są?

Kamienie Runiczne to fragmenty legendarnej **Sfery Niebios** (Orb of the Sky) — potężnego artefaktu, który kiedyś utrzymywał magiczną równowagę Terrinoth. Gdy Sfera została rozbita, jej odłamki rozproszyły się po świecie.

### Rodzaje kamieni

Każdy kamień jest powiązany z jedną z **siedmiu run** symbolizujących fundamentalne aspekty rzeczywistości:

| Runa | Symbol | Aspekt | Tradycja | Efekt magiczny |
|---|---|---|---|---|
| **Ignis** (Ogień) | 🔥 | Zniszczenie, pasja | Arcana / Primal | Dodaje Burn do ataków, +obrażenia |
| **Aqua** (Woda) | 💧 | Leczenie, przepływ | Divine / Primal | Wzmacnia leczenie, dodaje Ensnare |
| **Ventus** (Wiatr) | 🌪 | Ruch, wolność | Arcana / Primal | Wzmacnia telekinezę, lot, szybkość |
| **Terra** (Ziemia) | 🪨 | Obrona, stałość | All | Wzmacnia bariery, pochłanianie |
| **Lux** (Światło) | ☀ | Prawda, czystość | Divine | Wzmacnia boskie zaklęcia, +obrażenia vs nieumarli |
| **Nox** (Ciemność) | 🌑 | Ukrycie, tajemnica | Arcana | Wzmacnia iluzje, niewidzialność, klątwy |
| **Vita** (Życie) | 🌿 | Życie, wzrost | Primal / Divine | Wzmacnia leczenie i przywołanie |

### Mechanika kamieni runicznych

| Użycie | Mechanika |
|---|---|
| **Jako implement** | Kamień może służyć jako implement magiczny |
| **Bonus do zaklęć** | Dodaj 🔵 do zaklęcia powiązanego z aspektem kamienia |
| **Wzmocnienie modyfikatora** | Jeden konkretny modyfikator zaklęcia kosztuje o 1🟣 mniej (min. 0) |
| **Jednorazowa moc** | MG może pozwolić na jednorazowe użycie kamienia jako automatyczny 🏆 — ale kamień traci moc na jakiś czas |
| **Rytualne wykorzystanie** | W dłuższych rytuałach kamienie mogą zapewniać niezwykłe efekty fabularne |

#### Przykłady użycia

```
Kamień Ignis + Atak Arcana:
Normalnie Atak z Burn = 1🟣 (baza) + 1🟣 (Burn) = 2🟣
Z kamieniem Ignis: Burn kosztuje 0🟣 zamiast 1🟣 → trudność = 1🟣

Kamień Terra + Bariera Divine:
Normalnie Bariera z +1 pochłanianiem = 1🟣 (baza) + 1🟣 (pochł.) + 1🟣 (pochł.) = 3🟣
Z kamieniem Terra: jeden z modyfikatorów pochłaniania za darmo → trudność = 2🟣
```

> **Uwaga MG:** Kamienie Runiczne powinny być **rzadkie i cenne** — ich posiadanie to ważny element fabuły, nie standardowe wyposażenie.

---

## 9. Przykłady budowy zaklęć

### Przykład 1: Pocisk runiczny (prosty atak)

```
SYTUACJA: Runista (Intelekt 4, Arcana 3) strzela pociskem energii
          w bandytę na Bliskim zasięgu.

BUDOWA ZAKLĘCIA:
  Akcja: Atak
  Baza: Łatwa (1🟣)
  Modyfikatory: brak (Bliski = bazowy zasięg)
  Trudność: 1🟣

PULA KOŚCI:
  Intelekt 4, Arcana 3 → wyższa 4, niższa 3
  = 1🟢 + 3🟡 vs 1🟣

WYNIK RZUTU: 4✦, 2⚡
  Obrażenia: Intelekt (4) + 4✦ = 8
  Pochłanianie bandyty: 3
  Rany: 8 - 3 = 5 ran
  Przewagi: 2⚡ → gracz powala bandytę na ziemię
```

### Przykład 2: Kula ognia (atak obszarowy)

```
SYTUACJA: Runista chce trafić grupę goblinów na Średnim zasięgu
          ognistą kulą z efektem eksplozji i podpalenia.

BUDOWA ZAKLĘCIA:
  Akcja: Atak
  Baza: Łatwa (1🟣)
  + Zasięg do Średniego: +1🟣
  + Eksplozja (Blast): +1🟣
  + Ogień (Burn 2): +1🟣
  Trudność: 4🟣 (Przytłaczająca!)

PULA KOŚCI:
  Intelekt 4, Arcana 3 → 1🟢 + 3🟡 vs 4🟣

  To trudne zaklęcie! Gracz wydaje punkt fabularny ☀
  → ulepsz 1🟢 do 🟡 → 4🟡 vs 4🟣

  Narracja: „Wyciągam kostur, runy rozpalają się do białości.
  Kreślę w powietrzu symbol Ignis. OGIEŃ!"
```

### Przykład 3: Błogosławieństwo wojownika (wzmocnienie)

```
SYTUACJA: Kapłanka (Siła woli 4, Divine 2) chce wzmocnić Krzepę
          sojusznika o +2, na Bliskim zasięgu, do końca spotkania.

BUDOWA ZAKLĘCIA:
  Akcja: Wzmocnienie (Augment)
  Baza: Średnia (2🟣)
  + Dodatkowy bonus +1 (z +1 na +2): +1🟣
  + Czas trwania do końca spotkania: +2🟣
  Trudność: 5🟣 (Heroiczna!)

UWAGA: To zaklęcie jest BARDZO trudne. Opcje:
  a) Zmniejsz efekt (tylko +1, krótszy czas)
  b) Użyj punktu fabularnego
  c) Miej talenty obniżające trudność

WERSJA SKROMNIEJSZA:
  Baza: 2🟣
  Krzepa +1 (bazowe): 0 (wliczone w bazę)
  Czas trwania bazowy (1 runda): 0
  Trudność: 2🟣 (Średnia) — znacznie łatwiejsze!
```

### Przykład 4: Leczenie ran w walce

```
SYTUACJA: Szamanka (Spryt 3, Primal 2) leczy rannego towarzysza
          w zwarciu (dotyka go).

BUDOWA ZAKLĘCIA:
  Akcja: Leczenie (Heal)
  Baza: Łatwa (1🟣)
  Modyfikatory: brak (zwarcie = bazowy zasięg)
  Trudność: 1🟣

PULA: 1🟢 + 2🟡 vs 1🟣

WYNIK: 2✦, 1⚡
  Leczenie: Spryt (3) + 2✦ = 5 ran wyleczonych
  Przewaga: ⚡ → szamanka odzyskuje 1 zmęczenie z wysiłku
```

### Przykład 5: Przemiana w wilka

```
SYTUACJA: Szamanka chce zamienić się w wilka do końca spotkania.
          Potrzebuje: kły (naturalna broń), szybkość, wytrzymałość.

BUDOWA ZAKLĘCIA:
  Akcja: Transformacja (Transform)
  Baza: Trudna (3🟣)
  + Naturalna broń (kły, Krzepa+2): +1🟣
  + Zwiększona szybkość (ruch jako wolna czynność?): +1🟣
  + Czas trwania: do końca spotkania: +2🟣
  Trudność: 7🟣 — NIEMOŻLIWE bez pomocy!

Z talentem „Zmiennokształtność" (-1🟣 i automatyczny czas trwania):
  Baza: 3🟣 - 1🟣 = 2🟣
  + Naturalna broń: +1🟣
  (czas trwania do końca spotkania za darmo z talentu)
  Trudność: 3🟣 — Trudna, ale wykonalna!

  + Kamień Runiczny Vita (jeden modyfikator za darmo):
  Trudność: 2🟣 — Średnia! Zupełnie realna.
```

### Przykład 6: Rozproszenie wrogiego zaklęcia

```
SYTUACJA: Wróg rzucił Klątwę na sojusznika. Runista chce ją usunąć.

BUDOWA ZAKLĘCIA:
  Akcja: Rozproszenie (Dispel)
  Baza: Średnia (2🟣)
  Sojusznik jest na Bliskim zasięgu (bazowy): 0
  Trudność: 2🟣

  MG decyduje: wróg ma Arcana 3, Intelekt 3.
  → Test PRZECIWSTAWNY zamiast stałej trudności!
  → Trudność = wyższa(3,3) = 3🟣, ulepsz niższą(3) = 3🔴

  Nie! To za dużo. MG łagodzi:
  → Bazowa trudność Dispel (2🟣) + 1🟣 za silną magię wroga = 3🟣

  (MG wybiera podejście, które jest bardziej dramatyczne)
```

---

## 10. Ściągawka magii

### Trudności bazowe — szybka tabela

```
╔═══════════════════════════╦════════════════╦════════╗
║ AKCJA MAGICZNA            ║ BAZA TRUDNOŚĆ  ║ ZASIĘG ║
╠═══════════════════════════╬════════════════╬════════╣
║ Atak (Attack)             ║ 1🟣 Łatwa      ║ Bliski ║
║ Wzmocnienie (Augment)     ║ 2🟣 Średnia     ║ Bliski ║
║ Bariera (Barrier)         ║ 1🟣 Łatwa      ║ Bliski ║
║ Przywołanie: przedmiot    ║ 1🟣 Łatwa      ║ Bliski ║
║ Przywołanie: istota       ║ 3🟣 Trudna      ║ Bliski ║
║ Klątwa (Curse)            ║ 2🟣 Średnia     ║ Bliski ║
║ Rozproszenie (Dispel)     ║ 2🟣 Średnia     ║ Bliski ║
║ Leczenie (Heal)           ║ 1🟣 Łatwa      ║ Zwarcie║
║ Transformacja (Transform) ║ 3🟣 Trudna      ║ Self   ║
║ Użyteczność (Utility)     ║ — do 2🟣       ║ Różny  ║
╚═══════════════════════════╩════════════════╩════════╝
```

### Uniwersalne modyfikatory — szybka tabela

```
╔═══════════════════════════════╦══════════════════╗
║ MODYFIKATOR                   ║ DODATKOWA TRUDN. ║
╠═══════════════════════════════╬══════════════════╣
║ +1 pasmo zasięgu              ║ +1🟣             ║
║ +1 dodatkowy cel              ║ +1🟣             ║
║ +1 runda czasu trwania        ║ +1🟣             ║
║ Do końca spotkania            ║ +2🟣             ║
║ +1 do efektu (obrażenia/bonus)║ +1🟣             ║
║ Dodaj właściwość (Burn, etc.) ║ +1🟣             ║
║ Lecz siebie (zamiast innych)  ║ +1🟣             ║
║ Cel: inny niż self (Transform)║ +1🟣            ║
╚═══════════════════════════════╩══════════════════╝
```

### Dostępność tradycji — szybka tabela

```
                    ARC  DIV  PRI
Atak                 ✅   ✅   ✅
Wzmocnienie          ✅   ✅   ✅
Bariera              ✅   ✅   ✅
Przywołanie          ✅   ✅   ✅
Klątwa               ✅   ✅   ✅
Rozproszenie         ✅   ✅   ✅
Leczenie             ❌   ✅   ✅
Transformacja        ✅   ❌   ✅
Użyteczność          ✅   ✅   ✅
                    ─────────────
Cecha:              INT  WIL  CUN
```

### Obrażenia magiczne — formuła

```
TRAFIENIE (≥1 netto ✦):
  Obrażenia = Cecha magiczna + netto ✦
  Pochłanianie = Krzepa celu + pancerz
  Rany = Obrażenia - Pochłanianie

LECZENIE (≥1 netto ✦):
  Wyleczono ran = Cecha magiczna + netto ✦
```

### Symbole przy magii — szybki podgląd

```
⚡     → Odzyskaj 1 zmęczenie / 🔵 sojusznikowi
⚡⚡    → +1 runda czasu / powal / +zmęczenie celowi
⚡⚡⚡   → Ulepsz test sojusznika / odepchnij cel
⚡×Kryt → Obrażenie krytyczne (Atak)
🏆     → Krytyczne / do końca spotkania / wielki efekt

⚠      → 1 zmęczenie / drobny efekt uboczny
⚠⚠     → 2 zmęczenie / zdradzono pozycję
⚠⚠⚠    → Ulepsz trudność następnego zaklęcia
💀      → Implement pęka / zaklęcie na złym celu /
          eksplozja / demon zwraca uwagę
```

---

### Porady dla MG: Magia w Terrinoth

| Temat | Porada |
|---|---|
| **Trudność** | Nie bój się mówić „to zaklęcie byłoby trudności 6🟣 — chcesz spróbować, czy może zmodyfikujesz plan?" |
| **Kreatywność** | Zachęcaj graczy do opisywania zaklęć narracyjnie — to samo mechaniczne zaklęcie Ataku może wyglądać zupełnie inaczej |
| **Improwizacja** | Jeśli gracz chce zrobić coś, czego nie ma w regułach — ustal trudność, dodaj ryzyko, pozwól rzucać |
| **Równowaga** | Magia w Genesys balansuje się sama — im potężniejsze zaklęcie, tym trudniej je rzucić |
| **Rozpacz** | Zawsze wymyślaj ciekawe efekty 💀 przy magii. To najfajniejsza część systemu! |
| **Mroczna magia** | Dawaj ją NPC-om hojnie, graczom ostrożnie. Korupcja powinna być realnym zagrożeniem |
| **Kamienie Runiczne** | To świetne nagrody fabularne — każdy kamień to przygoda |
| **Atmosfera** | Magia w Terrinoth jest **rzadka i szanowana**. Nie każdy jest magiem. NPC powinni reagować na magię z szacunkiem lub strachem |

---

*Dokument przygotowany na podstawie Genesys Core Rulebook i Realms of Terrinoth (Fantasy Flight Games). Wersja 1.0.*
