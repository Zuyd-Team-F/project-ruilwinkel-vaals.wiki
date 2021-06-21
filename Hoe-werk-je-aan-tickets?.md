Het werken aan een functionaliteit is altijd in een branch. Deze branch is waar alle commits naartoe gaan. 

Werk je dus aan een functionaliteit? Doe dit in de juiste branch. 

Nadat je hebt gekeken en getest of je code werkt, commit je deze. 

Vervolgens maak je een _Pull Request_ aan, van de branch van je functionaliteit naar de branch _'development'_. 

Hierna start GitHub de volgende acties op de CI pipeline: 
* Start local Ubuntu omgeving (_GitHub Action Worker_)
* Dependencies worden automatisch geladen (_DOT.NET Framework_)
* SQL Server deploy (_Docker, binnen GitHub Action Worker_)
* Restore Dependencies vanuit project (_Solution File_)
* Build application


> Indien alles succesvol, worden de unit-tests en intergration tests automatisch gestart. 
>
> Rapporten hiervan staan in de [readme.md](https://github.com/Zuyd-Team-F/project-ruilwinkel-vaals#readme) van _development_

Code wordt vervolgens in de PR gereviewd door andere leden van het team (minstens 1). Als deze de code goedkeuren, kan deze PR gesloten wordt door middel van een merge naar _development_, *door de persoon die de PR heeft aangemaakt!*