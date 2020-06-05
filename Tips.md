Tips
Om en hämtad tabell sparas i ett permanent sas-bibliotek hämtas endast nya data nästa gång funktionen körs. Finns inga uppdateringar skrivs det ut i loggen och 0 returneras.
Detta är användbart om funktionen används i en ETL-process. Det går då att kontrollera om det finns uppdateringar utan att hämta data som finns i databasen. Det finns en demo-fil som visar hur returkoden kan omvandlas till ett makro för att trigga villkorliga körningar i till exempel SAS DI-studio.

