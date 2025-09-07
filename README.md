Dette er mit projekt til uge 1-opgaven i faget Industrial Programming.
Programmet styrer en thruster ud fra højden (altitude).

Jeg skulle lave et lille program, der bestemmer, om thruster skal være tændt eller slukket afhængigt af højden.
Flowchartet i opgaven viste tre regler:
Hvis altitude > 100 → thruster skal være slukket.
Hvis altitude > 0 og <= 100 → thruster skal være tændt.
Hvis altitude <= 0 → thruster skal være slukket.

Jeg oprettede en Console App i JetBrains Rider.
Skrev koden i Control-funktionen ud fra reglerne i flowchartet:
Brugte Test-funktionen fra skabelonen til at teste programmet med forskellige højder.
Kørte programmet og tjekkede, at det viste de rigtige resultater.
Hvordan man kører programmet
Åbn projektet i JetBrains Rider.
Kør Program.cs.
Se resultaterne i konsollen.
Eksempel på output:
For altitude 150, your thruster is 0 ✅
For altitude 100, your thruster is 1 ✅
For altitude 50, your thruster is 1 ✅
For altitude 0, your thruster is 0 ✅
For altitude -1, your thruster is 0 ✅
Jeg kan hermed se, at testen jeg udførte og koden jeg benyttede er succesfuld. ✅✅✅✅✅✅✅
