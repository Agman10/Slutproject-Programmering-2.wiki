Slutprojectet för programmering 2

Arbetsprocessen:
hittas i readme.md

Algoritmbeskrivning:
ska göras i draw.io

Systembeskrivning: 
Börja med att starta en inloggning där man skapar sin användare eller bara logga in genom att skriva ner sitt användarnamn och lösenord. då loggas man in och då skapas en användare, om man redan har en användare så loggas man in men det läggs inte till någon ny användare på databasen. Om användarnamnet redan finns så medelas det.

lösning:


Planer och loggbok: 
på view så ska medelandet visas som kommer från databasen, på message så ska input man skriver in på databasen

05-04-2019: har lagg till tables på databasen. 
User: username, password, userid
Message: username, message

12-04-2019 på table message så är username och message på typ varchar(255) för att det är text int är siffror.

19-04-2019 på table User så är username och password varchar(255). id är primary och typ är int(11). Extra är på auto_increment.

26-04-2019 har laggt till server java fil och börjat proggrammera.

Tester: gå in på min prggrameringsmapp och gå in på out > production > Slutproject Programmering 2 öppna 2 cmd och på ena så skrivs java Client och på andra java Server då kommer man kunna skriva ett medelande och sedan skicka till servern och då skriv den ut där.

Discussion:
Programmet blev inte hellt klart tyvär den skickar inte till databasen men det går att ta från på database.java
