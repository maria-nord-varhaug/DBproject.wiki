1. Opprett ny database i MySQL (kjør script)
2. Sjekk at den fungerer (SHOW TABLES;)
3. Skriv også inn følgende: 

    ~~~~
     CREATE USER 'java'@'localhost' IDENTIFIED BY '123'; 
     GRANT ALL PRIVILEGES ON * . * TO 'java'@'localhost';
    ~~~~

Dette så vi kan bruke samme brukernavn og passord på databasen selv om vi har forskjellig root passord

4. Gå inn på [denne siden](https://dev.mysql.com/downloads/connector/j/) og:
    * Velg platform independent
    * Last ned zip-fil
    * extract zip-fil til en mappe på datamaskinen din (husk hvor du har lagt den!)
    * Åpne IntelliJ
    * Gå på File > Project Structure > Libraries 
    * Trykk på +-tegnet og finn frem til mappen du pakket ut ista, velg jar-filen, og trykk på OK

5. Test om dette fungerer ved å sjekke ut test/connection - branchen i IntelliJ og 
    * Gå inn på Ctrl.java
    * finn metoden som heter "insertIntoMachineTable", bytt ut "testerino.initialize(conn);" med "testerino.save(conn);"
    * Kjør Ctrl.java
    * Hvis dette fungerer, så skal maskintabellen i databasen nå ha en maskininstanse 👍 

