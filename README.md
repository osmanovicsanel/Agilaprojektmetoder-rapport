## Rapport - Scrum Grupparbete (Agila Projektmetoder)

**Sanel Osmanovic**

-----------------------------------------------------------------------

## Inledning - Vad har vi byggt?
Vi har skapat en webbapplikation i form av ett quiz som handlar om programmering och webbutveckling.
Applikationen är byggd så att användaren navigerar mellan startskärm, frågevy och resultatsida utan att
webbläsaren behöver ladda om hela sidan.

-----------------------------------------------------------------------

## Sammanfattning - Resultatet och samarbetet

**Slutresultatet** är en fullt fungerande och stabil quiz-applikation. Genom ett modernt UI har vi skapat en användarvänlig upplevelse med flera tekniska funktioner:

- Quizet hämtar frågor och presenterar dem en efter en med ett responsivt gränssnitt.
- Applikationen räknar inte bara rätt eller fel, utan inkluderar även en "streak" som belönar användaren om hen svarar rätt på flera frågor i rad.
- För att skapa ett tävlingsmoment sparas användarens High Score lokalt i webbläsaren, även om sidan stängs ner.
- Genom en progress-bar får använderen direkt feedback på var i quizet de befinner sig.

**Samarbetet** fungerade mycket bra tycker jag. Tack vare att en gruppmedlem hade tidigare erfarenhet av Scrum kom vi snabbt in i en strukturerad process. Kommunikationen var bra och blev bara bättre och bättre. Alla var delaktiga och det var ingen som satte någon prestige i arbetet t.ex. att man var tvungen att ha det på sitt sätt.

Under den första veckan uppstod dock vissa utmaningar kring arbetsfördelningen. Men det kommer jag förklara mer under Sprint Planning.

-----------------------------------------------------------------------

## Design val
Istället för att skriva all kod i en enda jättelång fil, valde vi att dela upp den i flera mindre filer, så kallade **moduler**. T.ex. `score.js` och `questions.js`.

Vi valde bort att använda krångliga "klasser". Anledningen var enkel, vi ville att koden skulle vara lätt att förstå och att vi skulle kunna jobba i olika filer samtidigt utan att krocka med varandra. Det gjorde det mycket lättare att hitta fel och att hålla ordning på vad som gör vad samt vem som gör vad.

**CSS-variablar** Vi sparade alla färger och typsnitt som "variablar" högst upp i CSS-filen. Det var jätte smidigt, för om vi ville ändra den lila färgen på hela sajten behövde vi bara ändra på ett enda ställa istället för på flera.
**LocalStorage** Vi ville att spelaren skulle kunna stänga ner sidan och komma tillbaka nästa dag och fortfarande se sitt rekord.
**Enkel design** Vi valde att inte använda några stora ramverk. Vi ville lära oss grunderna ordentligt och ha full koll på hur vi ändrar saker på skärmen med vanlig JavaScript.

Vi diskuterade om att vi ville skapa en enkel design för att inte komplicera saker men också för att inte göra uppgiften svårare för oss själva. Det enklaste är oftast det bästa.

Vi använda **flexbox** för att se till att quizet ser bra ut på både mobiler och datorer. Det var viktigt för att vi ville att det skulle kännas som en riktig app.

-----------------------------------------------------------------------

## Reflektion - Sprint Planning
Tack vare att en i gruppen hade jobbat med Scrum tidigare, kunde vi snabbt sätta upp en struktur för våra möten. Under våra sessioner satt vi tillsammans i Discord och gick igenom vad som behövdes göras. Vi delade upp projektet i olika "tasks" och försökte uppskatta hur lång tid varje del skulle ta. Vi använde oss av en enkel tavla för att hålla koll på vad som fanns "To Do", vad som var "In Progress" och vad som var "Done".

### Vad vi gjorde bra ###
**Förberedelse** En sak som jag tyckte var extra bra var att eftersom allt detta är nytt för alla oss så bestämde vi att dagen innan vårt första Sprint Planning möte skulle vi leta lite inspiration på hur man gör en quiz-app och vad som är best practice. Det gjorde oss lite mer förberedda på första mötet och var lite enklare att sätta upp "tasks"
**Tydliga mål** En i gruppen visade ett förslag på design som hon hade gjort i Figma, och hela gruppen var överrens (prestigelöst som jag nämnde innan) om att det var mot det målet vi skulle jobba. Överlag var vi väldigt bra på att prata ihop oss om hur vi ville att quizet skulle se ut och fungera innan vi började koda. Det gjorde att alla hade samma bild i huvudet.
**Kommunikation** Vi hade en öppen dialog under hela processen. Om någon körde fast var vi snabba på att hjälpa varandra, vilket gjorde att vi aldrig stod helt stilla för länge.
**Strukturen** Att ha fasta tider där vi stämde av vad som hänt sedan sist, gjorde att projektet rörde sig framåt varje vecka.

### Vad vi kunde förbättre ###
**Arbetsfördelning i början** Som jag nämnde tidigare var det lite utmaningar kring arbetsfördelning. Jag upplevde att vi i början av projektet arbetade lite för mycket i "lager" - det vill säga att vi behövde vänta på att HTML-strukturen var klar innan vi kunde börja med JavaScript-logiken. Detta skapade onödiga väntetider. Vi diskuterade detta och bestämde oss för att ansvara för "allt" inom en specifik funktion. Om jag till exempel hade ansvar för frågorna, så skrev jag HTML, CSS och JavaScript för just den delen.

**Tidsuppfattning** I början var det svårt att veta hur lång tid vissa saker skulle ta, speciellt när det kom till att få de olika JavaScript-filerna att prata med varandra. Vi underskattade hur mycket tid vi skulle behöva lägga på att "pussla ihop" allas kod i slutet.

**Kodstruktur** Jag kan tycka att vi borde tagit upp tidigt hur vi ville att vår kodstruktur skulle se ut. För nu körde vi bara på men sedan tog en i gruppen initiativet att faktiskt strukturera upp våra koder och det gjordes bara några dagar innan presentationen. Det hade någ förenklat en del samt gjort att vi inte fick så många konflikter.

-----------------------------------------------------------------------

## Reflektion - Sprint
När vi väl hade planerat våra uppgifter, gick vi in i själva "sprinten" där fokus låg på produktion. Vi delade snabbt upp "tasks" som skulle vara klara och vem som skulle göra vad. Vi arbetade i korta intervaller där målet var att ha en fungerande del av quizet klar vid varje avstämning. Vi använde oss av dagliga avstämningar (Daily Scrum) för att snabbt berätta vad vi gjort sen sist, om vi stött på några problem och vad nästa "task" var. Här kan jag tycka att vi kunde haft fler Daily Scrums men det är bara en personlig reflektion.

### Vad vi gjorde bra ###
**Problemlösning** Så fort någon körde fast i sin kod, signalerade den personen tidigt om det så att vi kunde lösa det. Det gjorde att inga fel blev liggande för länge.

**Fokus på rätt saker**Vi var duktiga på att först se till att grundfunktionerna fungerade (visa fråga, välja svar etc.) innan vi började lägga tid på svårare saker som streaks och animationer.

**Flexibla** Trots att vi hade en plan så var vi inte rädda för att ändra på vem som gjorde vad om vi märkte att en uppgift var svårare eller tog längre tid än väntat.

### Vad vi kunde förbättra ###
**Merga all material** Det som egentligen tog mest "energi" under sprinten var när vi skulle slå ihop allas enskilda filer till det färdiga projektet.

**Dokumentation under gång** Vi var så fokuserade på att koda att vi ibland glömde bort att kommentera koden oredntligt och även vart all kod skulle vara, under vilken fil. Det gjorde att det tog lite för de andra i gruppen att sätta sig in i hur en specifik funktion fungerade när de skulle koppla ihop den med sin egna del.

**Beroenden** Vi tar med oss att vi i framtiden behöver definiera "gränssnitten" tidigare - alltså vilken data en funktion skickar till en annan. Det hade gjort att man kunnat jobbat klart med hela sin funktion utan att behöva dubbelkolla med de andra hur deras kod såg ut.

-----------------------------------------------------------------------

## Reflektion - Sprint Review
I slutet av varje vecka höll vi en Sprint Review där vi gick igenom de färdiga "tasksen" tillsammans. Och till Sprint Review 2 och 3 så började vi också visa och testa quizet för att se så allt kändes naturligt och att allt fungerade som det skulle. Blev man klar med någonting så kunde man visa upp det för gruppen för en gemensam kontroll.

### Vad vi gjorde bra ###
**Gemensam genomgång** Vi var bra på att ge varandra konstruktiv feedback, det känns som att det är lite upprepning men det var verkligen en prestigelös grupp vilket var oerhört skönt att jobba med. Alla var duktiga på att tycka och tänka kring slutresultatet.

**Fokus på användaren** Vi var bra på att inte bara titta på koden utan även hur det kändes att använda appen. Vi diskuterade layout samt hur tydlig feedbacken var.

Vi var duktiga på att **kontrollera** quizet "på riktigt". Det var då till exempel som vi upptäckte att "streak"-funktionen dök upp redan efter 2 rätta svar istället för 3 men också att timern för nästa fråga behöver justeras lite för att användaren skulle hinna se om de svarat rätt.

### Vad vi kunde förbättra ###
**Definition of Done** Ibland var det lite otydligt när en uppgift räknades som helt klar. Till nästa gång kanske man hade velat ha en tydligare checklista för vad som krävs för att en uppgift ska anses vara "Done".

**Ändring utifrån feedback** Även om vi var bra på att kommunicera samt signalera när någonting inte funkade så kände jag att det hade varit skönt med lite tid till att faktiskt gå igenom feedbacken och kanske åtgärda vissa saker som dök upp under review. 

-----------------------------------------------------------------------

## Reflektion - Sprint Retrospective
Under våra Retrospective stannade vi upp för att titta på vårt samarbete och våra processer. Vi ställde oss frågor som: "Vad har gått bra?", "Vad har gått mindre bra?", "Vad kan vi förbättra?" och "Vad blockerade oss?".

### Vad vi gjorde bra ###
**Öppna och trygga** Alla vågade säga vad de tycker och vi kunde lyfta problem utan att det blev dålig stämning.

**Anpassningsbara** Till exempel när vi märkte att vår ursprungliga plan för arbetsfördelning skapade väntetider, var vi snabba på att erkänna det och hitta nya sätt att samarbeta i modulerna.

**Stöttning** Vi var bra på att peppa varandra vilket höll motivationen uppe genom hela projektet, speciellt när det blev lite hackigt med många lediga dagar.

### Vad vi kunde förbättra ###
**Tydligare rollfördelning** Som jag nämnt tidigare så hade detta varit bra om vi gjorde tidigt. Lite otydligt om man skulle ansvara för en hel funktion eller bara en specifik teknik.
**Struktur för koden** Vi borde kanske bestämt gemensamma regler för namngivning av variabler och CSS-klasser tidigare för att underlätta ihopslagningen och inte behövt gå igenom så många konflikter i slutet.

-----------------------------------------------------------------------

## Reflektion - Scrum Master
Jag är fortfarande lite obekväm i hur man orienterar sig i GitHub så jag var aldrig Scrum Master, det kanske inte var en bra anledning när vi nu fick chansen att träna i GitHub. Men min uppfattning är att alla i gruppen var så pass delaktiga och engagerade i det Agila Scrum sättet så det kändes som att man fick en bra förståelse över hur det fungerar även om vi hade en uttalad Scrum Master.

-----------------------------------------------------------------------

## Agila principer
Jag kollade på manifestet för Agil systemutveckling och principerna är ju listade där men varje princip har ju inget "namn" så jag tänker att jag läser dem och sedan gör en egen tolkning av principerna.

1. Det viktigaste för oss är att kunden får se resultat tidigt och att vi hela tiden levererar nya uppdateringar som faktiskt fungerar.
2. Vi ser inte ändrade krav som ett problem, utan vi anpassar oss efter nya idéer även om vi kommit en bit in i projektet.
3. Istället för att vänta flera månader på en färdig produkt, försöker vi släppa fungerande delar av koden så ofta som möjligt.
4. De som kan tekniken och de som förstår uppgiften måste prata med varandra varje dag för att undvika missförstånd.
5. Vi ger motiverande personer rätt verktyg och förtroende, och sedan låter vi dem sköta sitt jobb utan att styra för mycket.
6. Det snabbaste och bästa sättet att lösa problem och sprida info är att faktiskt prata med varandra direkt.
7. Det enda sanna måttet på att vi kommit framåt är att vi har en programvara som faktiskt går att använda.
8. Vi ska jobba på ett sätt som gör att vi orkar hålla samma fart hela vägen utan att bränna ut oss.
9. Genom att vara noggranna med tekniken och designen hela tiden, går det faktiskt snabbare att utveckla i längden.
10. Vi ska inte krångla till det - det handlar om att göra precis det som behövs och skippa allt onödigt.
11. De smartaste lösningarna kommer när gruppen själv får bestämma hur de ska lösa en uppgift.
12. Vi stannar regelbundet upp för att fundera på hur vi jobbar och vad vi kan trimma för att ännu effektivare nästa gång.

-----------------------------------------------------------------------

## Scrum värderingar

1. **Öppenhet** : Syftet med öppenhet är att vara helt ärlig med hur det går i projektet, både när det rullar på och när man stöter på problem. Genom att inte dölja hinder kan teamet hjälpas åt att lösa dem direkt istället för att de växer till stora problem senare. Det gör att man alltid kan fatta beslut baserat på hur läget faktiskt är på riktigt.

2. **Mod** : Mod handlar om att teamet vågar göra rätt saker och ta sig an svåra uppgifter även när man känner sig osäker. Det innebär också att man vågar erkänna misstag, prova nya arbetssätt och säga ifrån om något inte tillför värde till projektet, Med mod vågar man utmana sig själv och gruppen för att hela tiden bli bättre och nå ett bättre resultat.

3. **Respekt** : Syftet med respekt är att skapa en trygg miljö där man litar på varandras yrkeskunskaper och olikheter. Man respekterar att alla har olika sätt att lärsa sig på och att alla i teamet har ett gemensamt ansvar för att nå målen tillsammans. När det finns respekt i gruppen blir samarbetet mycket enklare eftersom man ge och ta feedback utan att det blir dålig stämning.

-----------------------------------------------------------------------