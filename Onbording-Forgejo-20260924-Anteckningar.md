
# Anteckningar onboadingmöte kodsamverkansplattform 

**Datum:** 2026-09-24 kl. 9:00-11:00

**Plats:** Arbetsförmedlingens HK i Solna och på distans.

**Protokollförare:** Maria Dalhage

Deltagare:
* Björn Molin, Digg
* Mikael Edlund, Digg
* André Nilsson, Digg
* Josef Andersson,Digg
* Niklas Kjellin, Digg
* Erik van Zwoll, Trafikverket
* Sebastian, Trafikverket
* Jesper Andersson, Försäkringskassan       
* Josef Nordin, Försäkringskassan
* Hans Bergkvist, Försäkringskassan
* Jens Persson, Skatteverket
* Mikael Nordin, Sunet
* Per Weijnitz, Statskontoret
* David Hall, Statskontoret	
* Tolga Türkoglu, Arbetsförmedlingen
* Perham Panbehchi, Arbetsförmedlingen
* Magnus Brodén, Arbetsförmedlingen
* Andrea Berglund, Arbetsförmedlingen
* Hans Ahlqvist, Arbetsförmedlingen
* Anton Wiklund, Arbetsförmedlingen
* Jonas Södergren, Arbetsförmedlingen
* Johan Oelrich, Arbetsförmedlingen
* Maria Dalhage, Arbetsförmedlingen

## Dagordning  
(justerad från den i kallelsen)
* 9:00-10:10 Introduktion till PoC:en samt frågor (Josef Andersson Digg, Maria Dalhage Arbetsförmedlingen)
* 10:10-10:30 Fika
* 10:30-11:00 Introduktion till Forgejo (Erik van Zwoll)
* 11:00-11:30 Arbete framåt (Maria Dalhage)

##Sammanfattning av dagen
23 personer från sju myndigheter träffades. Syftet med mötet är att introducera deltagande myndigheter till PoC:en och den gemensamma Forgejo-miljön.

Målet med mötet är att deltagarna ska kunna bekanta sig med Forgejo, få tillgång till sin myndighetsyta och spegla ett eller flera publika repos från GitHub eller GitLab.

Speglingen innebär inte migrering under PoC:en. Originalet ligger kvar i myndighetens befintliga kodmiljö.

Projektet dokumenteras löpande på GitHub.

## Diskussioner och frågor
### Enkel eller dubbelriktad spegling? 
* Enkelriktad spegling till Forgejo är enkel att sätta upp och kan exempelvis användas som backup.
* Dubbelriktad spegling är möjlig, men kräver mer säkerhetstänk och viss egen utveckling. Det vore därför värdefullt om någon organisation testar detta i PoC:en.
* Det går att spegla mer än kod, exempelvis issues och dokumentation.
* Sunet har redan erfarenhet av att spegla från GitHub och GitLab till Forgejo.

### Har Forgejo en aktiv förvaltning?
Ja. Forgejo har en aktiv förvaltning och utveckling. Det kommer regelbundna versioner, säkerhetsuppdateringar och nya funktioner. 

### Inloggning
Forgejo stödjer 2FA. Öppen källkod behöver inte låsas in bakom en myndighetsgemensam inloggning. Poängen är att koden ska kunna göras tillgänglig för fler, samtidigt som åtkomst till utvecklingsmiljön skyddas.

### Är lösningen, projektet redan beslutad?
Det finns ett beslut att inom Ena genomföra en PoC under hösten 2026. Utvärderingen blir ett underlag för det fortsatta arbetet och ett eventuellt beslut om att etablera en gemensam kodsamverkansplattform. Hur det fortsatta arbetet ska se ut är ännu inte beslutat.

### Varför valde vi Forgejo?
* är lättviktigt och enkelt att drifta 
* ger centrala funktioner för kodsamverkan utan onödig komplexitet
* är öppen källkod och kan anpassas efter offentlig sektors behov
* stödjer europeisk digital suveränitet/rådighet genom ett öppet och leverantörsoberoende alternativ
* stödjer federation och spegling mot exempelvis GitLab och GitHub.

### Kan man välja egna runners?
Ja. Forgejo stödjer egna runners och gör det möjligt att välja exekveringsmiljö utifrån projektets behov. I PoC:en erbjuds tre dedikerade exekveringsmiljöer med medvetet skilda arkitekturer för att täcka offentlig sektors byggbehov.

### Är det här bara för dem med “svart bälte” i open source?
Syftet är att sänka kraven på ”svart bälte” i open source. Genom gemensamma säkerhetslösningar och utvecklingsstöd höjer vi lägstanivån för säker och robust utveckling.

### Kan en annan lösning bli aktuell – t.ex. GitHub Enterprise?
Ja.

### Kommer projektet att bidra tillbaka till Forgejo?
Som princip bidrar vi tillbaka till Forgejo och andra öppna lösningar när vi utvecklar förbättringar som kan vara till nytta för fler.

### Säkerhet?
Säker utveckling är ett huvudfokus. Vi vill bygga in säkerhet i CI-flödet och gemensamma kontroller som höjer lägstanivån för alla som utvecklar och bidrar.

### Samarbetar ni med andra länder som testar?
Ja. Vi delar erfarenheter med europeiska länder som har eller utvecklar kodsamverkansplattformar. Vi undersöker också hur plattformarna kan samverka och utbyta kod mellan länderna.

## Arbetet framåt
* Projektet dokumenteras på GitHub och speglas till Forgejos testmiljö som försäkringskassan sätter upp. Eftersom den miljön i praktiken är uppe så behöver inte projektet använda labbmiljön som Trafikverket visade. Den används endast som labbmiljö för arbtsgruppen.
* Sunet kan erbjuda Matrix som kommunikationskanal om användarna skapar eduID. Behovet att kunna kommunicera i ett chattverktyg är stort.Arbetsgruppen återkommermed instruktioner.
* Inbjudna öppna projekt kommer att en checklista för utvärderingen av Forgejo i Försäkringskassans testmiljö. 
* Försäkringskassan kommer att sätta upp lokala konton för testmiljön. 
* Ett mejl går ut när Försäkringskassans testmiljö är tillgänglig, ungefär i början på oktober.
* Den kod som speglas behöver också dokumenteras i offentligkod.se (https://offentligkod.se)
* Arbetsgruppen för PoC:en träffas varje fredag för att stämma av arbetet och följa progress.




