# Testinstruktioner och checklista – Forgejo PoC
[Ett första utkast - endast förslag]

# Förslag 1 Checklista som användarfall
Användarfall: Myndighet speglar sitt öppna repository till Forgejo
Syfte: Göra myndighetens befintliga öppna kod tillgänglig via Forgejo utan att flytta utveckling och förvaltning från originalplattformen.

Scenario och testpunkter
1. Spegla repository – Myndigheten konfigurerar spegling från GitHub eller GitLab till Forgejo. Kod, historik, branches och tags ska följa med och uppdateras.
2. Tillgängliggöra kod – Allmänheten ska kunna läsa och klona koden utan inloggning. Originalrepo, licens och instruktioner för att bidra ska vara tydliga.
3. Hantera kodbidrag – Användare ska kunna föreslå ändringar via originalplattformens ordinarie arbetsflöde. Granskning och merge sker där, och accepterade ändringar speglas till Forgejo.
4. Hantera fel – Myndigheten ska kunna upptäcka och felsöka misslyckad eller fördröjd spegling.
5. Säkerställa säkerhet och spårbarhet – Endast avsett publikt innehåll ska exponeras. Det ska gå att följa upp speglingsstatus och relevanta händelser.
6. Bedöma vidare funktionalitet – Undersök behovet av dubbelriktad spegling, CI/CD, automatiserade tester och andra utvecklingsverktyg.
Resultat: Underlag för att bedöma om Forgejo fungerar som kompletterande plattform för att tillgängliggöra myndighetens öppna kod, samt vilka tekniska och organisatoriska förutsättningar som krävs.

Användarfall: Myndighet dubbelriktar spegling av repository mellan Forgejo och GitHub/GitLab

Syfte: Undersöka om ett repository kan speglas i båda riktningarna mellan myndighetens befintliga Git-plattform och Forgejo, så att ändringar i båda miljöerna kan hanteras.

Scenario och testpunkter
1. Konfigurera dubbelriktad spegling – Myndigheten kopplar ihop ett repository i Forgejo med motsvarande repository i GitHub eller GitLab.
2. Spegla ändringar – Gör ändringar i respektive plattform och kontrollera att de överförs korrekt, inklusive historik, branches och tags.
3. Hantera kodbidrag – Testa hur kodgranskning och pull requests hanteras när ändringar initieras i olika plattformar.
4. Hantera samtidiga ändringar – Gör ändringar i båda miljöerna och undersök hur konflikter upptäcks och löses.
5. Säkerställa spårbarhet – Kontrollera att ändringarnas ursprung är tydligt och att det går att avgöra vilken version som gäller.
6. Hantera fel – Testa hur misslyckad spegling upptäcks, felsöks och återställs.
Resultat: Underlag för att bedöma om dubbelriktad spegling fungerar tekniskt och organisatoriskt, vilka begränsningar som finns och hur kodgranskning, konflikthantering och ansvar bör utformas.


# Förslag 2 Checklista per funktion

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

## 4. Enkelriktad spegling

Testa spegling mellan Forgejo och en extern Git-plattform.

 * Spegla ett publikt GitHub- eller GitLab-repository till Forgejo.
*  Kontrollera historik, branches och tags.
*  Ändra originalet och kontrollera att ändringen speglas till Forgejo.
*  Kontrollera att originalet är tydligt länkat från den speglade versionen.
*  Testa att arbeta vidare med det speglade repot.
*  Testa att avveckla speglingen utan att påverka originalet.

Dokumentera: hur speglingen startas, hur ändringar hanteras och vilka manuella steg som krävs.

## 5. Dubbelriktad spegling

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

## 6. CI/CD och säker utveckling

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

## 7. Pages och publicering

Testa publicering av projektets resultat.

*  Publicera en projektsida med Forgejo Pages.
*  Kontrollera åtkomst till sidan.
*  Publicera och hämta ett paket.
*  Publicera och hämta en container image.

Dokumentera: hur publiceringen går till och om det finns begränsningar kring åtkomst eller distribution.

## 8. Säkerhet och spårbarhet

Testa om aktiviteter och säkerhetshändelser går att följa upp.

*  Kontrollera att aktiviteter loggas.
*  Kontrollera vad som går att följa i loggarna.
*  Testa behörighetsgränser mellan organisationer.
*  Testa secrets på repo- och organisationsnivå.
*  Testa ett scenario med felaktig eller otillräcklig behörighet.
*  Testa hantering av sårbarheter/CVE:er.
*  Dokumentera faktiska patchnings- och åtgärdstider.

Dokumentera: vilken spårbarhet som finns och vad som behöver kompletteras för att stödja säker förvaltning.

## 9. Drift och användbarhet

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



