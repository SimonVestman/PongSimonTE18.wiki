# Mitt pong
Har gjort andra skaker tidigare som att fixat till paddels och bollen (hastigheter o.s.v) även så att bollen kommer till mitten när den når en av kanterna i x-led. Saker som va svårt i början var att att förstå hur koden egentligen fugerade så hade problem med att få dit en till paddle men till slut kunde jag förstå efter jag läst koden ett par gånger och testat.
## 23 April 2020
Idag gjorde jag så att bollen far till spelaren som gjorde målet. Även börjat på ett poängsystem som inte går jättebra för vet inte riktgt hur jag ska göra.
## Någon dag här i mellan
Fixade poängsystem och eftersom man inte kan skriva med text på JFramen så valde jag att använda JOptionpane istället för det verkade lättare.
## 7 Maj 2020
La till så att man kan trycka space för att få en random riktning på bollen. Det svåra var att få till en numbergenerator som skulle vara mellan -1 och 1 och inte kunna bli noll men tror jag hittade någon from av en lösning. Inte den bästa men den fungerar, valde att använda en if sats så den så länge den inte blir 0 så sätts den nya riktning men då om den blir 0 så får den ingen riktning och stannar.