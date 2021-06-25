# Standaardisaties
* Medewerker inherit rechten van User mits anders weergegeven
* Admin inherit rechten van Medewerker en User mits anders weergegeven

### Hoe worden rechten inherited?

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

* Medewerker

* Admin