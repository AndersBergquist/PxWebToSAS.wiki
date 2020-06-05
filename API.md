Instruktion
PxwebToSAS startas med kommandot
1.	packet.getData(url)
2.	packet.getData(url, libname)
3.	packet.getData(url, libname, tabell)
4.	packet.getData(url, maxCells, libname, tabell)

url är adressen till api. API:et till ett uttag finns längst ner på varje uttag från den statistiska databasen. Kopiera raden URL.
Celler är antalet celler som skall laddas ner för varje iteration av frågan, SCB:s statistiska databas har max 100 000. Default är 50 000 eftersom SCB börjat med 100 000 samtidigt som första versionen var klar och det fungerade inte riktigt vid tiden för publiceringen.
Libname är libname där datafilen lagras, eller skall lagras. Default är work. Tabell är namnet på tabellen, default är namnet i api.
Funktionen returnerar 1 om den hämtat data och 0 om den inte hämtat data.
