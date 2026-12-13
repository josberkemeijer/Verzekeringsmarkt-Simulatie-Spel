# Verzekeringsmarkt-Simulatie-Spel

Een interactief educatief simulatiespel dat inzicht geeft in de dynamiek en (rationele) werking van een transparante verzekeringsmarkt. Door verschillende prijsstrategieën, risico-opslagen en aannames over premie-inschattingen en schade toe te passen, kunnen spelers simuleren en analyseren hoe verzekeraars concurreren en hoe hun marktaandeel, financiële resultaten en marges zich ontwikkelen. Het spel maakt inzichtelijk hoe prijsstelling, concurrentie en de sterke premiegevoeligheid van klanten de positie en financiële resultaten van individuele verzekeraars en de totale verzekeringsmarkt beïnvloeden.

> **Let op:** Dit is een **educatief leerspel** en geen voorspellend rekenmodel.

## Speel het spel
🚀 **[Speel het Verzekeringsmarkt Simulatie Spel](https://appapppy-8cxbd4k9j9vy2qwxsvnybe.streamlit.app/)**

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://appapppy-8cxbd4k9j9vy2qwxsvnybe.streamlit.app/)

## Wat kun je simuleren?

Door te variëren met verschillende marktvariabelen ontdek je direct hoe premie-inschattingen, risico-opslagen, concurrentie, klantkeuzes, marktaandeel en financiële resultaten elkaar beïnvloeden.

Je kunt zelf de volgende parameters aanpassen:
* **Marktstructuur:** Het aantal actieve verzekeraars.
* **Prijsstelling:** Het niveau van de dekkende premie en de risico-opslagen van verzekeraars.
* **Onzekerheid aan de premiekant:** De onzekerheid bij het inschatten van de dekkende premie (std.afw. `s`).
* **Onzekerheid aan de schadekant:** De spreiding van de schade per polis rond de verwachte schade (std.afw. `u`).
* **Klantgedrag:** De wijze waarop klanten op basis van de aangeboden premies kiezen tussen de goedkoopste aanbieders.

## Wat het spel doet

Het spel start met het kiezen van een aantal verzekeraars. Elke verzekeraar maakt een inschatting van de benodigde dekkende premie voor het verzekerde risico. De verwachte schade per polis is in het model gelijk aan `P`, maar de werkelijke schade per polis is onzeker: deze is normaal verdeeld rond `P` met een instelbare standaardafwijking `u`. De premie-inschatting van iedere verzekeraar is op haar beurt normaal verdeeld rond `P` met een instelbare standaardafwijking `s`.

Vervolgens past iedere verzekeraar een eigen risico-opslag toe. Het proces herhaalt zich een aantal keren, op basis van het aantal ingestelde herhalingen (`t`). Bij elke herhaling kiest een klant automatisch en willekeurig voor een van de `b` goedkoopste verzekeraars. De schade van die klant wordt vervolgens getrokken uit de schadeverdeling rond `P` met std.afw. `u` en toegewezen aan de gekozen verzekeraar.

Per herhaling:

1. **Premie-inschatting** — elke verzekeraar schat de dekkende premie voor een deelnemer in.
2. **Aangeboden premie** — elke verzekeraar past een eigen procentuele risico-opslag toe op die inschatting.
3. **Klantkeuze** — de klant kiest uniform random één verzekeraar uit de `b` goedkoopste aanbieders.
4. **Schade** — de schade van de klant wordt getrokken uit een normale verdeling rond `P` met std.afw. `u` en toegewezen aan de gekozen verzekeraar.

Na alle herhalingen heeft elke verzekeraar een aantal gewonnen polissen, een premieomzet en een **gerealiseerde** schade. Het verschil tussen premieomzet en gerealiseerde schade is het resultaat (winst of verlies). Ook worden het marktaandeel en de marge van iedere verzekeraar en van de totale markt inzichtelijk gemaakt.

## Wat je leert

- Een **hogere risico-opslag** verkleint de kans om in de goedkoopste groep te vallen (minder polissen), maar verhoogt de marge per polis.
- Een **lagere risico-opslag** levert meer marktaandeel op, tegen een lagere marge.
- De **spreiding van de premie-inschatting** (`s`) bepaalt hoe vaak een verzekeraar toevallig in de goedkoopste groep valt.
- De **spreiding van de schade** (`u`) bepaalt hoe groot het toevalseffect op het resultaat per verzekeraar is; bij kleine `t` kan één uitschieter het resultaat sterk beïnvloeden.
- Iedere **individuele verzekeraar** draait afhankelijk van de gekozen risico-opslag, de nauwkeurigheid van de premie-inschatting én de schade-uitkomsten winst of verlies.
- De **markt als geheel** kan afhankelijk van de parameterinstellingen zowel winst als verlies draaien.
- De **kunst van het verzekeren** bestaat uit het bepalen van die risico-opslag die het marktaandeel en/of resultaat van de verzekeraar maximaliseert, rekening houdend met de schade-onzekerheid.
- De **premiegevoeligheid van klanten** kan grote invloed hebben op de concurrentiepositie, de verdeling van marktaandelen en de financiële resultaten van verzekeraars.

## Parameters

| Parameter | Betekenis |
|---|---|
| `N` | Aantal verzekeraars |
| `P` | Dekkende premie en verwachte schade per polis (`P > 0`, hele euro's) |
| `s` | Std.afw. van de premie-inschatting per polis (`s >= 0`, hele euro's) |
| `u` | Std.afw. van de schade per polis rond `P` (`u >= 0`, hele euro's) |
| `b` | Aantal goedkoopste verzekeraars waaruit de klant kiest (`1 <= b <= N`) |
| `t` | Aantal herhalingen en dus het aantal klanten/polissen |
| `S_s` | Seed voor de premie-inschattingen |
| `S_b` | Seed voor de klantkeuzes |
| `S_u` | Seed voor de schade-trekkingen |
| `r_m` | Risico-opslag van verzekeraar `m` (standaard 10%, bereik 0–30%) |
| `naam_m` | Optionele weergavenaam per verzekeraar (max. 15 tekens; leeg ⇒ "Verz. m") |

De standaardafwijkingen `s` en `u` zijn absoluut en hebben dezelfde eenheid als `P`. De risico-opslag is een fractie: bijvoorbeeld `0,10` staat voor 10%.

## Uitkomsten

Per verzekeraar, na `t` herhalingen:

- **Aantal polissen** — het aantal gewonnen klanten.
- **Premie gesloten** — de totale premieomzet.
- **Gerealiseerde schade** — de som van de per polis getrokken schades (gemiddeld `P`, std.afw. `u`).
- **Resultaat** — premieomzet minus gerealiseerde schade (winst of verlies).
- **Winst/verlies %** — resultaat als percentage van de premie.
- **Marktaandeel** — aandeel in de premieomzet in de markt.

Daarnaast toont de app een markt-totaal (inclusief gewogen gemiddelde risico-opslag), een ranglijst op resultaat, een staafgrafiek van premie versus gerealiseerde schade, een pie-chart van het marktaandeel en een scatter van marktaandeel versus procentueel resultaat.

## Reproduceerbaarheid

De simulatie is volledig deterministisch gegeven de invoer en de seeds. Dezelfde invoer levert altijd dezelfde tabellen en grafieken. Dit maakt het spel geschikt voor onderwijs en demonstraties: sla een scenario op en reproduceer het later exact.

De uitkomst wordt bepaald door de invoer `N`, `P`, `s`, `u`, `b`, `t`, de seeds `S_s`, `S_b` en `S_u`, en de risico-opslagen `r_1` tot en met `r_N`. Dezelfde invoer geeft dezelfde uitkomst, mits dezelfde implementatie en random number generator worden gebruikt.

## Wiskundige onderbouwing

De volledige modelbeschrijving, inclusief definities, formules, verwachtingswaarden, aannames en beperkingen, staat in het afzonderlijke document:

**[Verzekeringsmarkt-Simulatie-Spel_Wiskundige_onderbouwing (PDF)](https://github.com/josberkemeijer/Verzekeringsmarkt-Simulatie-Spel/blob/main/vss_Wiskundige_onderbouwing.pdf)**

## Disclaimer

Dit spel is **uitsluitend educatief** en vormt een sterke vereenvoudiging van de werkelijkheid. Het model bevat onder meer geen klantheterogeniteit, gedragskenmerken, persoonlijke voorkeuren, klantloyaliteit, herverzekering, bedrijfskosten of solvabiliteitsmodellering. In de praktijk zijn schades onzeker en worden klantkeuzes niet uitsluitend bepaald door de premie. Ook servicekwaliteit, vertrouwen, ervaringen en klantbinding spelen een rol.

Het simulatiemodel hanteert bewust een overwegend rationeel keuzemodel, waarin de premie de dominante factor is. Hiermee kunnen de effecten van sterke premiegevoeligheid op de concurrentiepositie, marktaandelen en financiële resultaten van verzekeraars worden onderzocht.

De verwachte schade per polis is in het model gelijk aan `P`. De werkelijke schade per polis is echter normaal verdeeld rond `P` met std.afw. `u`. Bovendien zijn de geselecteerde premie-inschattingen niet noodzakelijk gemiddeld gelijk aan `P`. Daarom mag niet zonder nadere analyse worden aangenomen dat de markt of iedere verzekeraar gemiddeld break-even draait.

**De uitkomsten zijn illustratief en niet voorspellend voor werkelijke verzekeringsmarkten.**
