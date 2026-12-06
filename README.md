
# Verzekeringsmarkt-Simulatie-Spel

Een interactief educatief simulatiespel dat inzicht geeft in de dynamiek en (rationele) werking van een transparante verzekeringsmarkt. Door verschillende prijsstrategieën, risico-opslagen en aannames over premie-inschattingen toe te passen, kunnen spelers simuleren en analyseren hoe verzekeraars concurreren en hoe hun marktaandeel, financiële resultaten en marges zich ontwikkelen. Het spel maakt inzichtelijk hoe prijsstelling, concurrentie en de sterke premiegevoeligheid van klanten de positie en financiële resultaten van individuele verzekeraars en de totale verzekeringsmarkt beïnvloeden.

> **Let op:** Dit is een **educatief leerspel** en geen voorspellend rekenmodel.

## Speel het spel
🚀 **[Speel het Verzekeringsmarkt Simulatie Spel](https://appapppy-8cxbd4k9j9vy2qwxsvnybe.streamlit.app/)**

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://appapppy-8cxbd4k9j9vy2qwxsvnybe.streamlit.app/)

## Wat kun je simuleren?

Door te variëren met verschillende marktvariabelen ontdek je direct hoe premie-inschattingen, risico-opslagen, concurrentie, klantkeuzes, marktaandeel en financiële resultaten elkaar beïnvloeden.

Je kunt zelf de volgende parameters aanpassen:
* **Marktstructuur:** Het aantal actieve verzekeraars.
* **Prijsstelling:** Het basispremieniveau en de risico-opslagen van verzekeraars.
* **Onzekerheid:** De onzekerheid bij het inschatten van de vast te stellen van de premie.
* **Klantgedrag:** De wijze waarop klanten op basis van de aangeboden premies kiezen tussen de goedkoopste aanbieders.

## Wat het spel doet

Het spel start met het kiezen van een aantal verzekeraars. Elke verzekeraar maakt een inschatting van de benodigde premie voor het verzekerde risico. De verwachte schade per klant wordt in het model als vast verondersteld, maar is niet precies vooraf bekend bij de verzekeraar. De premie-inschatting is random normaal verdeeld rondom de werkelijke (verwachte) schade, met een instelbare standaardafwijking. Vervolgens past iedere verzekeraar een eigen risico-opslag toe. Het proces herhaalt zich een aantal keren, op basis van het aantal ingestelde herhalingen (t). Bij elke herhaling kiest een klant automatisch en willekeurig voor een van de (m) goedkoopste verzekeraars.

Per herhaling:

1. **Premie-inschatting** — elke verzekeraar schat de premie voor een deelnemer in 
2. **Aangeboden premie** — elke verzekeraar past een eigen procentuele risico-opslag toe op die inschatting.
3. **Klantkeuze** — de klant kiest uniform random één verzekeraar uit de goedkoopste aanbieders.

Na alle herhalingen heeft elke verzekeraar een aantal gewonnen polissen, een premieomzet en een verwachte schade. Het verschil tussen premieomzet en verwachte schade is het resultaat (winst of verlies). Ook worden het marktaandeel en de marge van iedere verzekeraar en van de totale markt inzichtelijk gemaakt.

## Wat je leert

- Een **hogere risico-opslag** verkleint de kans om in de goedkoopste groep te vallen (minder polissen), maar verhoogt de marge per polis.
- Een **lagere risico-opslag** levert meer marktaandeel op, tegen een lagere marge.
- De **spreiding** van de premie-inschatting bepaalt hoe vaak een verzekeraar toevallig in de goedkoopste groep valt.
- Iedere **individuele verzekeraar** draait afhankelijk van de gekozen risico-opslag en de nauwkeurigheid van de premie-inschatting winst of verlies.
- De **markt als geheel** kan afhankelijk van de parameterinstellingen zowel winst als verlies draaien.
- De **kunst van het verzekeren** bestaat uit het bepalen van die risico-opslag die het marktaandeel en/of resultaat van de verzekeraar maximaliseert.
- De **premiegevoeligheid van klanten** kan grote invloed hebben op de concurrentiepositie, de verdeling van marktaandelen en de financiële resultaten van verzekeraars.

## Parameters

| Parameter | Betekenis |
|---|---|
| `N` | Aantal verzekeraars |
| `P` | Dekkende risicopremie en verwachte schade per polis (`P > 0`) |
| `s` | Absolute standaardafwijking van de premie-inschatting (`s >= 0`) |
| `b` | Aantal goedkoopste verzekeraars waaruit de klant kiest (`1 <= b <= N`) |
| `t` | Aantal herhalingen en dus het aantal klanten/polissen |
| `S_n` | Seed voor de premie-inschattingen |
| `S_b` | Seed voor de klantkeuzes |
| `r_m` | Risico-opslag van verzekeraar `m` (standaard 10%, bereik 0–30%) |

De standaardafwijking `s` is absoluut en heeft dezelfde eenheid als `P`. De risico-opslag is een fractie: bijvoorbeeld `0,10` staat voor 10%.

## Uitkomsten

Per verzekeraar, na `t` herhalingen:

- **Aantal polissen** — het aantal gewonnen klanten.
- **Premie gesloten** — de totale premieomzet.
- **Verwachte schade** — het aantal polissen maal de werkelijke verwachte schade per polis.
- **Resultaat** — premieomzet minus verwachte schade (winst of verlies).
- **Winst/verlies %** — resultaat als percentage van de premie.
- **Marktaandeel** — aandeel in het totale aantal polissen en/of de premieomzet in de markt.

Daarnaast toont de app een markt-totaal (inclusief gewogen gemiddelde risico-opslag), een ranglijst op resultaat, een staafgrafiek van premie versus schade, een pie-chart van het marktaandeel en een scatter van marktaandeel versus procentueel resultaat.

## Reproduceerbaarheid

De simulatie is volledig deterministisch gegeven de invoer en de seeds. Dezelfde invoer levert altijd dezelfde tabellen en grafieken. Dit maakt het spel geschikt voor onderwijs en demonstraties: sla een scenario op en reproduceer het later exact.

De uitkomst wordt bepaald door de invoer `N`, `P`, `s`, `b`, `t`, de seeds `S_n` en `S_b`, en de risico-opslagen `r_1` tot en met `r_N`. Dezelfde invoer geeft dezelfde uitkomst, mits dezelfde implementatie en random number generator worden gebruikt.

## Wiskundige onderbouwing

De volledige modelbeschrijving, inclusief definities, formules, verwachtingswaarden, aannames en beperkingen, staat in het afzonderlijke document:

**[Verzekeringsmarkt-Simulatie-Spel_Wiskundige_onderbouwing (PDF)](https://github.com/josberkemeijer/Verzekeringsmarkt-Simulatie-Spel/blob/main/vss_Wiskundige_onderbouwing.pdf)**


## Disclaimer

Dit spel is **uitsluitend educatief** en vormt een sterke vereenvoudiging van de werkelijkheid. Het model bevat onder meer geen werkelijke schadeverdelingen, klantheterogeniteit, gedragskenmerken, persoonlijke voorkeuren, klantloyaliteit, herverzekering, bedrijfskosten of solvabiliteitsmodellering. In de praktijk zijn schades onzeker en worden klantkeuzes niet uitsluitend bepaald door de premie. Ook servicekwaliteit, vertrouwen, ervaringen en klantbinding spelen een rol.

Het simulatiemodel hanteert bewust een overwegend rationeel keuzemodel, waarin de premie de dominante factor is. Hiermee kunnen de effecten van sterke premiegevoeligheid op de concurrentiepositie, marktaandelen en financiële resultaten van verzekeraars worden onderzocht.

De verwachte schade per polis is in het model gelijk aan `P`, maar de geselecteerde premie-inschattingen zijn niet noodzakelijk gemiddeld gelijk aan `P`. Daarom mag niet zonder nadere analyse worden aangenomen dat de markt of iedere verzekeraar gemiddeld break-even draait.

**De uitkomsten zijn illustratief en niet voorspellend voor werkelijke verzekeringsmarkten.**
