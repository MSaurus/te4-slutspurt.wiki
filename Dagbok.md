# Vad jag gör dag för dag
Här är en dagbok om mitt slutprojekt

## Tisdag 23 april
Jag har börjat kolla lite på hur Sinatra fungerar och startat en enkel applikation. Har även fått min applikation att connecta till Postgres. Ska väl börja komma igång på riktigt nu med den riktiga applikationen som ska vara en lätt blog sida. 

Det svåra är hur jag ska strukturera upp mina filer. Jag är så van vid hur Rails och Elixir är uppbyggt och jag gillar den strukturen. Men har lite problem med hur jag ska få det att fungera med Sinatra. Det kanske inte är det lättaste sättet att göra det på heller. Får se vad jag gör, det är inte det som min uppgift handlar om, det viktigaste är ju hur min SQL ser ut och hur jag använder den

## Onsdag 24 april
Idag påbörjade jag det riktiga projektet och jag satte upp en enkel Sinatra server som bara sa 'Hello World!'. Jag satt även och testade olika sätt att strukturera upp mina filer så att jag kunde hitta ett sätt som passade mig och mitt ändamål. 

Idag var inget så svårt, det var bara lite tråkigt att sitta och sätta upp allt. Men jag fick det iallafall att fungera och min filstruktur fungerar också, än så länge iallafall.

## Torsdag 25 april
Jag satte upp postgres och connectade då servern till det så att de kunde prata med varandra. Det var inte så svårt eftersom att jag redan hade gjort det en gång innan så skulle bara flytta all kod. Men jag gjorde en egen config för databasen och läser sedan in informationen därifrån, så att jag inte lägger upp viktig information på Github. 

Började även jobba lite på min User Controller, som då ska ta hand om alla request som rör users. Jag gjorde det rätt likt hur Rails fungerar och det är jag ju van vid så det var inga problem. Det jobbiga vart jag ska lägga SQL frågorna, men lägger de bara rakt upp och ner i contollern så länge, så får jag fixa det sen när jag har fått allt att fungera. 

## Fredag 26 april
Jag har fått upp det mesta med user controllern idag med alla views och allt annat som behövs. Jag har gjort så att när man går in på '/user' så ser man alla användare som finns. Sedan kan man gå in på '/users/:id' för att se en specifik användare och även '/users/:id/edit' för att redigera användarens uppgifter. Dock kan man inte ändra uppgifterna för har inte fixat det med SQL än. 

Det som var jobbigt var att sätta upp allt själv från grunden. Man har ju inte gjort det på länge eftersom att man har använt Rails, så man har glömt bort lite hur man ska göra. Men man kommer nog in det snart igen, det är den första controllern som är den jobbigaste.

## Måndag 29 april
Idag hände inte så mycket faktiskt. Det var en seg måndag, jobbigt att komma igång att arbeta. Sedan behövde jag uppdatera lite ruby grejer för mina saker slutade fungera lite och det tog också lite tid att kompilera att C bibliotek. Förhoppningsvis blir morgondagen en mer produktiv dag.

## Tisdag 30 april
Fick reda på att det inte alls var något fel med ruby och rubocop. Det var bara att jag hade ett syntax fel och då förstod inte rubocop vad som hände och då fick man några konstiga fel. Menmen jag löste det tillslut, var bara att jag behövde skriva begin i början av metoden. Började även skriva SQL till de olika requesten så att man kan posta grejer. Så nu kan man skapa användare och sådant.

Det som gick mindre bra idag var ju att försöka tyda felmeddelandet man fick av Rubocop för att lista att det inte var ett lint fel utan att det var ett syntax fel. Google hjälpte inte heller så mycket för de ville bara att jag skulle specificera vilken ruby parser rubocop skulle använda. Men det hjälpte ju ingenting. Tillslut bara testade jag mig fram och hittade att det var ett syntax error. 

## Torsdag 2 maj
Har skrivit det mesta som har med SQL att göra idag. Har bara delete funktionen kvar. Det som blev ett problem idag var att jag har delat upp credentials och user i olika tables, för lärde mig att det blev enklare att byta mellan olika sätt att logga in på ifall man skulle ändra sig. Men det betydde att jag behövde göra två insert för att få user och credential. Då behövde jag id:et från user för att det är en till en relation, men hade lite problem med hur jag skulle få fram det.

Men med hjälp av Daniel så hittade vi att postgres kan returnera när den har gjort klart kommandot. Så returnerade bara id:et som den precis skapade usern hade fått för att sedan kunna skapa rätt credential och länka dem till rätt user. 

## Fredag 3 maj
Skrev klart delete grejen idag till user controllern, så idag blev hela user controllern klar. Sedan pratade jag lite med Fredrik om vad jag skulle snacka om och tog fram lite punkter som jag skulle börja skriva på. Sedan resten av dagen satt jag bara och skrev på mitt tal och började ta fram lite information. Funderade även på hur jag ska framföra min presentation, vilka hjälpmedel jag ska använda.

## Måndag 6 maj
Idag var jag sjuk så gjorde ingenting då, utan vilade hemma

## Tisdag 7 maj
Inget speciellt hände idag, har bara fortsatt skriva på talet och börjat tänka lite på hur jag ska sätta ihop min powerpoint