Welcome to the ena-kodsamverkansplattform-poc wiki!

# Varför görs denna Proof of Concept?
Offentlig sektor utvecklar i dag mycket programvara som skulle kunna återanvändas av andra myndigheter. Samtidigt sker utveckling och förvaltning ofta i separata miljöer och med olika arbetssätt. Det kan leda till dubbelarbete och göra det svårt att dela och vidareutveckla befintliga lösningar.

En gemensam kodsamverkansplattform kan ge bättre förutsättningar att dela, återanvända och vidareutveckla öppen programvara över organisationsgränser.

PoC:en är en fortsättning på den rapport om kodsamverkan som ett antal myndigheter gemensamt tog fram för Ena 2025. (Ett utkast ses här, färdiga rapporten får begäras som allmän handling) https://github.com/diggsweden/ena-samverkansplattform-os

# Syfte med PoC:en
PoC:en ska utvärdera om Forgejo eller annan kodsamverkansplattform kan utgöra teknisk grund för en framtida förvaltningsgemensam plattform. Samtidigt ska PoC:en bygga praktisk förmåga kring arbetssätt, roller, anslutning, stöd, säker utveckling, samverkan och tjänstemodell samt ta fram underlag inför ett eventuellt beslut 2027.

## Avgränsning
PoC:en är en utvärderingsmiljö, inte en produktionstjänst. 

Den ska vara liten men representativ, bygga på speglade publika repos och kunna avvecklas utan verksamhetskritiskt beroende. 

Den ska inte hantera känsligt material eller skapa produktionsberoenden, men ge tillräckligt realistiska användare, projekt och flöden för att identifiera vad som krävs inför 2027.

# Vad PoC:en ska visa
1. Om Forgejo täcker offentlig sektors grundbehov: Git-repon, organisationer, team, issues, merge requests, kodgranskning, Pages, paketregister, API:er, autentisering och behörigheter.
1. Om en svensk offentlig testmiljö enkelt kan drifta plattformen med tillräcklig kontroll över loggning, patchning, lagring, runners, åtkomst och grundläggande säkerhetsprocesser.
1. Om säkra CI/CD-mallar kan tas fram och återanvändas: SAST/SCA, branch protection, obligatorisk kodgranskning, signering, hemlighetshantering, artefakter och paketflöden.
1. Om spegling av publika repon från befintliga GitHub-/GitLab-ytor fungerar smärtfritt.
1. Hur flera myndigheter kan arbeta i samma plattform utan att ansvar, behörigheter, ägarskap och support blir otydliga.
1. Lyfta ytterligare organisatoriska, juridiska, säkerhetsmässiga, tekniska och tjänstemässiga gap inför en skarp tjänst.
1. Skärpa beslutsunderlag som inför 2027: plattformsval, kostnad, driftbeställning, anslutningsprocess, SLA-nivå, finansiering, förvaltning och mandat.

## Förmågor som PoC:en ska pröva och bygga
Område | Vad PoC:en ska testa och etablera
-- | --
Offentlig sektors arbetssätt | Onboarding, organisationsytor, publicering, kodgranskning, mottagande av bidrag samt roller för ägare, maintainer och externa bidragsgivare. Processer för att dela och återanvända kod.
Främjande och stöd | Startpaket, mallar, utbildning, licens- och säkerhetsstöd, dokumentationskrav, rekommenderade README-/CONTRIBUTING-filer samt stöd för öppna projekt.
Förvaltningsmodell | Gränsdragning mellan plattformsägare, driftleverantör, deltagande organisationer, samverkansforum, interimsstyrning och taktisk ledning. Tydliggöra vad som gäller under PoC:en 2026 och vad som behöver etableras inför 2027.
Tjänstemodell | Drift, support, incidentflöden, patchning, backup och anslutningsprocess. PoC:en ska testa en lättviktig och snabb modell, inte bygga den fullständiga tjänstemodellen för 2027.
Teknisk kravbild | Testa och dokumentera funktionella behov samt jämföra Forgejo, GitLab och andra relevanta alternativ mot en gemensam kravbild.
Risk- och gapbild | Identifiera hinder som uppstår när flera aktörer använder samma miljö, exempelvis kring identitet, behörighet, ansvar, sekretessgränser, dataskydd, loggning, externa bidrag och support.


# Ansvar, roller och insyn

Under hösten 2026 bildas en arbetsgrupp med representanter från Digg, Trafikverket, Försäkringskassan och Arbetsförmedlingen. 

* Arbetsförmedlingen leder och samordnar PoC:en tillsammans med Trafikverket och Digg. 

* Trafikverket tillhandahåller en tidig labbmiljö för tekniska tester. 

* Försäkringskassan ansvarar för den grundläggande infrastrukturen och driften av den gemensamma testmiljön. 

* Digg, Trafikverket och Försäkringskassan deltar i applikationskonfiguration, administration och teknisk testning utifrån sina roller. 

* Frivilliga myndigheter deltar i PoC:en genom att spegla publika repositories från sina befintliga kodmiljöer till PoC-instansen. Originalen ligger kvar i respektive miljö. På så sätt skapas realistiska förutsättningar för test och utvärdering, samtidigt som PoC:en kan avvecklas utan påverkan på verksamhetskritisk kod eller data.

Berörda aktörer har relevant insyn och administratörsbehörighet – PoC:en ska just pröva hur ansvar och roller kan fördelas i en framtida gemensam tjänst.


# PoC-arkitektur

<img width="1743" height="1096" alt="ark1" src="https://github.com/user-attachments/assets/d55a9a90-a68d-4dd1-b51c-9918f6704e0b" />


