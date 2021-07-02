# Wat is CI/CD?
CI/CD is een methode voor het frequent leveren van applicaties naar klanten waarbij vrijwel alle stappen geautomatiseerd zijn. CI/CD wordt vaak gezien als een soort oplossing voor ontwikkelteams om "integration hell" te voorkomen.

### Het doel van CI/CD
Het uiteindelijke doel van CI/CD is dat code sneller en foutlozer terecht komt in een stabiele en hoogpresterende productieomgeving. Dit verhoogt de productiviteit van ontwikkelaars.

Door de hoge mate van automatisering in de gehele levenscyclus van een applicatie wordt CI/CD een essentieel onderdeel van organisaties die op de DevOps-manier werken. CI/CD wordt ook vaak gebruikt in teams die ontwikkelen met cloud-native technologie (denk hierbij aan bijvoorbeeld Docker containers).
***
## CI (Continuous Integration)
Het CI onderdeel van CI/CD (ook wel Continuous Integration) stelt ontwikkelaars in staat om code te contribueren en om samen te werken via een gedeelde codebase op een snelle manier. Zonder dit CI onderdeel bestaat het samenwerken tussen ontwikkelaars uit veel handmatige taken wanneer er nieuwe code geschreven is en moet worden toegevoegd aan een gedeelde repository.
***
## CD (Continuous Delivery/Deployment)
Het CD onderdeel van CI/CD refereert naar Continuous Delivery, of Continuous Deployment. Deze twee termen worden vaak door elkaar gebruikt, maar er zijn echter verschillen. In beide gevallen zijn ze ervoor verantwoordelijk voor een verdere levering van de code in de CI/CD pipeline.

### Continuous Delivery
Continuous Delivery betekent meestal dat een ontwikkelaar aanpassingen heeft gemaakt aan een applicatie, en dat deze aanpassingen ook getest zijn (op bijvoorbeeld bugs), en geüpload zijn via een code repository (bijvoorbeeld Github). Vanuit deze plek is de code klaar om in de productieomgeving te komen, maar het daadwerkelijk implementeren van de code is vaak nog een handmatige handeling door een systeemexpert (een soort review).

Bij Continuous Delivery is het doel om vooral snel en zo foutloos mogelijke code te leveren die klaar is voor de productieomgeving.

### Continuous Deployment
Bij Continuous Deployment komt er geen systeemexpert meer kijken, omdat de code automatisch in de productie-omgeving wordt geïmplementeerd zodra de ontwikkelaar de code ‘releaset’. Wel worden er eerst automatische tests en controles uitgevoerd om er zeker van te zijn dat er niets stuk gaat bij deployment.

Het voordeel van Continuous Deployment is dat de code rechtstreeks naar het eindproduct gaat (de software), waardoor ontwikkelaars er een enorme snelheidswinst mee kunnen behalen. De organisatie is hierdoor in staat om sneller software te leveren dan bijvoorbeeld een concurrent.
***
## Uiteindelijke werking van CI/CD
Bij de ontwikkeling van moderne applicaties zijn vaak meerdere ontwikkelaars tegelijkertijd bezig met de ontwikkeling van een applicatie.

Door CI toe te passen hoeven er geen speciale "merge days" meer te zijn, omdat het committen van code frequent of dus continu kan gebeuren. Alle wijzigingen die de ontwikkelaar heeft doorgevoerd worden door automatisch gecheckt om er zeker van te zijn dat de nieuwe code de applicatie niet stukmaakt. Als er een fout wordt ontdekt dan is het vaak eenvoudiger om op te lossen, omdat CI-software goed aantoont waar de fout zit. Hierdoor zijn zelfs kleine stukken code toe te voegen.

Bij Continuous Delivery wordt de geleverde code in de repository nogmaals gecheckt en op aanvullende zaken gecheckt voor de productie-omgeving. Denk aan de impact van de nieuwe code op het vlak van prestaties en stabiliteit in de productie-omgeving. Net als bij CI worden er diverse tests uitgevoerd en wordt er bij fouten automatisch aangetoond waar deze zitten.

Continuous Deployment is de laatste fase van CI/CD. Omdat de code zonder menselijke tussenkomst direct naar de productie-omgeving gaat, is het belangrijk dat de automatische tests goed ontworpen zijn.
***
## Github Actions
Wij hebben gekozen om de CI/CD pipeline te realiseren middels Github Actions. Via Github Actions kunnen wij als projectgroep direct de CI/CD workflows aanmaken binnen onze repository. Github biedt hierbij een uitgebreide documentatie bij, die duidelijk aangeeft hoe je dit precies kunt realiseren binnen je eigen repository.