Halla! etter uker med ptsd er jeg fortsatt levende. 

Julekalenderen er en oppgave vi i klassen fikk for å lage desember litt mer spennende og ha en tverrfaglig prosjekt uke. 
Målet var å ha 24 luker som man kunne åpne og svare på flervalg, fritekst og video. Svarene sendes inn og går til admin siden. 
Man skulle ha en logg inn side for afk brukere og en for admin. 
_______

Admin dashboardet mitt har muligheter som- å trekke en vinner fra hver luke. 
Velge riktig og galt for folk som har besvart. 
Antall deltakere og hvem de er. 
Punkter nedover hvor man kan redigere innholdet på lukene og lagre sånn at Monica kan legge inn de faktisk spørsmålene/videoene. 
Der kan man se navnet, etternavn og brukeren dems- og man kan se rollen. Enten om rollen er student/admin. 

______

Jeg brukte javascript til programmeringen, Node.js kjører JavaScript på serveren, og Express håndterer nettsiden og rutene. 
Jeg brukte EJS til å lage nettsidene, HTML til innholdet og CSS til utseendet.
MongoDB lagrer brukere, luker og svar, og Mongoose kobler applikasjonen til databasen.
Jeg brukte også Git og GitHub til å lagre og holde oversikt over prosjektkoden.

Jeg brukte også litt av github projects for å logge og sette oppsettet for prosjektet. 

Så mye på Monica sine youtube videoer- du må like kommentarene mine. 

_____

Jeg tror jeg fikk til å lage SSH, legge til Monica som bruker og sette opp VM. Jeg gjorde det sammen med Monica, men lenger 
rakk jeg ikke. Det var kanskje den vanskeligste delen for meg. 

_______

Jeg startet med å sette opp prosjektet og installere pakkene jeg trengte.
Deretter laget jeg en enkel Express-server og satte opp EJS, så jeg kunne vise nettsider i nettleseren.
Først jobbet jeg med kalenderen og sidene for lukene. 
Etterpå la jeg til spørsmålene og koblet prosjektet til MongoDB, slik at innholdet og svarene kunne lagres.

Da grunnfunksjonene var på plass, jobbet jeg videre med innlogging og innsending av svar. 
Jeg laget også en administratorside der svar kan ses og vurderes, spørsmål kan endres, og en vinner kan trekkes.
Til slutt jobbet jeg med utseendet på sidene og prøvde ut funksjonene for å se at delene fungerte sammen.

Jeg installerte - Express, EJS, Mongoose, dotenv, jsonwebtoken, cookie-parser, pm2 og Nodemon.

Hvis noen andre skal teste prosjektet, må de først klone det fra GitHub 
og skrive "npm install" i terminalen for å installere pakkene.
 De må også starte MongoDB og lage en ".env"-fil med "SECRET_JWT". 
Så kan de legge spørsmålene inn i databasen med "node seedDatabase.js" og starte nettsiden med "node app.js". 
Etterpå åpner de "http://localhost:4000".
Jeg rakk ikke å få nettsiden helt ferdig på Linux-VM-en, så den delen må jeg jobbe mer med senere.

_____

MongoDB lagrer brukerne, lukene og svarene. En bruker har navn, e-post og rolle. En luke har spørsmål, type spørsmål, eventuell video eller svaralternativer og fasit. Når noen sender inn et svar, blir det lagret med hvilken luke og bruker det hører til. Administrator kan se svarene på dashboardet, vurdere dem som riktige eller gale og trekke en vinner.

Hvis noen andre skal teste prosjektet, kloner de det fra GitHub med «git clone https://github.com/Tekkswork/Julekalender.git» og går inn i prosjektmappen med «cd Julekalender». Så installerer de pakkene med «npm install». MongoDB må også være startet. Jeg må lage en fil som heter «.env» i prosjektmappen og skrive inn «SECRET_JWT=» etterfulgt av en egen hemmelig nøkkel. Denne nøkkelen brukes til innlogging. Etter det legger man spørsmålene inn i databasen med «node seedDatabase.js» og starter nettsiden med «node app.js». Så åpner man «http://localhost:4000» i nettleseren.

Som bruker logger jeg inn med skole-e-posten min, åpner dagens luke og sender inn svaret. På dashboardet kan man se svarene og deltakerne, vurdere svar og trekke en vinner. Admin-siden må fortsatt få bedre tilgangskontroll, så den ikke kan åpnes av hvem som helst.

Jeg rakk ikke å få julekalenderen ferdig satt opp på Linux-VM-en. Jeg fikk jobbet med SSH og VM-en sammen med Monica, men jeg fikk ikke testet at hele nettsiden kjører der. Videre ville jeg fullført oppsettet på Linux, fått applikasjonen til å starte med PM2 og sjekket at den starter igjen etter omstart. Jeg ville også gjort admin-siden sikrere og testet flere feil, for eksempel hvis databasen ikke kjører eller noen prøver å åpne feil luke.
