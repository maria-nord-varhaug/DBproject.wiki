## Hvordan fungerer DBConn?
DBConn er kort fortalt en klasse som oppretter en **tilkobling** mellom Java og MySQL. Det finnes en del innebygde metoder og klasser vi bruker her, da spesielt i klassen _Connection_. DBConn har kun én metode, connect, som oppretter denne tilkoblingen. For at dette skal fungere er vi avhengige av diverse andre faktorer: 
* At vi har en kjørende instans av en lokal database
* At passord og brukernavn til denne databasen er riktig
* At url-en til den kjørende instansen av den lokale databasen er riktig
* At vi har er driver 

Når vi har dette på plass, har vi en kobling til databasen. Denne _gjør_ absolutt ingenting av seg selv, men legger opp til at vi i andre klasser kan hente inn og skrive til databasen via DBConn. 

[Denne tråden fra stackoverflow](https://stackoverflow.com/questions/2839321/connect-java-to-a-mysql-database) hjalp veldig på forståelse og oppkobling

## Hva gjør ActiveDomainObject?

## Hvordan skriver vi til og henter fra databasen?
