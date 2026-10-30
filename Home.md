Welcome to the ena-kodsamverkansplattform-poc wiki!

_Arbetsdokumentation: Wikin används för löpande dokumentation av PoC:en. Innehåll, planering, ansvar och datum uppdateras under arbetets gång. Slutliga resultat och rekommendationer fastställs i samband med PoC:ens avslutande utvärdering._

# Varför görs denna Proof of Concept?
Offentlig sektor utvecklar i dag mycket programvara som skulle kunna återanvändas av andra myndigheter. Samtidigt sker utveckling och förvaltning ofta i separata miljöer och med olika arbetssätt. Det kan leda till dubbelarbete och göra det svårt att dela och vidareutveckla befintliga lösningar.

En gemensam kodsamverkansplattform kan ge bättre förutsättningar att dela, återanvända och vidareutveckla öppen programvara över organisationsgränser.

PoC:en genomförs därför för att pröva vad som krävs ur ett tekniskt, organisatoriskt och säkerhetsmässigt perspektiv för att etablera en sådan förmåga i offentlig sektor.

PoC:en är en fortsättning på den rapport om kodsamverkan som ett antal myndigheter gemensamt tog fram för Ena 2025. (Ett utkast ses här, färdiga rapporten får begäras som allmän handling) https://github.com/diggsweden/ena-samverkansplattform-os

# Syfte 
Syftet med PoC:en är att ta fram ett praktiskt beslutsunderlag inför 2027 genom att pröva:

* om Forgejo kan utgöra teknisk grund för en gemensam kodsamverkansplattform,
* hur flera myndigheter kan dela och samutveckla kod i samma miljö,
* vilka arbetssätt, roller och ansvar som krävs,
* hur säker utveckling, behörigheter, drift och support kan hanteras,
* vilka tekniska, organisatoriska, juridiska och säkerhetsmässiga gap som behöver hanteras inför en eventuell skarp tjänst.

# PoC-arkitektur

<img alt="poc-arkitektur-forgejo (3)" src="https://github.com/user-attachments/assets/49d803b5-5d0e-4caa-8849-1fededca2d89" />


**Vad figuren visar** 
Diagrammet är uppdelat i tre zoner: deltagande aktörer (gul ruta uppe till vänster), externa kodvärdar för spegling (rosa ruta uppe till höger) och själva PoC-miljön hos FKIT (streckad ruta nedanför). Cirkeln i mitten markerar att all trafik – både användartrafik (heldragna blå linjer) och spegling (orange streckade linjer) – passerar en kontrollerad åtkomstpunkt innan den når FKIT-miljön.
Inom FKIT-miljön ligger applikationsservern (gul ruta till vänster), Pages-servern (blå ruta nedanför), CI/CD-motorn med sina tre runners (gröna rutor i mitten), container-/paketregistret samt det tre-delade lagringslagret (rosa rutor till höger). Runner C (macOS) är streckad eftersom den är osäker att tillhandahålla under PoC. Funktionella beskrivningar av varje komponent presenteras under komponenttabellen nedan. 
Komponent | Beskrivning | Antal
-- | -- | --
Forgejo huvudinstallation | Kärnan i plattformen. Hanterar webbgränssnitt,   API:er (Forgejo REST, Git LFS, Container Registry), SSH för Git-operationer,   autentisering och CI/CD-orkestrering. Containerbaserad drift på Linux-server. | 1
Pages-server | Separat   tjänst för Forgejo Pages – publicering av statisk dokumentation och   projektsidor direkt från kodförråd. Egen container/instans för att isolera   publik utlämning från huvudinstallationens admin-yta. | 1
CI/CD-runners   (Forgejo Actions) | Tre dedikerade exekveringsmiljöer med medvetet   skilda arkitekturer för att täcka offentlig sektors byggbehov. | 3
Lagring   (External Storage) | PostgreSQL   för metadata, S3-kompatibel objektlagring för LFS, paket och artefakter, samt   dedikerad volym för Git-data. | –
Container-/paketregister | Inbyggt register för artefakter -   container-avbilder, npm-paket, pip-paket m.fl. | 1
Autentisering | Två   parallella spår under PoC: Efos och OTP. | –

# Utvärderingsområden

## Tekniska förutsättningar

PoC:en ska utvärdera plattformens tekniska och praktiska förutsättningar. Bland annat prövas:

* **Plattformens funktionalitet** – Git-repon, organisationer, team, issues, merge requests, kodgranskning, Pages, paketregister, API:er, autentisering och behörigheter.
* **Drift och teknisk förvaltning** – loggning, patchning, lagring, runners, åtkomst och grundläggande säkerhetsprocesser i en svensk offentlig testmiljö.
* **CI/CD och automatiserade kontroller** – säkra och återanvändbara flöden med automatiserade tester samt säkerhets- och kvalitetskontroller, exempelvis SAST/SCA, branch protection, signering och hantering av hemligheter, artefakter och paket.
* **Spegling och samverkan med befintliga kodmiljöer** – hur publika repos från GitHub och GitLab kan speglas och användas i PoC-miljön.
* **Prestanda och stabilitet** – exempelvis byggtider, kötid, stabilitet och resursutnyttjande för olika runners och pipelines.
* **Tekniska alternativ** – hur Forgejo står sig mot GitLab och andra relevanta alternativ utifrån en gemensam kravbild.

## Förmågor och förutsättningar för 2027

PoC:en ska samtidigt ge erfarenheter och bidra till att identifiera vad som krävs för en eventuell gemensam tjänst. Det omfattar bland annat:

* **Offentlig sektors arbetssätt** – onboarding, organisationsytor, publicering, mottagande av bidrag, kodgranskning och roller för ägare, maintainers och externa bidragsgivare.
* **Främjande och stöd** – startpaket, mallar, utbildning, licens- och säkerhetsstöd, dokumentationskrav samt rekommendationer för README och CONTRIBUTING.
* **Förvaltningsmodell** – ansvar och gränsdragning mellan plattformsägare, driftleverantör, deltagande organisationer och samverkansforum. Även skillnader mellan PoC:ens upplägg 2026 och en eventuell tjänst från 2027.
* **Tjänstemodell** – drift, support, incidenthantering, patchning, backup och anslutningsprocess. PoC:en ska pröva en lättviktig modell, inte etablera den fullständiga tjänstemodellen för 2027.
* **Risk- och gapbild** – identifiera tekniska, organisatoriska, juridiska och säkerhetsmässiga hinder som uppstår när flera aktörer använder samma miljö, exempelvis kring identitet, behörighet, ansvar, sekretessgränser, dataskydd, loggning, externa bidrag och support.

## Speglade repos och användningsfall

PoC:en ska använda spegling av befintliga publika kodförråd för att skapa realistiska förutsättningar för test och utvärdering. Det innebär att projektens originalkod ligger kvar i sin befintliga GitHub- eller GitLab-miljö. PoC-instansen blir en separat testmiljö och speglingen innebär därför inte någon permanent flytt eller migration.

Speglingen gör det möjligt att testa hur en gemensam kodplattform kan fungera tillsammans med myndigheternas befintliga utvecklingsmiljöer och arbetssätt. Samtidigt kan deltagande projekt använda PoC-miljön för att pröva exempelvis samutveckling, mottagande av bidrag, CI/CD och säkerhetskontroller.

### Speglingsmodellen
* Beslut per projekt. För varje deltagande projekt bestäms hur speglingen ska genomföras. Som utgångspunkt används enkelriktad spegling från projektets originalplats till PoC-instansen. Tvåvägsspegling kan prövas för enstaka projekt om det finns ett tydligt behov och en hanterbar process.
* Originalet ligger kvar. PoC-instansen ersätter inte projektets befintliga kodvärd. Originalet fortsätter att vara projektets ordinarie källa under PoC:en.
* Tydlig märkning. Speglade repos märks tydligt som speglingar och innehåller en länk till originalplatsen samt information om PoC:ens syfte och att testmiljön kan avvecklas.
* Avvecklingsbart. Eftersom PoC-instansen inte är den permanenta källan ska speglade repos kunna tas bort när PoC:en avslutas utan att påverka originalprojektet.

## Autentisering och åtkomster 
* PoC:en använder två parallella autentiseringsspår snarare än full federerad IAM mot varje deltagande myndighets. EFOS-användare loggar in som vanligt, de utan får använda OTP-lösning
* I PoC sker och tillgången från Internet per vitlista, ie de IP som används för att komma åt tjänsten får delges. I skarp drift 2027 är  tjänsten öppen för alla att läsa kod (full funktionalitet kräver offentlig förvaltnings medlemskap alt  aktivt konto, ej anonymt). Orsaken är att en allmän öppning (under PoC) också kommer att kräva mer resurser och tid lagda på skydd.
* På Forgejo får deltagande myndighet ett eget “organisation”-utrymme och administrerar sina egna projekt och team.
* Användare ska komma åt Forgejo på de standardiserade sätt som man brukar kunna komma åt en sådan kodasamverkansplattformapplikation (se arkitekturbild, gränssnitt mot applikation). Användare ska kunna:
> * Använda rest-API över https
> * Webgränssnitt/Applikation över HTTPS
> * Utföra standardoperationer som Git clone och push över SSH till kodförråd
> * Undvika att tillåta Git Push över https,  osäkert då användaren då behöver ange lösen m.m. Vi ska jobba med ssh-nycklar här.
> * Det gäller under PoC och även in en framtida eventuell tjänst.
* Under PoC behöver också devops-ansvarig från nära samarbetespartner Digg, Trafikverket ha ett konto på runner-maskin (ej root) för att kunna ändra konfiguration och felsöka runner-applikationen, utan att behöva beställa av FK och belasta FK konstant. Denna del är endast giltig under PoC. I en riktig tjänst 

# Säkerhet och drift under PoC
* **Säkerhetsnivå.** PoC-miljön ska ha tillräcklig säkerhet för att utvärderingen ska vara meningsfull, men omfattas inte av produktionskrav. Säkerhetsramverket i Rapport 1.0.0, Bilaga B – med referenser till ISO 27001, OWASP, OpenSSF och OpenChain – används som referens för utvärderingen, inte som certifierings- eller efterlevnadskrav under PoC:en.
* **Drift.** PoC-miljön följer samma driftvillkor som övriga FKIT-testmiljöer. Omstarter och underhåll genomförs på kontorstid och planeras utifrån driftorganisationens förutsättningar.
* **Sårbarhetshantering.** Forgejo och runners patchas inom rimlig tid, utan ett skarpt SLA. CVE-bevakning och faktiska åtgärdstider dokumenteras och används som underlag i utvärderingen.
* **Backup.** Respektive kodförrådsägare ansvarar för att kod och annan relevant data är säkrad. PoC:en prövar inte en gemensam backupmodell.
* **Loggning.** Åtgärder i Git-data, ärenden, kodbidrag och administration loggas med Forgejos inbyggda loggning. Loggar sparas under PoC-perioden och kan användas som utvärderingsunderlag.
* **Hemligheter.** Secrets hanteras med Forgejos inbyggda funktioner på repo- och organisationsnivå.
* **Säkra CI/CD-pipelines.** Säkra och återanvändbara pipelines är en central del av PoC:en. Digg tar fram referensmallar med bland annat SAST/SCA, signering, hemlighetshantering, branch protection och obligatorisk kodgranskning, med relevanta kontroller och verktyg från OWASP, OpenSSF och OpenChain.

## Avgränsning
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

Vi vänder oss i första hand till de myndigheter och kommuner som delar kod i EU Open Source Solutions Catalogue och/ eller har Ena-byggstenar licensierade med en open source-licens. Eftersom detta är en teknisk PoC är det en målgrupp som är relativt enkel att onboarda och som redan har erfarenhet av öppna projekt. Alla ska naturligtvis få insyn i arbetet och komma med input.

Berörda aktörer har relevant insyn och administratörsbehörighet – PoC:en ska just pröva hur ansvar och roller kan fördelas i en framtida gemensam tjänst.

## Tillkommande myndigheter under PoC:en

PoC:en kommer under hösten ta emot inspel från fler myndigheter som vill bidra med användningsfall, behov eller erfarenheter. Arbetsgruppen bedömer tillsammans hur tillkommande bidrag kan tas om hand inom PoC:ens avgränsning och planering. På så sätt kan erfarenheter från fler myndigheter bidra till utvärderingen, samtidigt som PoC:ens genomförande och fokus bibehålls.

# Tidplan och milstolpar
De tekniska delarna av PoC:en kan i regel prövas snabbare än de organisatoriska och tjänstemässiga förmågor som krävs för en skarp gemensam tjänst. Tidplan och milstolpar kan därför komma att justeras under arbetets gång när nya erfarenheter och behov identifieras.

Målsättningen är att sammanställa resultat och rekommendationer i en rapport vid årsskiftet 2026/2027. Vissa förmågor, särskilt kopplade till drift, support, förvaltning och myndighetssamverkan, kan dock behöva prövas och utvecklas vidare under Q1 2027.

Datum | Milstolpe | Möte | Deltagare | Syfte / resultat
-- | -- | -- | -- | --
21-aug | M0 – PoC startad | Startmöte | PoC-team | Fastställa scope, mål, roller,   pilotprojekt, testfall, arbetssätt och utvärderingskriterier.
17-sep | M1 – Första labbmiljön etablerad | Teknisk avstämning | PoC-team | Verifiera att den första labbmiljön (Trafikverket) är etablerad och att grundläggande funktioner för repo, åtkomst   och kodspegling fungerar.
24-sep | M2 – Onboarding och första   användning | Myndighetsträff på Arbetsförmedlingen | Tekniska representanter,   och  ansvariga | Gemensam genomgång av   anslutning, onboarding, repospegling och arbetssätt i Forgejo. Säkerställa   att deltagande myndigheter kan komma igång.
25-sep | M3 – Gemensam testmiljö etablerad | Teknisk avstämning | PoC-team | Verifiera att testmiljön hos   Försäkringskassan är etablerad och att den tekniska grundplattformen är redo   för fortsatt testning.
27-okt | M4 – Första testresultat | Erfarenhets- och frågemöte | PoC-team + deltagande   myndigheter | Samla erfarenheter från de   första testerna. Identifiera hinder, behov och frågor som behöver fördjupas   under resten av PoC:en.
23-nov | M5 – Lägesbild och strategisk dialog  |workshop via NOSAD| Myndigheter och kommunder | Presentera vad PoC:en hittills   visar om teknik, säkerhet, drift, arbetssätt och myndighetssamverkan.   Diskutera möjliga vägar framåt 2027.
14-dec ? | M6 – Resultat och gap | Resultat- och gapworkshop | PoC-team + myndigheternas   representanter | Bedöma resultaten mot   utvärderingskriterierna och identifiera kvarstående tekniska,   organisatoriska, juridiska och tjänstemässiga gap. 
Dec/jan | M7 – Slutsatser och   rekommendation | Slutrapportering | ENA + PoC-ledning + relevanta   representanter | Presentera samlad slutsats,   kvarstående gap och möjliga alternativ inför 2027. Skapa underlag för   fortsatt dialog och beslut – inte fatta själva 2027-beslutet.

# Möten
## Veckovisa arbetsgruppsmöten

Under hela PoC-perioden genomförs veckovisa arbetsmöten för att följa upp framdrift, lösa hinder och planera nästa steg. Varje möte följer en återkommande struktur:

* Status och framdrift 
* Test och utvärdering 
* Frågor, risker och hinder
* Nästa steg: vilka aktiviteter ska genomföras till nästa möte?

## Ytterligare inbokade möten

* 9 september: Arbetsförmedlingen hostar CIO-nätverksträff tema Open source. [Genomfört]

* 17 september: fysiskt möte hos Trafikverket för milstolpe 1. Namn och orgmailadress senast 15 sept till Erik. [Genomfört]

* Ena-avstämning 20 november ersätts med event NOSAD-event på Internetstiftelsen den 23 november på temat digital rådighet. 


