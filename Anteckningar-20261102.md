
**Deltagare:** Maria Dalhage (Af), Micke Nordin (Sunet), Anton Wiklund (Af), Josef Andersson (Digg), Jesper (Fk), Erik van Zwoll (Trafikverket), Josef (Fk), Pelle Hanes (Fk), Mattias B (Fk), Erik Cederlund (Fk)


**Statusuppdatering**
 
Testmiljö hos Fk. Är tillgänglig.
* Sedan 2 november ska det gå att logga in från GitLab, GitHub och Codeberg. Arbetsförmedlingen har bekräftat åtkomst. 
* Pelle (Fk): Har inte fått svar från kommunerna gällande åtkomst, så Maria kontaktar dem.
* Maria skickar ut ett mail och berättar att nu funkar POC-mijön. De som vill få åtkomst skickar mailadress och namn. Därefter skcikas dessa vidare till Pelle på Fk. 

Josef (Digg): Har utvecklat en återanvändbar CI-byggpipeline för flera kodplattformar för att erbjuda automatiska byggen och tester av kod.
[diggsweden/forge-ci: A reusable CI build pipe for multiple forges. Secure, opinionated, configurable, ease of use. PoC](https://github.com/diggsweden/forge-ci)

Micke (Sunet) har tagit fram en PoC för AI-stödd kodgranskning i sin Forgejo-instans. Den använder lokal inferens för att undersöka hur en bot kan ge stöd vid granskning av kodändringar
https://platform.sunet.se/SUNET/forgejo-review-bot 

Erik (Trafikverket): Trafikverket har i sin labbmiljö testat Dependency-Track tillsammans med Forgejo. Flödet analyserar repositoryn, genererar SBOM:er och skickar dem till Dependency-Track för jämförelse mot kända CVE:er. Sårbarheter rapporteras som ärenden i Forgejo.

Fågor som diskuserades kring säkerhet: Var ska känsliga fynd rapporteras? Finns möjligheter att rapportera risker som inte är öppna?
För rapportering av säkerhetsärenden finns det inte funktionsstöd i Forgejo. Vi hantera det genom riktlinjer vardera kodförråds "security.md". Läs mer här:
* [The Basics of Issue Tracking | Forgejo – Beyond coding. We forge.](https://forgejo.org/docs/latest/user/getting-started/issue-tracking-basics/#security-bugs)
* [#142 - [FEAT] Secure reporting of security issues - forgejo/forgejo - Codeberg.org](https://codeberg.org/forgejo/forgejo/issues/142)

Anton: En automatisk CI check att "security.md" finns i varje kodförråd kan vara en bra ide.

**Omvärldsbevakning**

Micke och Josef deltog den 29 oktober på ett europeiskt erfarenhetsutbyte om kodplattformar för offentlig sektor, National Forges, annordnat av Nederländerna. Syftet är att dela erfarenheter och diskutera federering – hur plattformar som Forgejo och GitLab kan samarbeta. En Matrix-kanal har startats för frågan. Nästa tillfälle är 10 november.

Länk till mer info: https://open-source-ecosystem.codeberg.page/opencode-forges/