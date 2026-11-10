**Deltagare:** Anton W, Pelle H, Maria D, Erik C

**Antecknar:** Maria 

Diskussioner:	

**Risk för scope creep? **

* Vi testar funktionalitet av exempelvis sårbarhetsscanningar mm i Trafikverkets miljöer, men finns det förväntningar på att alla features ska in i FKs POC? 
* Det som står på wikisidan är fortfarande aktuellt kopplat till ambition och scope. 
* Sårbarhetsscanner är viktigt att få till.  
* Däremot är vi nu redo att dokumentera vad som ingår i FK lösning just, nu, vad som planeras under POC:en och vad som vi eventuellt behöver hantera utanför. Försäkringskassan dokumenterar och så diskuterar vi vid nästa möte.

**Hur bedömer en myndighet vad som ska utgöra en öppen källkods-produkt?**

* Digg har en policy, men det finns behov av att följa upp teamen så att det faktiskt finns open sourcelicenser på det som publiceras.
* Af har ännu ingen policy, men Maria Skickade ett arbetsdokument per mail där Af dokumenterat hur de gjort bedömningen att SDK ska vara öppen källkod. Bedömningen innehåller infoklassning, riskanalys och en basnivå på åtgärdslista.  Maria önska återkoppling på denna. 
* Behov av synk av issue/work items från GitLab 
* Forgejo har inte denna feature i grundutförandet, men det finns olika programvaror som hanterar detta. Josef kommer att undersöka detta i veckan. Diskussion om lösning på fredag.

**Statusgenomgång**
* Erik C har arbetat med att inlogg ska kunna ske via EFOS-kort. Planeras vara tillgängligt nästa tisdag. 
* Mail från Mattias:  Testat att spegla Ett av Försäkringskassans Github-repon till organisationen ”FK” i POC-miljö. Mattias planerar att sätta upp ett eget repository på Fk Github för att spegla och göra lite mer tester i.
* Mail från Sebastian och Erik: Trafikverket kan vara behjälpliga med att sätta upp Dependency-Track och med de öppningar som krävs för att den ska kunna hämta all sårbarhetsdata. Erbjuder även Erbjuder att dela Helm- och Kustomize-konfiguration.
Nedan listas CVE-källor.
* https://nvd.nist.gov/
* https://epss.cyentia.com/
* https://osv-vulnerabilities.storage.googleapis.com/
* [https://*.osv.dev](https://%2A.osv.dev/)
* [https://*.github.com](https://%2A.github.com/)
* https://registry.npmjs.org/
* https://crates.io/
* https://proxy.golang.org/
* https://repo1.maven.org/
* https://api.nuget.org/
* https://pypi.org/
* https://www.cisa.gov/
* https://raw.githubusercontent.com/