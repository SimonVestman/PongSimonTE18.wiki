# Post mortem pong spel
## Inledning
Syftet och målet med uppgiften var att skapa ett pong i java. Största delen av mitt arbete är mest att använda och förstå så gott som möjligt Magnus kod och att ändra den. Insipration fick jag från Magnus kod och eftersom han pratade om det under genomgången första lektionen och då tänkte jag att pong inte lät för svårt och som något jag kunde göra men att det även skulle vara lite utmanade.
## Bakgrund
Har använt java swing för att göra allt det grafiska som man ser det är standardlösningen som är i java. Har också använt olika key events som KeyReleased och KeyPressed föra att styra och ha kontroll över det olika objekten som att man ska trycka space för att bollen ska få en random riktning efter man gjort mål och för att styra paddlarna. Har också använt windowslistner för att läsa av när programmet stängs av så att jag kan visa upp poängen när rutan stängs av.

I början så försökte jag bara komma på vad jag skulle göra och på ett ungefär hur det skulle göras. Sedan när jag hade en ide så började jag att koda sen när jag kommit igång lite började jag tänka vad som behövde göras och i ungefär i vilken årning det ska prioriteras, den "check listan" har jag typ följt men vissa saker har jag inte riktgt listat ut hur jag ska göra men annars har jag följ den ganska exakt. Har inga skisser eller liknande.
jag kan ha planerat mer, för till detta projekt hade jag endast en todo-list och en logbook men vilket räcker för jag vet vars jag är och vad jag behöver göra men kan ha gjort lite mer planerings arbete.

## Positiva erfarenheter
Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.
Det som gått bäst men var rätt svårt i början var nog att förstå vad som hände men efter en eller två lektioner så kunde jag ganska säkert ändra och förstå varför vissa saker ändrades i koden. Än så länge så förstår jag inte allt exakt men känner att jag nästan och rätt säkert skulle kunna återskapa något liknande men på en simplare nivå med lite hjälp av andra.

Att föra in och ändra på värden har även gått välidigt bra och det har hjälpt mig att lära mig och att förstå koden betydligt mer. Så att lägga till olika saker som en tillpaddle och andra event listeners och vet nu hur jag ska lägga till och ändra det.

Eftersom jag fick ett exempel på koden och en kod att börja med så har jag behövt läsa och förstå koden vilket har gjort mig bättre på det, så nu kan jag förstå och tolka kod bättre.

## Negativa erfarenheter
Det som gått sämre är väl nog att jag inte riktgt fick till scoreboarden som jag hade tänkt mig, jag ville att det skulle vara något som skulle ritas ut men det var svårt och kunde inte riktigt få till det för att det inte gick att typ bara straight up skriva ut text på JFramen men löste det genom att använda en JOptionPane som visar scoren efter varje mål och även att den visar socren när man stänger av spelet. Att fixa till så att spelet blev svårare och svårare ju länge man spelade utan att något gjrode mål var också svårt att få till. visste inte exakt hur man skulle göra och när jag använda 1,(Något) i hastighet på bollen så blev allt bara konstigt och fungerade inte riktgt. Detta kan bero på att jag inte exakt förstår 100% vad som händer vilket i framtiden kan undvikas genom att skriva mer av grunden till koden själv och faktiskt försöka förstå exakt allt så jag vet exakt vad som händer.
## Sammanfattning
Jag har lärt mig att tolka och förstå mer avancerad kod lättare och lärt mig mer och eventlistners och java swing. Även lärt mig att saker som kan kännas lätta att göra kan vara raka motsattsen av lätt som att skriva upp poängen på scoreboard men det visade sig vara betydligt mer komplicerat än vad jag trodde. 
En sak som verkligen går att utveckla och göra bättre är nog scoreboard systemet, finns nog något bättre sätt att lösa det än men JOptianpanes men det var ett snabbt och enkelt sätt som jag fort kunde fixa och förstå och fungerar men är bara inte optimalt. Även så går det att vidareutveckla hur svårt spelet är att och det blir svårare ju längre man spelar för just nu är spelet väldigt lätt.