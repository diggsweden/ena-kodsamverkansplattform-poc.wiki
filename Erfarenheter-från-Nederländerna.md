# Sammanfattning av mötet National Forges, 10 november 2026

Flera länder utvecklar nationella kodplattformar, kataloger över öppen programvara och stöd för samordning, till exempel genom OSPO:er (Open Source Program Offices). Två möten har hållits med sammanlagt omkring 30 deltagare från olika länder. Det här var det andra mötet. Från Sverige deltog Josef Andersson och Maria Dalhage.

## Nederländernas upplägg
Nederländerna har också en nationell policy, ”Open, tenzij” (”öppet, om det inte finns skäl att låta bli”). Den innebär att myndigheter bör publicera kod som utvecklats med offentliga medel, om det inte finns goda skäl att avstå, till exempel hänsyn till säkerhet eller konfidentiella arbetssätt.
Nederländerna vill erbjuda myndigheter en gemensam kodplattform byggd med Forgejo. Plattformen, code.overheid.nl, är i pilotfas. 

### Spegling
Myndigheterna behåller ansvaret för sina egna kodkällor, och utvalda repos speglas till den nationella Pinnacle-forgen. På EU-nivå kan de nationella plattformarna federeras så att utvalda repos kan speglas mellan länderna.

### Inlogg
I nuläget är den till för myndigheter och deras användare med inlogg. Allmänheten kan inte skapa konton, repos eller pull requests där.

### Behov
Plattformen ska samla kod från offentlig sektor och visa dess historik. Den ska också stödja dokumentation, säkerhetskontroller och granskning av kodbidrag.
En plattform för offentlig sektor kan bidra till förtroende genom tydliga avsändare, spårbar historik och gemensamma granskningsrutiner. Om en myndighet inte kan dela programvaran öppet i sin helhet kan den använda en Forgejo-instans som den själv kontrollerar som mellanled.

## Likheter och skillnader mot Sverige
Båda länderna prövar Forgejo. Nederländerna beskriver en central Pinnacle-forge som speglar kod från myndigheternas egna plattformar. Tillgången är begränsad till myndigheter och deras användare. I Sverige prövar man en gemensam plattform och har lyft behovet av att öppna repos ska kunna läsas utan inloggning och ta emot externa bidrag. Detta ligger i linje med Tyska erfarenheter där rekommendationen är ”no login funktion” för att sänka trösklar för bidrag.
Nederländernas modell utgår från att myndigheter har olika behov. Vissa behöver hålla kod och utvecklingsmiljöer stängda, medan andra vill samarbeta med externa bidragsgivare. I Sverige är det fortfarande en fråga för PoC:n hur plattformen ska möta olika behov av öppenhet.

## Frågor att ta med i detsvenska arbetet
* Ska projektets officiella kod finnas hos en enskild myndighet eller på den gemensamma plattformen?
* Hur synkas ärenden och pull requests mellan speglar och huvudkälla?
* Var ska utvecklare, ansvariga och externa bidragsgivare samarbeta?
* Hur granskas kod från källor som inte är betrodda från början?
