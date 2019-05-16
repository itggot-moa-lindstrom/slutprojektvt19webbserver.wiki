Datum: 2019-03-28
Gjort: Påbörjade projektet. Jag fixade inloggningsfunktionen och försökte fixa så att man kan redigera sin användarinformation. 
Problem: Redigeringen av användarinformationen fungerar inte. UPDATE-funktionen ville inte fungera, allt fungerar som det ska förrutom att det finns samma information som innan (alltså inte det man änndrade det till).
Nästa gång: Fixa UPDATE-funktionen, samt fortsätta på att kunna göra och se posts.

Datum: 2019-04-11
Gjort: Fixat problemet med UPDATE. Problemet var att det var params istället för sessions... Jag har också börjat på att man ska kunna skriva postsen och var man ska se dem. Jag la också till en table i databasen som postsen och informationen som är relaterad till dem ska ligga i.
Problem: Det tog ett tag att fixa UPDATE, men sedan flöt det på ganska bra. Jag hade också glömt hur man använda INNER JOIN, så detta fick jag söka upp och ta hjälp av kompisar med.
Nästa gång: Fortsätta koda så att man kan både skriva posts och se de posts som ligger uppe.

Datum: 2019-04-11 (2.0)
Gjort: Fortsatte koda efter lektionen och fixade så att man kan skriva posts.
Problem: Himla jobbigt och tog svinlång tid för att jag hade svårt att förstå mig på hur.
Nästa gång: Koppla posts till användaren som skriver det. Se till att postsen visas korrekt på post-sidan.

Datum: 2019-04-25
Gjort: Fixade så att postsen är kopplade till användaren som skriver dem. Detta ska senare användas för att de ska kunna ändra/ta bort posts. Alla posts ses nu också på post-sidan.
Problem: Hade ett problem med att endast titeln visades på post-sidan, inte texten. Detta fixade jag. Förstod inte riktigt hur jag skulle koppla postsen till användarna, men det är också fixat.
Nästa gång: Börja fixa edit- och deletefunktioner för postsen så att användarna kan ändra i sina egna posts. Kanske börja på likes om jag har tid.

Datum: 2019-05-02
Gjort: Började på att kunna edita posts. Man kan komma in på rätt post och skriva in vad man vill ändra titeln och texten till, men jag har inte hunnit fixa update-funktionen.
Problem: Jag började försöka skriva update-funktionen, men den hittar inte id. Det står bara /myside/ istället för myside/*id*
Nästa gång: Fixa problemet med id och fortsätt på update-funktionen. Kanske fixa like-funktion om jag hinner.


Datum: 2019-05-02 2.0
Gjort: Fortsastte koda efter lektionen och fixade id-problemet. Jag hade använt mig av postid istället för userid på ett ställe i app.rb, vilket fick hemsidan att få spasm och inte hitta id. Fixade (typ) like-funktionen. Man kan gilla, men det finns inget max-antal på hur mpnga gånger man kan gilla en post.
Problem: Update-funktionen för att redigera postsen fungerade inte på ett bra tag. Jag provade att klistra in koden i SQL och då fungerade det, men inte på hemsidan. Like-funktionen var också krånglig att förstå sig på. Det var mycket nytt som jag aldrig gjort tidigare (som att man kan ha två stycken queries i en rout). Jag förstod mig dock på det till slut, vilket var härligt.
Nästa gång: Fixa så att en användare endast kan gilla varje post en gång.

Datum: 2019-05-05
Gjort: Fixat så att en användare endast kan gilla en post en gång. Man kan gilla alla posts max en gång, vilket inte var fallet innan. Då kunde man gilla alla posts hur många gånger man ville.
Problem: Det tog en himla lång tid att fatta allt det. Först trodde jag inte att jag behövde göra det för att få en många till många relation, men där hade jag ju fel. Att komma på att jag var tvungen att använda mig av ".flatten" var inte heller solklart.
Nästa gång: Göra det David säger till att jag måste fixa (vilket kommer inkludera att dela upp app.rb i controller.rb och model.rb).

Datum: 2019-05-09
Gjort: Laddat ner Git och följt instruktionerna för dokumentationen. Dock inte börjat på den, utan börjat dela upp app.rb i controller.rb och model.rb istället då det kändes som en bättre idé än att börja på dokumentationen innan.
Problem: Jag har inte kommit så långt på uppdelningen, men jag förstår vad jag ska göra, samt hur jag ska göra det, så det kommer gå bättre nästa gång.
Nästa gång: Fortsätta på/göra klart uppdelningen och börja dokumentera.

Datum: 2019-05-16
Gjort: Fortsatte dela upp koden.
Problem: Massa felmeddelanden, samt att sidan bara inte ville fungera ibland utan att jag fick några felmeddelanden.
Nästa gång: Fortsätta med uppdelningen.

Datum:
Gjort:
Problem:
Nästa gång:

Datum:
Gjort:
Problem:
Nästa gång:
