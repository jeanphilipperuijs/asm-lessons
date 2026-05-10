# FFmpeg Assembleertaal – Les 1

## Introductie

Welkom bij de FFmpeg-school voor assembleertaal. Je hebt de eerste stap gezet in een van de meest interessante, uitdagende en bevredigende reizen binnen de programmeerwereld. Deze lessen geven een basisbegrip van hoe assembler binnen FFmpeg wordt gebruikt en laten zien wat er allemaal gebeurt in je computer.

---

## Nodige basiskennis

* Kennis van C, met name pointers. Mocht je C nog niet kennen, schroom dan niet om het boek [The C Programming Language](https://en.wikipedia.org/wiki/The_C_Programming_Language) te lezen.
* Wiskunde op middelbareschoolniveau (scalars versus vectors, optellen, vermenigvuldigen, enzovoort).

---

## Wat is assembleertaal?

Assembleertaal is een programmeertaal waarbij de code direct overeenkomt met de instructies die een processor verwerkt. Menselijk leesbare assembleertaal wordt, zoals de naam suggereert, geassembleerd naar binaire data — beter bekend als *machinetaal* — die de processor begrijpt. Je zult assembleertaal ook vaak geschreven zien als “asm” of “assembly”.

Het leeuwendeel van de assemblycode in FFmpeg bestaat uit wat bekendstaat als *SIMD* (*Single Instruction Multiple Data*), ook wel vectorprogrammering genoemd. Dit betekent dat één specifieke instructie tegelijkertijd op meerdere data-elementen werkt. De meeste programmeertalen verwerken slechts één data-element tegelijk; dit wordt scalair programmeren genoemd.

Je voelt het misschien al aankomen: SIMD is bijzonder handig bij het verwerken van beeld-, video- en audiodata die sequentieel in het geheugen zijn opgeslagen. Moderne processors bevatten speciale instructies die helpen bij het efficiënt verwerken van dergelijke sequentiële data.

In FFmpeg zie je termen zoals “assemblyfunctie”, “SIMD” en “vectoriseren” vaak door elkaar gebruikt worden. Ze verwijzen allemaal naar hetzelfde: het handmatig schrijven van een functie in assembleertaal om meerdere gegevenselementen tegelijk te verwerken. Sommige projecten noemen dit ook wel *assembly kernels*.

Dit klinkt misschien ingewikkeld, maar het is belangrijk om te onthouden dat zelfs middelbare scholieren assemblycode voor FFmpeg hebben geschreven. Zoals met alles geldt ook hier: leren bestaat voor 50% uit jargon en voor 50% uit daadwerkelijk begrijpen.

---

## Waarom schrijven we in assembleertaal?

Om multimediaverwerking te versnellen. Het is heel gebruikelijk om snelheidsverbeteringen van 10× of meer te behalen met handgeschreven assembleertaal. Dat is vooral belangrijk wanneer video’s realtime moeten worden afgespeeld zonder haperingen. Bovendien bespaart het energie en verlengt het de batterijduur.

Het is belangrijk om te benadrukken dat video-encodeer- en decodeerfuncties tot de meest gebruikte functies ter wereld behoren, zowel door eindgebruikers als door grote bedrijven in hun datacenters. Zelfs een kleine verbetering kan daardoor wereldwijd een groot effect hebben.

Online zie je vaak dat mensen *intrinsics* gebruiken: C-achtige functies die door de compiler worden vertaald naar assemblerinstructies. Dit maakt ontwikkeling sneller en eenvoudiger. In FFmpeg gebruiken we echter geen intrinsics, maar schrijven we de assemblercode handmatig. Dit is een controversieel onderwerp, maar handgeschreven assembly is doorgaans ongeveer 10–15% sneller dan intrinsics, afhankelijk van de compiler. Voor FFmpeg telt elke extra prestatieverbetering, daarom schrijven we de code direct in assembler.

Daarnaast worden intrinsics door sommigen als moeilijk leesbaar beschouwd, mede door het gebruik van de [Hongaarse notatie](https://nl.wikipedia.org/wiki/Hongaarse_notatie).

Je kunt in FFmpeg ook nog *inline assembly* tegenkomen, meestal om historische redenen. Hierbij staat assemblycode niet in een apart bestand, maar direct tussen de C-code. In projecten zoals FFmpeg wordt dit tegenwoordig meestal vermeden, omdat dergelijke code lastig leesbaar, moeilijk onderhoudbaar en beperkt ondersteund door compilers is.

Tot slot zul je online veel zelfbenoemde experts tegenkomen die beweren dat dit allemaal overbodig is omdat de compiler automatisch kan vectoriseren. Negeer dat argument voorlopig, in ieder geval voor deze leerdoeleinden. Recente tests binnen [het dav1d project](https://www.videolan.org/projects/dav1d.html) lieten bijvoorbeeld zien dat automatische vectorisatie ongeveer een verdubbeling in snelheid opleverde, terwijl handgeschreven assembly een verbetering van ongeveer 8× kon bereiken.

---

## Variëteiten van assembleertaal

Deze lessen richten zich op x86-64-assembleertaal. Deze architectuur staat ook bekend als *amd64*, hoewel ze eveneens op Intel-processors werkt.

Er bestaan ook andere soorten assembleertaal voor architecturen zoals ARM en RISC-V. Mogelijk worden deze in toekomstige lessen behandeld.

Er zijn twee varianten van x86-assemblersyntaxis die je online vaak tegenkomt:

* AT&T-syntaxis
* Intel-syntaxis

AT&T-syntaxis is ouder en wordt vaak als minder leesbaar beschouwd. Daarom gebruiken we in deze lessen Intel-syntaxis.

---

## Ondersteunend materiaal

Het zal je misschien verbazen dat boeken of websites zoals [Stack Overflow](https://stackoverflow.com) niet altijd bijzonder nuttig zijn als naslagwerk voor FFmpeg-assembly. Dat komt deels doordat FFmpeg handgeschreven assemblycode met Intel-syntaxis gebruikt, en deels doordat veel bronnen zich richten op besturingssysteem- of hardwareprogrammering zonder SIMD.

FFmpeg-assembly is specifiek gericht op hoogwaardige beeldverwerking en gebruikt daardoor een vrij unieke programmeerstijl. Zodra je deze lessen begrijpt, zul je echter ook andere vormen van assembly eenvoudiger kunnen lezen.

Veel boeken besteden eerst honderden pagina’s aan computerarchitectuur voordat ze assembly uitleggen. Dat is prima als je daarin geïnteresseerd bent, maar vanuit ons perspectief is dat vergelijkbaar met eerst motoren bestuderen voordat je leert autorijden.


De diagrammen in latere hoofdstukken van The Art of 64-Bit Assembly zijn echter bijzonder nuttig om SIMD-instructies visueel te begrijpen.

Er is ook een Discord-server beschikbaar om vragen te stellen:

[Discord-server](https://discord.com/invite/Ks5MhUhqfB)

---

## Registers

Registers zijn kleine opslaglocaties binnen de CPU waarin gegevens tijdelijk kunnen worden verwerkt. CPU’s werken niet rechtstreeks op het hoofdgeheugen; gegevens worden eerst geladen in registers, daar verwerkt en vervolgens teruggeschreven naar het geheugen.

In assembleertaal is het meestal niet mogelijk om data rechtstreeks van de ene geheugenlocatie naar de andere te kopiëren zonder eerst een register te gebruiken.

---

## Algemene registers

Het eerste type register is het algemene register (*General Purpose Register*, oftewel GPR).

GPR’s worden “algemene” registers genoemd omdat ze zowel gewone data als geheugenadressen (pointers) kunnen bevatten. Een waarde in een GPR kan worden bewerkt met instructies zoals optellen, vermenigvuldigen of bitverschuivingen.

Veel assemblyboeken besteden uitgebreide aandacht aan de historische achtergrond en subtiliteiten van GPR’s. Dat is vooral relevant voor besturingssysteemprogrammering en reverse engineering. In FFmpeg fungeren GPR’s echter meestal slechts als ondersteunend raamwerk rond SIMD-code.

---

## Vectorregisters

Vectorregisters (SIMD-registers) bevatten meerdere gegevenselementen tegelijk.

Er bestaan verschillende typen vectorregisters:

* mm-registers — 64-bit, historisch en tegenwoordig weinig gebruikt
* xmm-registers — 128-bit, breed ondersteund
* ymm-registers — 256-bit, krachtiger maar soms complexer in gebruik
* zmm-registers — 512-bit, beperkt beschikbaar



De meeste berekeningen bij videocompressie en videodecompressie gebruiken gehele getallen, dus daar focussen we ons voorlopig op.

Hieronder zie je een voorbeeld van 16 bytes in een xmm-register:

```text
| a | b | c | d | e | f | g | h | i | j | k | l | m | n | o | p |
```

Maar hetzelfde register kan ook worden geïnterpreteerd als:

Acht woorden (16-bit integers):

```text
| a | b | c | d | e | f | g | h |
```

Vier doublewords (32-bit integers):

```text
| a | b | c | d |
```

Twee quadwords (64-bit integers):

```text
| a | b |
```

Samengevat:

* **b**ytes - 8-bit data  
* **w**ords - 16-bit data  
* **d**oublewords - 32-bit data  
* **q**uadwords - 64-bit data  
* **d**ouble **q**uadwords - 128-bit data (ook wel twee quadwords)

De vetgedrukte letters worden later belangrijk.

---

## x86inc.asm includen

In veel voorbeelden zie je dat we het bestand `x86inc.asm` includen. Dit bestand vormt een lichtgewicht abstractielaag die wordt gebruikt in FFmpeg, x264 en dav1d om assemblyprogrammering eenvoudiger te maken.

Een van de handigste eigenschappen is dat GPR’s automatisch labels krijgen zoals `r0`, `r1` en `r2`. Daardoor hoef je de exacte registernamen niet uit je hoofd te leren.

---

## Een eenvoudig scalair assemblerfragment

Laten we een eenvoudig (en nogal kunstmatig) voorbeeld bekijken van scalaire assemblycode — code die per instructie telkens één data-element verwerkt:

```assembly
mov r0q, 3
inc r0q
dec r0q
imul r0q, 5
```

In de eerste regel wordt de directe waarde `3` opgeslagen in register `r0` als een quadword.

De `q`-suffix geeft aan dat het register als 64-bitwaarde wordt gebruikt.

`inc` verhoogt de waarde met 1, waarna `r0q` gelijk is aan 4.

`dec` verlaagt de waarde weer naar 3.

`imul` vermenigvuldigt de waarde vervolgens met 5.

Uiteindelijk bevat `r0q` dus de waarde `15`.

De instructienamen zoals `mov`, `inc` en `imul` worden *mnemonics* genoemd: menselijk leesbare afkortingen die door de assembler worden vertaald naar machinecode.

In FFmpeg schrijven we mnemonics meestal in kleine letters en reserveren we hoofdletters voor macro’s.

---
## Een basisvectorfunctie begrijpen

Hier is onze eerste SIMD-functie:

```assembly
%include "x86inc.asm"

SECTION .text

; static void add_values(uint8_t *src, const uint8_t *src2)
INIT_XMM sse2
cglobal add_values, 2, 2, 2, src, src2

movu m0, [srcq]
movu m1, [src2q]

paddb m0, m1

movu [srcq], m0

RET
```

Laten we dit regel voor regel bekijken.

---

```assembly
%include "x86inc.asm"
```

Dit include-bestand is ontwikkeld binnen de x264-, FFmpeg- en dav1d-gemeenschappen. Het bevat hulpfuncties, vooraf gedefinieerde namen en macro’s (zoals `cglobal`) die het schrijven van assemblycode eenvoudiger maken.

---

```assembly
SECTION .text
```

Dit geeft aan dat de volgende code in de `.text`-sectie terechtkomt: de sectie waarin uitvoerbare code wordt opgeslagen.

Dit staat tegenover de `.data`-sectie, waarin constante gegevens of globale variabelen kunnen worden geplaatst.

---

```assembly
; static void add_values(uint8_t *src, const uint8_t *src2)
INIT_XMM sse2
```

De eerste regel is een commentaar. In assembly wordt een puntkomma (`;`) gebruikt voor commentaar, vergelijkbaar met `//` in C.

Het commentaar laat zien hoe de functie eruitziet in C.

De tweede regel initialiseert de functie voor het gebruik van XMM-registers met SSE2-ondersteuning. Hierdoor kunnen we SIMD-instructies gebruiken die op 128-bit vectorregisters werken.

---

```assembly
cglobal add_values, 2, 2, 2, src, src2
```

Deze regel definieert een C-aanroepbare functie met de naam `add_values`.

Laten we de parameters één voor één bekijken:

* De eerste `2` geeft aan dat de functie twee argumenten heeft.
* De tweede `2` geeft aan dat we twee GPR’s gebruiken in deze functie, inclusief de registers die de argumenten bevatten.
* De derde `2` geeft aan dat we twee vectorregisters (`m0` en `m1`) gebruiken.
* `src` en `src2` zijn labels voor de functieargumenten.

Oudere assemblycode gebruikt soms direct `r0`, `r1`, enzovoort in plaats van argumentlabels.

---

```assembly
movu m0, [srcq]
movu m1, [src2q]
```

`movu` is een afkorting voor `movdqu` (*move double quadword unaligned*).

Voorlopig kun je dit zien als een 128-bit load-operatie.

De vierkante haken betekenen dat het geheugenadres wordt gedereferentieerd. In C zou dit vergelijkbaar zijn met:

```c
*src
```

De data waar `srcq` naar wijst wordt dus geladen in register `m0`.

Hetzelfde gebeurt voor `src2q` en `m1`.

Dit proces noemen we een *load*.

Merk op dat de `q`-suffix verwijst naar de grootte van de pointer zelf (64-bit op x86-64), terwijl de daadwerkelijke load-operatie 128-bit data verwerkt.

Daarnaast gebruiken we `m0` en `m1` als abstracte namen voor vectorregisters in plaats van expliciet `xmm0` en `xmm1`.

Later zul je zien waarom dit handig is: dezelfde code kan daardoor eenvoudiger worden aangepast voor grotere SIMD-registers zoals YMM- en ZMM-registers.

---

```assembly
paddb m0, m1
```

`paddb` spreek je meestal uit als “p-add-b”.

Deze instructie telt elke byte in `m0` op bij de overeenkomstige byte in `m1`.

De `p` staat voor *packed*, wat aangeeft dat het om vectorgegevens gaat.

De `b` staat voor *byte*.

Visueel gebeurt het volgende:

```text
| a | b | c | d | e | f | g | h | i | j | k | l | m | n | o | p |
+
| q | r | s | t | u | v | w | x | y | z | aa | ab | ac | ad | ae | af |
=
| a+q | b+r | c+s | d+t | e+u | f+v | g+w | h+x |
| i+y | j+z | k+aa | l+ab | m+ac | n+ad | o+ae | p+af |
```

zelfde operatie, andere representatie:

```mermaid
flowchart LR

    A["m0 register<br/>| a | b | c | d | e | f | g | h | i | j | k | l | m | n | o | p |
"] --> C["paddb"]
    B["m1 register<br/>| q | r | s | t | u | v | w | x | y | z | aa | ab | ac | ad | ae | af |"] --> C

    C --> D["resultaat<br/>| a+q | b+r | c+s | d+t | e+u | f+v | g+w | h+x |<br />
| i+y | j+z | k+aa | l+ab | m+ac | n+ad | o+ae | p+af |"]
```

Elke bytepositie wordt onafhankelijk verwerkt.
```mermaid
---
config:
  theme: 'base'
  themeVariables:
    primaryColor: 'rgb(92, 184, 92)'
    primaryTextColor: '#fff'
    primaryBorderColor: 'rgb(92, 184, 92)'
    lineColor: '#ff9900'
    secondaryColor: '#006100'
    tertiaryColor: '#fff'
---
graph TD

subgraph XMM0
A1[a]
A2[b]
A3[c]
A4[d]
A5[e]
A6[f]
A7[g]
A8[h]
A9[i]
A10[j]
A11[k]
A12[l]
A13[m]
A14[n]
A15[o]
A16[p]
end

subgraph XMM1
B1[q]
B2[r]
B3[s]
B4[t]
B5[u]
B6[v]
B7[w]
B8[x]
B9[y]
B10[z]
B11[aa]
B12[ab]
B13[ac]
B14[ad]
B15[ae]
B16[af]
end

subgraph Resultaat
C1[a+q]
C2[b+r]
C3[c+s]
C4[d+t]
C5[e+u]
C6[f+v]
C7[g+w]
C8[h+x]
C9[i+y]
C10[j+z]
C11[k+aa]
C12[l+ab]
C13[m+ac]
C14[n+ad]
C15[o+ae]
C16[p+af]
end

A1 --> C1
B1 --> C1
A2 --> C2
B2 --> C2
A3 --> C3
B3 --> C3
A4 --> C4
B4 --> C4
A5 --> C5
B5 --> C5
A6 --> C6
B6 --> C6
A7 --> C7
B7 --> C7
A8 --> C8
B8 --> C8
A9 --> C9
B9 --> C9
A10 --> C10
B10 --> C10
A11 --> C11
B11 --> C11
A12 --> C12
B12 --> C12
A13 --> C13
B13 --> C13
A14 --> C14
B14 --> C14
A15 --> C15
B15 --> C15
A16 --> C16
B16 --> C16
```

Dit is de kern van SIMD-programmering.

---

```assembly
movu [srcq], m0
```

Hier schrijven we de data uit `m0` terug naar het geheugenadres waar `srcq` naar wijst.

Dit noemen we een *store*.

---

```assembly
RET
```

`RET` is een macro die aangeeft dat de functie terugkeert naar de aanroepende code.

In FFmpeg retourneren assemblyfuncties meestal geen expliciete waarde. In plaats daarvan wijzigen ze direct de data waar de argumenten naar verwijzen.

---

Zoals je in de opdrachten zult zien, worden assemblyfuncties meestal via functiepointers gekoppeld en gebruikt wanneer SIMD-ondersteuning beschikbaar is.

---


[Volgende Les](../lesson_02/index.nl.md)