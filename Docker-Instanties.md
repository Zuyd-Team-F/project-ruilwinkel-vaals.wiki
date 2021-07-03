Op de productie VM zijn twee verschillende 'stacks'. Een stack betreft alle services omtrent de webapplicate (De database, database manager, een reverse proxy service & ten slotte de web app zelf). De andere stack betreft services ter monitoring van de web applicatie, voornamelijk Prometheus (een service die metrics ophaalt vanaf de web applicatie) en Grafana (een dashboard wat de verzamelde metrics van Prometheus in beeld brengt).

Om beheer gemakkelijker te maken is gekozen om portainer te draaien op de productie VM. Portainer biedt een web GUI voor een nette overzicht en beheer van docker. Niet kun je alleen containers zien, maar ook opgeslagen images, bestaande networks, stacks die gebruikt worden & nog meer.

Het beheer/overzicht van deze containers kan bereikt worden - mits je verbonden bent via de VPN - via [http://10.8.0.1:9000/](http://10.8.0.1:9000/). Vervolgens zal vereist van je worden om in te loggen. Deze gegevens zijn terug te vinden in de readme van de [secured files](https://github.com/Zuyd-Team-F/secured-files).

![portainer](https://github.com/Zuyd-Team-F/project-ruilwinkel-vaals/tree/development/wiki-files/portainer.PNG)