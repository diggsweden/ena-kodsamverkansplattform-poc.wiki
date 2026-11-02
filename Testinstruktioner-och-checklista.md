# Testinstruktioner och checklista – Forgejo PoC
[Ett första utkast - endast förslag]


## Användarfall 1: Spegla ett öppet repository från GitHub eller GitLab till Forgejo

### Syfte
Undersöka hur en myndighet kan göra sitt befintliga öppna repository tillgängligt via Forgejo, samtidigt som utveckling och förvaltning fortsätter på originalplattformen.

# ## Scenario och testpunkter

* A1: Konfigurera spegling – Ställ in spegling från GitHub eller GitLab till Forgejo. Kontrollera att kod, historik, grenar och taggar överförs och hålls uppdaterade.

* A2: Göra koden tillgänglig – Kontrollera att allmänheten kan läsa och klona repositoryt utan att logga in. Säkerställ att länken till originalet, licensen och instruktioner för att bidra är tydliga.

* A3: Ta emot kodbidrag – Kontrollera att användare kan föreslå ändringar via originalplattformens ordinarie arbetsflöde och att granskning och sammanslagning sker där. Bekräfta att accepterade ändringar sedan speglas till Forgejo.

* A4: Upptäcka och hantera fel – Undersök hur myndigheten upptäcker och felsöker misslyckad eller fördröjd spegling.

* A5: Säkerhet och spårbarhet – Kontrollera att bara avsett publikt innehåll exponeras och att speglingsstatus och relevanta händelser går att följa upp.

* A6: Bedöma behov av fler funktioner – Undersök behovet av dubbelriktad spegling, CI/CD, automatiserade tester och andra utvecklingsverktyg.

### Resultat
Underlag för att bedöma om Forgejo fungerar som en kompletterande plattform för att tillgängliggöra myndighetens öppna kod och vilka tekniska och organisatoriska förutsättningar som krävs.

## Användarfall 2: Spegla ett repository i båda riktningarna mellan Forgejo och GitHub eller GitLab

### Syfte
Undersöka om ändringar kan speglas i båda riktningarna mellan Forgejo och myndighetens befintliga Git-plattform, och hur utveckling kan hanteras när ändringar görs i båda miljöerna.

### Scenario och testpunkter

* B1: Konfigurera dubbelriktad spegling – Koppla ihop ett repository i Forgejo med motsvarande repository i GitHub eller GitLab.

* B2: Överföra ändringar – Gör ändringar på respektive plattform. Kontrollera att de överförs korrekt, inklusive historik, grenar och taggar.

* B3: Hantera kodbidrag – Testa hur kodgranskning och pull requests fungerar när ändringar föreslås från olika plattformar.

* B4:Hantera samtidiga ändringar – Gör ändringar i båda miljöerna och undersök hur konflikter upptäcks och löses.

* B5: Säkerställa spårbarhet – Kontrollera att ändringarnas ursprung går att följa och att det är tydligt vilken version som gäller.

* B6: Hantera fel – Testa hur misslyckad spegling upptäcks, felsöks och återställs.

### Resultat
Underlag för att bedöma om dubbelriktad spegling fungerar tekniskt och organisatoriskt, vilka begränsningar som finns och hur kodgranskning, konflikthantering och ansvar behöver utformas.

