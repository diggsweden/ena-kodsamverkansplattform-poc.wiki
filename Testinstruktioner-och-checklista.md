# Testinstruktioner och checklista – Forgejo PoC
## Syfte

Syftet med testningen är att få en praktisk bild av hur Forgejo fungerar som plattform för samverkan kring öppen källkod mellan offentliga organisationer.

Testa utifrån era egna projekt och arbetssätt. Alla punkter behöver inte vara relevanta för alla projekt. Det är lika viktigt att dokumentera sådant som inte fungerar, är oklart eller kräver manuella steg som sådant som fungerar.

## Så genomför ni testningen
* Använd ett verkligt eller representativt repository. 
* Testa gärna med användare från olika organisationer.
* Testa både webbgränssnittet och Git-klienten, exempelvis Git via SSH.
* Testa hela arbetsflöden, exempelvis klona → branch → push → pull request → kodgranskning → godkännande → merge.
* Testa behörigheter och roller där det är relevant.

Vid spegling: testa vad som händer med historik, branches, tags, ändringar och konflikter.
Dokumentera manuella steg, oklarheter, fel och behov av stöd.
Ange gärna vilken miljö, konfiguration och typ av användare som använts när det påverkar resultatet.
Resultat

Använd följande status:

🟢 Fungerar – fungerar enligt förväntan
🟡 Behöver utvecklas – fungerar delvis, kräver workaround eller behöver utredas
🔴 Fungerar inte – fungerar inte eller kan inte genomföras

## 1. Åtkomst och inloggning

Testa hur åtkomst och behörigheter fungerar för både läsare och bidragsgivare.

 * Kontrollera att alla kan läsa publika repositories.
*  Kontrollera att kod kan läsas och klonas utan inloggning.
*  Kontrollera att ändringar inte kan göras direkt i huvudbranch.
*  Kontrollera att ändringar sker genom pull request.
*  Testa att skapa en pull request från en branch.
*  Testa kodgranskning av en pull request.
*  Testa att endast behöriga maintainers kan godkänna och merga.
*  Testa branch protection och krav på godkännande.
*  Kontrollera vad som kräver inloggning, exempelvis att bidra med kod och kommentera.
*  Testa Git clone och push via SSH för behöriga användare.

Dokumentera: eventuella problem med inloggning, behörigheter eller gränsen mellan publik läsning och behörigt bidrag.

## 2. Grundläggande utvecklingsflöde

Genomför ett komplett utvecklingsflöde i ett repository.

 * Klona ett repository.
*  Skapa en branch.
*  Pusha kod.
*  Skapa en pull request.
*  Granska kod.
*  Kommentera och föreslå ändringar.
*  Slå samman pull request.
*  Testa branch protection.

Dokumentera: om flödet är begripligt och om det finns steg som kräver manuell hantering eller särskild kunskap.

## 3. Samutveckling mellan myndigheter

Testa ett kodbidrag över organisationsgränsen.

 * Låt en användare från en annan myndighet bidra till ett repository.
*  Kontrollera att användaren kan bidra utan direkt skrivbehörighet till huvudbranch.
*  Genomför ett kodbidrag över organisationsgränsen.
*  Genomför kodgranskning över organisationsgränsen.
*  Testa rollerna repositoryägare, maintainer och extern bidragsgivare.
*  Kontrollera att behörigheterna fungerar som avsett.
*  Dokumentera vad som är oklart i arbetssätt och ansvar.

Dokumentera särskilt: vad som fungerar mellan organisationerna och var ansvar, behörigheter eller arbetssätt blir otydliga.

4. Enkelriktad spegling

Testa spegling mellan Forgejo och en extern Git-plattform.

 * Spegla ett publikt GitHub- eller GitLab-repository till Forgejo.
*  Kontrollera historik, branches och tags.
*  Ändra originalet och kontrollera att ändringen speglas till Forgejo.
*  Kontrollera att originalet är tydligt länkat från den speglade versionen.
*  Testa att arbeta vidare med det speglade repot.
*  Testa att avveckla speglingen utan att påverka originalet.

Dokumentera: hur speglingen startas, hur ändringar hanteras och vilka manuella steg som krävs.

5. Dubbelriktad spegling

Testa ett scenario där ändringar kan göras i båda miljöerna.

 * Spegla ett repository från GitHub/GitLab till Forgejo.
*  Gör en ändring i Forgejo.
*  Kontrollera att ändringen kan speglas tillbaka till originalmiljön.
*  Testa kodgranskning och merge i flödet.
*  Gör samtidiga ändringar i båda miljöerna.
*  Testa hur konflikter hanteras.
*  Testa hur branches och tags hanteras.
*  Kontrollera hur det framgår vilket repository som är källa.
*  Dokumentera vilka begränsningar eller manuella steg som krävs.

Dokumentera särskilt: vad som händer när båda miljöerna ändras samtidigt och hur konflikter behöver hanteras.

6. CI/CD och säker utveckling

Testa de delar av CI/CD-flödet som är relevanta för projektet.

 * Kör en enkel CI/CD-pipeline.
*  Kör automatiserade tester.
*  Testa SAST.
*  Testa SCA/dependency scanning.
*  Testa branch protection.
*  Testa secrets.
*  Testa signering.
*  Testa artefakter.
*  Testa paket- och containerregister.
*  Testa pipeline på de tillgängliga runners.

Dokumentera: vilka funktioner som fungerar direkt, vilka som kräver konfiguration och vilka verktyg eller manuella steg som behövs.

7. Pages och publicering

Testa publicering av projektets resultat.

*  Publicera en projektsida med Forgejo Pages.
*  Kontrollera åtkomst till sidan.
*  Publicera och hämta ett paket.
*  Publicera och hämta en container image.

Dokumentera: hur publiceringen går till och om det finns begränsningar kring åtkomst eller distribution.

8. Säkerhet och spårbarhet

Testa om aktiviteter och säkerhetshändelser går att följa upp.

*  Kontrollera att aktiviteter loggas.
*  Kontrollera vad som går att följa i loggarna.
*  Testa behörighetsgränser mellan organisationer.
*  Testa secrets på repo- och organisationsnivå.
*  Testa ett scenario med felaktig eller otillräcklig behörighet.
*  Testa hantering av sårbarheter/CVE:er.
*  Dokumentera faktiska patchnings- och åtgärdstider.

Dokumentera: vilken spårbarhet som finns och vad som behöver kompletteras för att stödja säker förvaltning.

9. Drift och användbarhet

Bedöm hur plattformen fungerar i praktisk användning.

*  Bedöm hur enkelt det är att komma igång.
*  Bedöm hur begripligt gränssnittet är.
*  Testa stabilitet vid normal användning.
*  Mät byggtider.
*  Mät eventuell kötid på runners.
*  Testa vad som händer vid omstart/underhåll.
*  Testa felsökning och felhantering.
*  Dokumentera vilket stöd användarna behöver.

Dokumentera: sådant som påverkar den praktiska användningen, exempelvis prestanda, stabilitet, felsökning och behov av användarstöd.

## 10. Dokumentera resultatet

För varje genomfört test, dokumentera kort:

Vad testade vi?
Beskriv testet och gärna vilket repository eller scenario som användes.

Hur gick det?
🟢 Fungerar · 🟡 Behöver utvecklas · 🔴 Fungerar inte

Vad fungerade inte eller var oklart?
Beskriv problem, begränsningar eller oklarheter.

Krävs manuella steg eller särskilt stöd?
Beskriv workaround, konfiguration eller stöd från driftorganisationen.

Vad behöver lösas inför en eventuell gemensam tjänst?
Beskriv sådant som behöver utvecklas, förtydligas eller beslutas.

**Viktigt**

Testresultaten behöver inte vara omfattande. Konkreta erfarenheter från faktiska testfall är mer värdefulla än generella omdömen. Målet är att identifiera vilka tekniska funktioner och arbetssätt som fungerar för samverkan mellan organisationer och vilka förutsättningar som behöver finnas för en eventuell gemensam tjänst.


