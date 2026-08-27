Welcome to the ena-kodsamverkansplattform-poc wiki!

_Arbetsdokumentation: Wikin används för löpande dokumentation av PoC:en. Innehåll, planering, ansvar och datum uppdateras under arbetets gång. Slutliga resultat och rekommendationer fastställs i samband med PoC:ens avslutande utvärdering._

# Varför görs denna Proof of Concept?
Offentlig sektor utvecklar i dag mycket programvara som skulle kunna återanvändas av andra myndigheter. Samtidigt sker utveckling och förvaltning ofta i separata miljöer och med olika arbetssätt. Det kan leda till dubbelarbete och göra det svårt att dela och vidareutveckla befintliga lösningar.

En gemensam kodsamverkansplattform kan ge bättre förutsättningar att dela, återanvända och vidareutveckla öppen programvara över organisationsgränser.

PoC:en genomförs därför för att pröva vad som krävs ur ett tekniskt, organisatoriskt och säkerhetsmässigt perspektiv för att etablera en sådan förmåga i offentlig sektor.

PoC:en är en fortsättning på den rapport om kodsamverkan som ett antal myndigheter gemensamt tog fram för Ena 2025. (Ett utkast ses här, färdiga rapporten får begäras som allmän handling) https://github.com/diggsweden/ena-samverkansplattform-os

# Syfte med PoC:en
Syftet med PoC:en är att ta fram ett praktiskt beslutsunderlag inför 2027 genom att pröva:

* om Forgejo kan utgöra teknisk grund för en gemensam kodsamverkansplattform,
* hur flera myndigheter kan dela och samutveckla kod i samma miljö,
* vilka arbetssätt, roller och ansvar som krävs,
* hur säker utveckling, behörigheter, drift och support kan hanteras,
* vilka tekniska, organisatoriska, juridiska och säkerhetsmässiga gap som behöver hanteras inför en eventuell skarp tjänst.

# PoC-arkitektur

<img alt="ark1" src="https://github.com/user-attachments/assets/d55a9a90-a68d-4dd1-b51c-9918f6704e0b" />

**Vad figuren visar** 
Diagrammet är uppdelat i tre zoner: deltagande aktörer (gul ruta uppe till vänster), externa kodvärdar för spegling (rosa ruta uppe till höger) och själva PoC-miljön hos FKIT (streckad ruta nedanför). Cirkeln i mitten markerar att all trafik – både användartrafik (heldragna blå linjer) och spegling (orange streckade linjer) – passerar en kontrollerad åtkomstpunkt innan den når FKIT-miljön.
Inom FKIT-miljön ligger applikationsservern (gul ruta till vänster), Pages-servern (blå ruta nedanför), CI/CD-motorn med sina tre runners (gröna rutor i mitten), container-/paketregistret samt det tre-delade lagringslagret (rosa rutor till höger). Runner C (macOS) är streckad eftersom den är osäker att tillhandahålla under PoC. Funktionella beskrivningar av varje komponent presenteras under [Arkitektur och komponenter](Länk)

Komponent | Beskrivning | Antal
-- | -- | --
Forgejo huvudinstallation | Kärnan i plattformen. Hanterar webbgränssnitt,   API:er (Forgejo REST, Git LFS, Container Registry), SSH för Git-operationer,   autentisering och CI/CD-orkestrering. Containerbaserad drift på Linux-server. | 1
Pages-server | Separat   tjänst för Forgejo Pages – publicering av statisk dokumentation och   projektsidor direkt från kodförråd. Egen container/instans för att isolera   publik utlämning från huvudinstallationens admin-yta. | 1
CI/CD-runners   (Forgejo Actions) | Tre dedikerade exekveringsmiljöer med medvetet   skilda arkitekturer för att täcka offentlig sektors byggbehov. | 3
Lagring   (External Storage) | PostgreSQL   för metadata, S3-kompatibel objektlagring för LFS, paket och artefakter, samt   dedikerad volym för Git-data. | –
Container-/paketregister | Inbyggt register för artefakter -   container-avbilder, npm-paket, pip-paket m.fl. | 1
Autentisering | Två   parallella spår under PoC: Efos och OTP. | –

# Vad PoC:en ska visa
1. Om Forgejo täcker offentlig sektors grundbehov: Git-repon, organisationer, team, issues, merge requests, kodgranskning, Pages, paketregister, API:er, autentisering och behörigheter.
1. Om en svensk offentlig testmiljö enkelt kan drifta plattformen med tillräcklig kontroll över loggning, patchning, lagring, runners, åtkomst och grundläggande säkerhetsprocesser.
1. Om säkra CI/CD-mallar kan tas fram och återanvändas: SAST/SCA, branch protection, obligatorisk kodgranskning, signering, hemlighetshantering, artefakter och paketflöden.
1. Om spegling av publika repon från befintliga GitHub-/GitLab-ytor fungerar smärtfritt.
1. Hur flera myndigheter kan arbeta i samma plattform utan att ansvar, behörigheter, ägarskap och support blir otydliga.
1. Lyfta ytterligare organisatoriska, juridiska, säkerhetsmässiga, tekniska och tjänstemässiga gap inför en skarp tjänst.
1. Skärpa beslutsunderlag som inför 2027: plattformsval, kostnad, driftbeställning, anslutningsprocess, SLA-nivå, finansiering, förvaltning och mandat.

# Förmågor som PoC:en ska pröva och bygga
Område | Vad PoC:en ska testa och etablera
-- | --
Offentlig sektors arbetssätt | Onboarding, organisationsytor, publicering, kodgranskning, mottagande av bidrag samt roller för ägare, maintainer och externa bidragsgivare. Processer för att dela och återanvända kod.
Främjande och stöd | Startpaket, mallar, utbildning, licens- och säkerhetsstöd, dokumentationskrav, rekommenderade README-/CONTRIBUTING-filer samt stöd för öppna projekt.
Förvaltningsmodell | Gränsdragning mellan plattformsägare, driftleverantör, deltagande organisationer, samverkansforum, interimsstyrning och taktisk ledning. Tydliggöra vad som gäller under PoC:en 2026 och vad som behöver etableras inför 2027.
Tjänstemodell | Drift, support, incidentflöden, patchning, backup och anslutningsprocess. PoC:en ska testa en lättviktig och snabb modell, inte bygga den fullständiga tjänstemodellen för 2027.
Teknisk kravbild | Testa och dokumentera funktionella behov samt jämföra Forgejo, GitLab och andra relevanta alternativ mot en gemensam kravbild.
Risk- och gapbild | Identifiera hinder som uppstår när flera aktörer använder samma miljö, exempelvis kring identitet, behörighet, ansvar, sekretessgränser, dataskydd, loggning, externa bidrag och support.

# Avgränsning
PoC:en är en utvärderingsmiljö, inte en produktionstjänst. 

Den ska vara liten men representativ, bygga på speglade publika repos och kunna avvecklas utan verksamhetskritiskt beroende. 

Den ska inte hantera känsligt material eller skapa produktionsberoenden, men ge tillräckligt realistiska användare, projekt och flöden för att identifiera vad som krävs inför 2027.

# Deltagande aktörer

Under hösten 2026 bildas en arbetsgrupp med representanter från Digg, Trafikverket, Försäkringskassan och Arbetsförmedlingen. 

* Arbetsförmedlingen leder och samordnar PoC:en tillsammans med Trafikverket och Digg. 

* Trafikverket tillhandahåller en tidig labbmiljö för tekniska tester. 

* Försäkringskassan ansvarar för den grundläggande infrastrukturen och driften av den gemensamma testmiljön. 

* Digg, Trafikverket och Försäkringskassan deltar i applikationskonfiguration, administration och teknisk testning utifrån sina roller. 

* Frivilliga myndigheter deltar i PoC:en genom att spegla publika repositories från sina befintliga kodmiljöer till PoC-instansen. Originalen ligger kvar i respektive miljö. På så sätt skapas realistiska förutsättningar för test och utvärdering, samtidigt som PoC:en kan avvecklas utan påverkan på verksamhetskritisk kod eller data.

Berörda aktörer har relevant insyn och administratörsbehörighet – PoC:en ska just pröva hur ansvar och roller kan fördelas i en framtida gemensam tjänst.

# Tidplan och milstolpar


Datum | Milstolpe | Möte | Deltagare | Syfte / resultat
-- | -- | -- | -- | --
21-aug | M0 – PoC startad | Startmöte | PoC-team | Fastställa scope, mål, roller,   pilotprojekt, testfall, arbetssätt och utvärderingskriterier.
05-sep | M1 – Första labbmiljön etablerad | Teknisk avstämning | PoC-team | Verifiera att den första   labbmiljön är etablerad och att grundläggande funktioner för repo, åtkomst   och kodspegling fungerar.
24-sep | M2 – Onboarding och första   användning | Myndighetsträff | Tekniska representanter,   och  ansvariga | Gemensam genomgång av   anslutning, onboarding, repospegling och arbetssätt i Forgejo. Säkerställa   att deltagande myndigheter kan komma igång.
25-sep | M3 – Gemensam testmiljö etablerad | Teknisk avstämning | PoC-team | Verifiera att testmiljön hos   Försäkringskassan är etablerad och att den tekniska grundplattformen är redo   för fortsatt testning.
27-okt | M4 – Första testresultat | Erfarenhets- och frågemöte | PoC-team + deltagande   myndigheter | Samla erfarenheter från de   första testerna. Identifiera hinder, behov och frågor som behöver fördjupas   under resten av PoC:en.
13-nov | M5 – Lägesbild och strategisk   dialog | ENA – lägesbild | ENA/ledning + PoC-ledning | Presentera vad PoC:en hittills   visar om teknik, säkerhet, drift, arbetssätt och myndighetssamverkan.   Diskutera möjliga vägar framåt 2027.
20-nov | M6 – Resultat och gap | Resultat- och gapworkshop | PoC-team + myndigheternas   representanter | Bedöma resultaten mot   utvärderingskriterierna och identifiera kvarstående tekniska,   organisatoriska, juridiska och tjänstemässiga gap.
Dec/jan | M7 – Slutsatser och   rekommendation | Slutrapportering | ENA + PoC-ledning + relevanta   representanter | Presentera samlad slutsats,   kvarstående gap och möjliga alternativ inför 2027. Skapa underlag för   fortsatt dialog och beslut – inte fatta själva 2027-beslutet.


# Länkar



