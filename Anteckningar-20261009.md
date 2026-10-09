Deltagare: Jesper Andersson (FK), Erik van Zwoll (Trafikverket), Pelle Hansen (FK), Josef Nordin (FK), Maria Dalhage (Af)

Antecknar: Maria Dalhage

**Diskussionspunkter**
* Åtkomst till internet för speglade repon.
* Checklista: https://github.com/diggsweden/ena-kodsamverkansplattform-poc/wiki/Testinstruktioner-och-checklista
* Tvåvägsspelglingspegling - Finns något att generiskt att stötta i?
* Webbinar i november. Vem kan anordna.

**Åtkomst till internet för speglade repon**

Försäkringskassan (FK) har beställt en brandväggsöppning mot GitLab.com för att Arbetsförmedlingen ska kunna spegla sina öppna repositories.

FK har haft svårt att möjliggöra åtkomst från dynamiska VPN-lösningar. Det påverkar kommuner som vill delta i PoC:en. Pelle kontaktar berörda kommuner för att undersöka om det går att hitta en enkel lösning. Om det inte går bokar vi ett uppföljningsmöte för att diskutera alternativen.

I den inledande PoC:en begränsas brandväggsöppningarna av FK:s interna riktlinjer. Om lösningen i stället tillhandahålls av exempelvis Digg eller den kommande Digitaliseringsmyndigheten kan förutsättningarna för en öppnare lösning se annorlunda ut.

Målet är att alla ska kunna läsa och använda koden samt använda ärendehantering (issues) och pull requests. På sikt diskuterades även behovet av inloggning med e-legitimation, exempelvis BankID, Freja eID, eIDAS och eduID via Sunet.

**Checklista**

Anton och Maria ser över checklistan för att korta och förenkla den genom att strukturera om den som användarfall med tillhörande user stories. En ny version skickas ut för diskussion nästa vecka.

**Dubbelriktad spegling**

Det finns behov av dubbelriktad spegling. En möjlig lösning är att sätta upp två instanser och konfigurera spegling mellan dem. 
Det skulle även kunna användas för att tillgängliggöra SBOM:ar och andra konfigurationsartefakter i en gemensam lösning. 

**Webbinar**

Maria undersöker möjligheten att använda Arbetsförmedlingens studio för ett webbinarium.

Ett alternativ är början av december, men eftersom hösten är kort och flera frågor sannolikt fortfarande är obesvarade i november lutar vi åt att genomföra webbinariet i januari 2027. I stället passar vi på att bjuda in till NOSAD:s event den 23 november. Vi återkommer till beslutet om en vecka.

**Övrigt**

Trafikverket planerar ett hackathon för att bygga en egen infrastruktur med enbart produkter baserade på öppen källkod. I samma diskussion bjöd 
Försäkringskassan in till ett erfarenhetsutbyte med Evroc.

Under tiden Maria skriver anteckningar inkommer ett mail från Josef Andersson (Digg) som inte kunde närvara. Han listar följande punkter som han vill få med till detta möte:

* Ej hunnit praktiskt testa och sätta upp varken hos TFV eller FK, men ska nu avsätta TID och fokus för detta nästa vecka. Beröm till FK som verkar ha fått go på SSH-frågan.
* Diskussioner om CADA, och som knyter ihop det mycket väl med KSPs rekommendationer om OSPO under Ena m.m
* Nämnde om vårt arbetet på EU-OSPO förra veckan och de kommer att vilja ha dragning.
* Bjuda in Erik mfl till elementskanalen!! Ska fixa nu direkt om ingen annan gjort.
