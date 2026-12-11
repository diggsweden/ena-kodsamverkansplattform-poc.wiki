Datum: 2026-12-11 kl. 13-15

Plats: digitalt

Protokollförare: Maria Dalhage

Deltagare:
* Björn Molin, Digg
* André Nilsson, Digg
* Josef Andersson, Digg
* Jesper Andersson, Försäkringskassan
* Josef Nordin, Försäkringskassan
* Mikael Nordin, Sunet
* Per Weijnitz, Statskontoret
* David Hall, Statskontoret
* Tolga Türkoglu, Arbetsförmedlingen
* Perham Panbehchi, Arbetsförmedlingen
* Magnus Brodén, Arbetsförmedlingen
* Andrea Berglund, Arbetsförmedlingen
* Anton Wiklund, Arbetsförmedlingen
* Jonas Södergren, Arbetsförmedlingen
* Johan Oelrich, Arbetsförmedlingen
* Maria Dalhage, Arbetsförmedlingen

## Introduktion
Syftet med mötet att är att samla konkreta erfarenheter och fånga vilket stöd som behövs för att komma vidare.

Mötet inleds med en kort status från PoC:en och de tester som hittills genomförts i den gemensamma kodsamverkansplattformen. Lärdomar och gap tas med i underlaget för PoC:ens slutrapport. Introduktionen stöds av en presentation.  https://github.com/diggsweden/ena-kodsamverkansplattform-poc/blob/main/2026-12-11_Status_Kodsamverkansplattform.pptx

Kommentarer från Försäkringskassan på arkitekturbild:
* Idagsläget körs bara runner A. AMD-processor. 
* Det finns en lastbalanserare även om Kodsamverkansplattformen idag bara finns på en instans. 

## Genomgång per team
### Arbetsförmedlingen 

**Tillgänglighetsverktyget**

Bakgrund. Jobbar redan helt öppet på GitLab med Tillgänglighetsverktyget.
Det som uppfattas viktigt:
* Få med sig dokumentation och issues. Logga in utan myndighetsadress eller helst anonymt. 
* Teamet upplevde tekniska problem kring att få med fullständig dokumentation och issues vid spegling. 
* Viktigt med digital tillgänglighet i lösningen, så att alla kan använda verktyget.

**SDK:** Tidigare legat på Bitbucket men i samband med denna POC är den föremåkl för att licensieras som öppen källkod. I samband med detta håller Arbetsförmedlingen på att ta fram en generell beredningsmall som föregår beslut om att publicera öppen källkod. Mallen innehåller och belyser profiler för informationsklassning, risker och säkerhetsåtgärder. 

### Digg
Digitala identitetsplånboken : Digg har testat Forgejo även vid sidan av Försäkringskassans PoC-miljö. Myndigheten har samma arbetsflöden i Forgejo som i GitLab.

Arbetet har också synliggjort behovet av flera kompletterande delar, som nu har utvecklats. Dessa ska installeras i den kommande testmiljön.
Josef motiverar valet av Forgejo med att produkten utvecklas snabbt och att communityt är aktivt och lyhört. Förra året listade han 15 behov som issues. I dag återstår bara tre att lösa. Micke från Sunet instämmer i bilden. Sunet har använt Forgejo under lång tid.

### Statskontoret
pptx-to-quarto: GitHub användes som original och Forgejo som läskopia. Separata testförråd prövade även spegling från Forgejo till GitHub. Vissa tester kördes i privat uppsatt Forgejo 
Issues, pull requests, reviews följde inte med. Rekommendationen är att hantera bidrag på GitHub och använda Forgejo som läskopia med en tydlig länk till originalet. Om båda plattformarna ändrar samma gren kan speglingen skriva över ändringar.
Statskontoret har tagit fram en testrapport. https://github.com/diggsweden/ena-kodsamverkansplattform-poc/blob/main/2026-12-11_Status_Statskontoret.pdf

### Sunet
SUNET har använt Forgejo i flera år och avser att testa federering. De har speglat GitHub-repon till Forgejo och hanterat pull requests där.
För att förebygga prestandaproblem från bottrafik har SUNET installerat Anubis. Det fungerar som ett filter framför tjänsten: det granskar inkommande trafik och kan utmana eller stoppa misstänkta botar innan de belastar systemet.

## Diskussioner

### Styrning och upplevd risk bromsar öppen källkod
Förståelsen för öppen källkod varierar och är olika för olika myndigheter och kommuner. Myndigheters ledningsgrupper är inte alltid med och styrningar kan saknas. Därför behövs det inte bara teknik utan också en dialog som omfattar ledningsgrupperna så att strategier, principer och beslut tas fram. Med den styrform vi har i Sverige så behöver respektive myndight bygga upp sin egna kompetens med ett sk OPSO exempelvis under Ena som diskuteras skulle kunna leda till ett systematiskt angreppsätt där myndigheter tillsammans reder ut olika frågeställningar kring exempelvis säkerhet och förvaltning, Vi kan lösa problem tillsammans.

### Det perfekta verktyget tar vi fram tillsammans
Med teknikval som Forgejo kan vi själva vidareutveckla funktionalitet och möta behov som uppstår. Samtidigt bör vi bidra med förbättringarna tillbaka till huvudprojektet, så att fler kan ha nytta av dem. Det ligger i linje med hur flera kollegor i Europa resonerar. Detta borde vi kunna få med i rekommendationer så att vi kan hitta en systematik i denna samutveckling.

### Inlogg
Alla var överens om att vi behöver sänka trösklarna för de som kommer att vilja bidra och säkerställa att inte bara myndigheter kan använda kommande samverkansplattformen. Denna punkt är central Redan när vi går över i testfas 2027. 

Sunets har en lösning idag som går ut på att vem som helst kan skapa eduID med vilken epost som helst. På dessa sätt undviks automatiska skapade konton och rena spamkonton.

Digg föreslår tydliga användarregler.

## Ta med till nästa fas
* Mer instruktioner kring vad som testas och vem som ska göra vad. Exempelvis vore det bra om vi ville testa och bidra till varandras programvaror och löpande dokumentera insikter. 
* Tvåvägspegling för de som behöver.
* Få med sig issues mm.
* Säkerhetsscanningar och framtagna komponenter
* Användbarhet 
* Federering.
