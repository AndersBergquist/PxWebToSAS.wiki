Funktionen installeras genom att koden i filen pxweb_installation.sas körs. Överst i filen sätts en makrovariabel, %let prgLib=WORK; Den styr i vilket sas-bibliotek, libname, som programmet sparas i. Default sparas den i work och försvinner när sas sessionen avslutas.
Genom att spara den i ett annat lib, till exempel SASUSER, kan funktionen åberopas från alla sas-program som skrivs.

