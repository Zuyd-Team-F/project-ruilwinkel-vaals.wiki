# Standardisations
* Medewerker inherits page rights from User unless specified differently
* Admin inherits page rights from Medewerker unless specified differently

### How to code inherited page rights
Add this to the corresponding .cshtml file
```
@if(User.IsInRole("User") || User.IsInRole("Medewerker") || User.IsInRole("Admin"))
{
<Insert Html>
}
@if(User.IsInRole("Medewerker") || User.IsInRole("Admin"))
{
<Insert Html>
}
@if(User.IsInRole("Admin"))
{
<Insert Html>
}
```

# Navigation bar (Views>Shared>_Layout.cshtml)
* User
    * Home
    * Inventaris
    * Profiel
    * Uitloggen
* Medewerker
    * Ruilen
    * Registreren
* Admin
    * Gebruikers
    * Categories

# Inventaris (Views>Products)
* User
    * Overzicht (Index.cshtml)
    * Details (Details.cshtml)
* Medewerker, Admin
    * Productregistratie (Create.cshtml)
    * Bewerken (Edit.cshtml)
    * Verwijderen (Delete.cshtml)

# Ruilen (Views>LoanedProducts)
* User
    * Geen toegang

* Medewerker
    * Create new (Create.cshtml)
    * Verlengen (Edit.cshtml)
    * Details (Details.cshtml)
* Admin
    * Verwijderen (Delete.cshtml)

# Registreren
* User
    * Geen toegang
* Medewerker
    * Alle rechten
* Admin
    * Alle rechten