Deltagare: Jesper Andersson (FK), Josef Andersson (Digg), Erik van Zwoll (Trafikverket), Pelle Hansen (FK), Josef (FK), Maria Dalhage (Af)

## Agenda:
* Hantering av mötesanteckningar
* Reflektioner på demo av Trafikverkets Labbmiljö
* Info om kodsamverkansplattform som satts upp inom Verksamt.se
* Use-Cases
* Milstolpar Tidplan
* Annat

## Summering

### Hantering av mötesanteckningar
Beslut att anteckningarna i det fall informatinen är öppen hamnar på POC:ens wiki. 

### Reflektioner på demo av Trafikverkets labbmiljö
27/8 demade Trafikverket demade sin uppsatta Labbmiljö för POC-projektet samt även AI tillämpningar som kodgranskning och säkerhetsscanning samt visioner om LLM-hosting. En del av det som sats upp ligger utanför POC:ens scope, men kan samtidigt utgöra grund för diskussioner om framtida förmågor som kan vara viktiga att utveckla vidare.

Digg Skulle vilja sätta upp pipelines i labbmiljön.

Trafikverket funderar vidare på att paketera en Open project-integration som en full OSS-paketering och även X-wiki.
Både  Open Project och Xwiki planeras att lanseras i SAFOS som tänkta erbjudanden till myndigheter. 
 
### Info om kodsamverkansplattform som satts upp inom Verksamt
FK träffade 27/8 Bolagsverket för att ta del av erfarenheter från deras befintliga kodsamverkansplattform. Plattformen används för gemensam utveckling inom verksamt.se, främst av Bolagsverket, Skatteverket, Tillväxtverket och SCB.

Lösningen bygger på egeninstallerad GitLab, Kubernetes och Docker-runners. Genom GitLab får de säkerhetsskanning, men också relativt tung drift och licenskostnader per användare. Åtkomst sker via AD och vitlistning, medan användarhanteringen är manuell.

Gällande SSH har Verksamt ett mer komplicerat inloggsförfarande än vi och de kräver VPN-inloggning.

Erfarenheterna från dem är relevanta för vår PoC, särskilt kring drift, säkerhet, behörigheter, användarhantering och licenser. Det finns inga krockar mellan de olika projekten.

### Use-Cases
Projektet stämmer av med berörda myndigheter och lägger därefter successivt upp information om de projekt som myndigheterna vill köra i POC:en.

### Milstolpar och Tidplan
Diskussion om vi har datum eller externa beroenden som vi behöver ta hänsyn till. Maria synkar med Malin kopplat till datum viktiga för Ena. 
I närtid behöver vi skicka inbjudningar till myndigheter som visat intresse att delta med speglingar. Maria skissar på inbjudan till den 24 september och information om poc:en.

FK kan behöva få tid att utveckla och bedöma förmåga relevant för att kunna förvalta tjänsten skarpt. Vi behöver därför i tidplanen få med att arbete sannolikt kommer att ske i Q1 2027. Detta vore bra att få med i Beslut kopplat till Ena om detta initiativ. 

### Annat

Identifierade extra möten  i september för att  hantera 1. pipline och säkerhet. 2. Traceability (Övervakning och logginsamling).
Det finns en kalendertidsutmaning hos FK om de behöver sätta upp Grafana. 
