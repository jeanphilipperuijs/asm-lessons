**FFmpeg assembleertaal Les Twee**

Nu je je eerste functie in assembleertaal hebt geschreven, gaan we je kennis laten maken met vertakkingen (branches) en lussen (loops).

Eerst moeten we je de concepten van labels en sprongen uitleggen. Laten we naar het volgende voorbeeld kijken:

```assembly
mov r0q, 3
.loop:
dec r0q
jmp .loop
```

De `jmp`-instructie verplaatst de code-uitvoering na `.loop:`. `.loop:` noemen we een **label**.
 De **punt** (.) vóór het label (prefix) geeft aan dat dit label een lokaal label is. Dit betekent dat je dezelfde labelnaam in meerdere functies kunt hergebruiken zonder conflicten te veroorzaken.

Dit codefragment is een voorbeeld van een oneindige lus; we zullen dit in latere lessen verbeteren om een ​​veel realistischer voorbeeld te creëren.

Voordat we een realistische lus maken, moeten we het **FLAGS**-register introduceren. We zullen niet ingaan op de complexe details van **FLAGS** (aangezien bewerkingen op **GPR** voornamelijk ondersteuning bieden), maar houd er rekening mee dat er verschillende **flags** zijn, zoals de **Zero Flag** (**Z** of **ZF**, voor *zero flag*), de **Sign Flag** (**SF**, voor *sign flag*) en de **Overflow Flag** (**OF**, voor *overflow flag*). Dit zijn een aantal flags gebaseerd op de uitvoer van de meeste instructies (met uitzondering van `mov`-instructies) bij het werken met scalaire gegevens, zoals rekenkundige bewerkingen en verschuivingen (*shifts*).

Hier is een voorbeeld waarbij de teller `r0q` van de lus tot nul wordt verlaagd en `jg` (*spring als groter dan nul*) wordt gebruikt als stopvoorwaarde. De instructie `dec r0q` werkt de **FLAGS** bij op basis van de waarden van `r0q` na elke verlaging, en je *loopt* terug totdat `r0q` nul bereikt, waarna de lus stopt.

```assembly
mov r0q, 3
.loop:

; doe iets
dec r0q
jg .loop ; spring als groter dan nul
```
Het C-equivalent is als volgt:

```c
int i = 3;

do
{
// doe iets
i--;

} while(i > 0)
```

Deze C-code is enigszins contra-intuïtief. Normaal gesproken wordt een lus in C als volgt geschreven:

```c
int i;

for(i = 0; i < 3; i++) {
// doe iets
}
```

Beide voorbeelden zijn vrijwel equivalent aan de volgende assembly-code (er is geen gemakkelijke manier om het equivalent van deze `for`-lus te vinden):

```assembly
xor r0q, r0q
.loop:
inc r0q
; doe iets
cmp r0q, 3
jl .loop ; spring als (r0q - 3) < 0, d.w.z. (r0q < 3)
```

Er zijn verschillende dingen die in dit codefragment nader bekeken moeten worden. Ten eerste is `xor r0q, r0q` een eenvoudige manier om een ​​register op nul te zetten, wat op sommige systemen sneller is dan `mov r0q, 0` omdat er geen gegevens worden geladen.

Dit kan ook worden gebruikt met **SIMD**-registers met de regel `pxor m0, m0` om een ​​volledig register op nul te zetten. Het volgende punt om op te merken is het gebruik van `cmp`. `cmp` kan inderdaad het tweede register van het eerste aftrekken (zonder de waarde ergens op te slaan) en de *FLAGS* bijwerken, maar zoals de opmerking aangeeft, kan dit worden uitgelezen met de spronginstructie `jl` (spring als kleiner dan nul) om een ​​sprong uit te voeren als `r0q < 3`.

Let op de aanwezigheid van een extra instructie (````cmp```) in dit korte codefragment. Over het algemeen geldt: minder instructies betekent snellere code, daarom heeft het vorige voorbeeld de voorkeur. Zoals u later zult zien, zijn er verschillende trucs om extra instructies te vermijden en ervoor te zorgen dat *FLAGS* worden gedefinieerd door een rekenkundige of andere bewerking. Merk op dat we geen assembler-code schrijven die exact overeenkomt met lussen in C; we schrijven assembler-lussen om ze zo snel mogelijk te maken in assembler.

Hieronder vindt u enkele jump-mnemonics die u uiteindelijk zult gebruiken (de *FLAGS*-registers worden hier gepresenteerd om alles te dekken, maar u hoeft ze niet allemaal te kennen om lussen te schrijven):

| Mnemonic | Betekenis | Beschrijving | FLAGS |
| :---- | :---- | :---- | :---- |
| JE/JZ | Spring als gelijk aan/nul | Spring als gelijk aan/nul | ZF = 1 |
| JNE/JNZ | Spring als niet gelijk aan/niet nul | Spring als niet gelijk aan/niet nul | ZF = 0 |
| JG/JNLE | Springen als groter/niet kleiner of gelijk (teken) | Springen als superieur/niet inferieur of gelijk (teken) | ZF = 0 en SF = OF |
| JGE/JNL | Springen als groter of gelijk/niet kleiner (teken) | Springen als superieur of gelijk/niet inferieur (teken) | SF = OF |
| JL/JNGE | Springen als kleiner/niet groter of gelijk (teken) | Springen als inferieur/niet superieur of gelijk (teken) | SF ≠ OF |
| JLE/JNG | Springen als kleiner of gelijk/niet groter (teken) | Springen als inferieur of gelijk/niet superieur (teken) | ZF = 1 of SF ≠ OF |


**Constanten**

Laten we eens kijken naar een paar voorbeelden van hoe je constanten kunt gebruiken:

```assembly
SECTION_RODATA

constants_1: db 1,2,3,4
constants_2: times 2 dw 4,3,2,1
```

* SECTION_RODATA geeft aan dat dit een alleen-lezen sectie is. (Dit is een macro omdat de verschillende uitvoerbestandsformaten die door besturingssystemen worden gebruikt, ze anders declareren.)

* Het label *constants_1* is gedefinieerd als een `db` (*gedeclareerde bytes*), wat overeenkomt met `uint8_t constants_1[4] = {1, 2, 3, 4};`

* constants_2 gebruikt de macro `times 2` om de woorddefinitie te herhalen (`dw` voor *gedeclareerd woord*), wat overeenkomt met `uint16_t constants_2[8] = {4, 3, 2, 1, 4, 3, 2, 1};`

Deze labels, die de assembler omzet in geheugenadressen, kunnen worden gebruikt om te laden (maar niet om op te slaan, omdat ze alleen-lezen zijn). Sommige instructies accepteren een geheugenadres als operand, waardoor ze kunnen worden gebruikt zonder ze expliciet in een register te laden (dit heeft voor- en nadelen).

**Offsets (verplaatsingen)**

Offsets zijn de afstanden (in bytes) tussen twee opeenvolgende elementen in het geheugen. De offset wordt bepaald door de **grootte van elk element** in de datastructuur.

Nu we loops kunnen schrijven, is het tijd om gegevens op te halen. Maar er zijn enkele verschillen met C. Laten we de volgende lus in C bekijken:

```c
uint32_t data[3];

int i;

for(i = 0; i < 3; i++) {
data[i];

}
```

De 4-byte offset tussen elk gegevenselement wordt vooraf berekend door de compiler. Maar als je het handmatig in assembly schrijft, moet je deze offset zelf berekenen.

Laten we de syntax voor het berekenen van geheugenadressen bekijken. Dit geldt voor elk type geheugenadres:

```assembly
[base + scale*index + disp]
```

* base - Dit is een GPR (meestal een pointer van een functieargument in C).
* scale - Een integer met een waarde van 1, 2, 4 of 8. De standaardwaarde is 1.
* index - Een GPR-register (de teller in een lus).
* disp - Een integer (opgeslagen tot 32 bits). disp is een offset in de data.

x86asm biedt de constante **mmsize**, die de grootte aangeeft van het SIMD-register waarmee je werkt.

Hier is een eenvoudig (en niet erg logisch) voorbeeld dat het laden met verschillende verplaatsingen illustreert:

```assembly
;static void simple_loop(const uint8_t *src)
INIT_XMM sse2
cglobal simple_loop, 1, 2, 2, src
movq r1q, 3
.loop:
movu m0, [srcq]
movu m1, [srcq+2*r1q+3+mmsize]

; doe een paar dingen

add srcq, mmsize
dec r1q
jg .loop

RET
```

Merk op hoe de assembler in `movu m1, [srcq+2*r1q+3+mmsize]` de juiste verplaatsing vooraf berekent. In de volgende les laten we je een truc zien om `add` en `dec` in de lus te vermijden door ze te vervangen door één enkele `add`.

**LEA**

Nu je offsets onder de knie hebt, kun je de `lea`-instructie (*_**L**oad **E**ffective **A**ddress_*) gebruiken. Met één instructie kun je zowel vermenigvuldigen als optellen, wat sneller is dan het gebruik van meerdere instructies. Er zijn natuurlijk beperkingen aan de gegevens die je kunt vermenigvuldigen en optellen, maar dit weerhoudt `lea` er niet van een krachtige instructie te zijn.

```assembly
lea r0q, [base + scale*index + disp]
```

In tegenstelling tot wat de naam doet vermoeden, kan **LEA** worden gebruikt voor zowel rekenkundige bewerkingen als geheugenadresberekeningen. Je kunt iets complexers doen dan:

```assembly
lea r0q, [r1q + 8*r2q + 5]
```

Het is belangrijk om te weten dat dit geen invloed heeft op de inhoud van `r1q` en `r2q`. Het heeft ook geen invloed op de *FLAGS*-registers (daarom kun je niet naar de uitvoer springen). Het gebruik van **LEAs** vermijdt al deze instructies en tijdelijke registers (deze code heeft geen equivalent omdat `add` de *FLAGS* wijzigt):

```assembly
movq r0q, r1q
movq r3q, r2q
sal r3q, 3 ; verschuivingsrekenkunde naar links 3 = * 8
add r3q, 5
add r0q, r3q
```

Je zult het gebruik van `lea` zien bij het berekenen van veel adressen vóór lussen of voor berekeningen zoals de vorige. Merk op dat je niet alle soorten vermenigvuldigingen en optellingen kunt uitvoeren, maar vermenigvuldiging met 1, 2, 4 of 8 en optellen met een vaste verschuiving zijn veelvoorkomende bewerkingen.

In de oefening moet je een constante laden en de waarden ervan in een **SIMD**-vector optellen in een lus.

[Volgende Les](../lesson_03/index.nl.md)