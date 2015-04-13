08-04-2015 version 4

Link til videoer: [https://www.youtube.com/channel/UCwQNTiTcOrkxfzaWmT1FetQ/playlists](https://www.youtube.com/channel/UCwQNTiTcOrkxfzaWmT1FetQ/playlists)


Link til hjælpefiler: [https://github.com/RapportFraStedet/RFS2/tree/master/geo.os2geo.dk](https://github.com/RapportFraStedet/RFS2/tree/master/geo.os2geo.dk)


# Forberedelse

1.	Option: Dan en tabel template i MSSQL eller som shapefil i QGIS, som kan danne basis for at oprette skemaer i geo.os2geo.dk ([script i pakke](https://github.com/RapportFraStedet/RFS2/blob/master/geo.os2geo.dk/ny%20geojson%20i%20mssql.sql.txt))
2.	Eksporter denne template til GeoJSON (UTF-8, EPSG:4326) – brug [QGIS](http://qgis.org) til dette
3.	Eksporter GeoJSON med polygon til straksafgørelse, der må kun være én polygon pr. GeoJSON, eksempel én fil til kommunegrænse inden for hvilken man gerne må indberette og én fil til statsveje inden for hvilken man ikke må indberette. Der skal som minimum være en afgrænsning af det område inden for hvilket der må indberettes, typisk kommunen ([link til eksempel filer](https://github.com/RapportFraStedet/RFS2/tree/master/geo.os2geo.dk/straks)).
4.	Option: Hav en email-template klar ([se i pakke](https://github.com/RapportFraStedet/RFS2/tree/master/geo.os2geo.dk/EmailTemplate)) (hav evt. en prototype af en emailkvittering klar som pdf eller skitse i anden form)
5.	Option: Et regneark eller lignende med overblik over alle indberetningsemner og typer.
6.	Option: Folder med ikoner til indberetninger ([eksempler](https://github.com/RapportFraStedet/RFS2/tree/master/geo.os2geo.dk/ikoner))
7.	Option: Folder med kommunelogo samt logo til email-kvittering ([eksempel](https://github.com/RapportFraStedet/RFS2/tree/master/geo.os2geo.dk/logo))
8.	Option: regneark eller lignende med overblik over alle sagsbehandleremner (se nedenfor)
9.	Option: regneark eller lignende med overblik over alle MiniMaps (se nedenfor)

# Din organisation
## Brugere
Her oprettes de brugere, der skal kunne redigere indberetninger. Brugeren oprettes med email-adressen og får automatisk tilsendt en email, som skal bekræftes. Brugeren kan være enten administrator eller bruger. Administrator kan sætte løsningerne op, mens brugerne er de sagsbehandlere der skal modtage og redigere data med løsningerne.

## MBTiles
Vejledning til at danne MBTiles er ikke inkluderet her. Men hvis du har et datasæt med MBTiles kan disse uploades her og anvendes i offline løsninger.

## Info
Under info kan du uploade et kommunelogo.

# Database
1.	Log ind på geo.os2geo.dk
2.	Opret en ny database under din organisation

## Validering, Upload og Data
Valideringsskema på baggrund af eksisterende GeoJson fil (Upload og data)

3.	Klik på Upload
4.	Upload en GeoJson fil til databasen – dermed oprettes automatisk et valideringsskema, som dog skal rettes til i forhold til datatype. Der må ikke være null værdier i GeoJson filen.
5.	Du kan se indholdet i tabellen ved at klikke på ”Data” og under visning vælge /properties/
6.	Klik på Validering
7.	Der oprettes automatisk et valideringsskema med geometri ud fra den uploadede GeoJSON. Skemaet skal nu tilpasses. Et skema er bygget op af en række forskellige niveauer, som opsætningen afspejler.
8.	Nederst i skemaer ses en blå bjælke, hvori der står object. Udvid den blå bjælke.
9.	Du kan nu finde en grå bjælke, hvori der står properties – denne er allerede udvidet. Herunder finder du en række gule bjælker - disse er såkaldte properties (kan sammenlignes med kolonner i en tabel). Læg mærke til de gule overskrifter ”geometry” og ”properties”, det er primært dem der skal redigeres. Derudover skal der tilføjes en ekstra property, der skal hedde _attachments, hvis man fx ønsker at kunne vedhæfte billeder og/eller filer til en registrering, se videre forklaring nedenfor.

### _attachments
10.	Klik på det lille plus i den grå bjælke, hvori der står properties.
11.	Der tilføjes en gul bjælke med et langt id.
12.	Omdøb id’et til _attachments (brug gerne copy paste, så det bliver helt korrekt skrevet).
13.	Udvid _attachments
14.	Udvid den blå bjælke, hvori der står string
15.	Vælg Object som type
16.	Skift additionalProperties til Ja (står default som skema)
17.	Under dette object findes endnu en grå bjælke med properties.
18.	Klik på det lille plus ud for properties i den grå bjælke.
19.	Der fremkommer nu en gul bjælke der har et langt id
20.	Klik på dette id og erstat det med en sigende tekst fx Billed1
21.	Klik på ok
22.	Udvid Billed1 (eller det valgte navn) og udfyld evt. title med sigende beskrivelse, som bliver synlig i en formular. F.eks. Upload billede eller Tag foto.
23.	Der fremkommer nu en blå bjælke, hvori der står ”string”, udvid denne
24.	Under type vælges object i stedet for string, der står nu object i den blå bjælke og objectets indhold ændres.
25.	Der fremkommer fx en ”additionalProperties”, denne skal sættes til ”Ja”.
26.	Scroll helt op til overskriften _attachments og fold denne sammen igen.
27.	Gem

### geometry
28.	Udvid ”geometry”
29.	Geometry skal være required (default) - tilføj en title, der bliver vist i dialogboksen for brugeren fx "Vælg placering" eller "Hvor?"
30.	Der fremkommer en blå object bjælke, udvid denne og scroll lidt ned til du ser seks gule bjælker, der hver indeholder en geometritype.
31.	geometry behøver ikke nødvendigvis at blive tilrettet, da det styres gennem brugerfladen, hvilke geometrityper, der må indberettes.
32.	Hvis det er meget nødvendigt at skemaet kun indeholder en eller flere bestemte geometrityper kan de overflødige typer slettes ved at klikke på det lille kryds til højre i den gule bjælke.
33.	Scroll op til geometry overskriften og fold denne sammen
34.	Gem

### properties
35.	Udvid properties
36.	Der fremkommer en grå bjælke, hvori der står type (bemærk at det ikke er den gule bjælke lige nedenunder, hvor der også står type)
37.	Udvid den grå bjælke og herunder den blå bjælke, hvori der står object og scroll lidt ned.
38.	De kolonner, der var med i den uploadede GeoJSON fil er automatisk blevet oprettet som properties.
39.	Udvid hver property én for én
    1.	Hvis en property er påkrævet skal der afkrydses ud for ”required”.
    2.	Hvis en property altid skal være udfyldt med en default værdi skrives dette i default feltet
    3.	I titlen kan skrives en mere sigende beskrivelse, der bliver synlig i formularen fx "Vælg en type".
40.	Hver property har en grå bjælke hvori der står type, udvid denne og kontroller eller tilpas datatypen:
    1.	Hvis en property skal have foruddefinerede valgmuligheder, skal typen være string og værdierne tilføjes under enum.
    2.	Hvis en property er en dato skal typen være string og formatet skal sættes til data-time
    3.	Hvis en property skal anvendes som ja/nej felt-typen skal vælges boolean. Hvis borgeren fx skal angive om denne ønsker en email kvittering, skal der være en property til at indeholde denne information. Den kunne fx hedde Kvittering. Angiv title til fx "Ønsker du en emailkvittering?"
41.	Der kan tilføjes flere properties efter behov.
42.	Hvis en borger skal have en kvittering såfremt denne har opgivet sin emailadresse og valgt at ville modtage en kvittering, skal der sættes dependencies.
43.	Lige under de forskellige gule bjælker med properties er der en grå bjælke, hvori der står dependencies.
44.	Klik på den lille +property knap i den grå bjælke, med et langt id. Dette omdøbes til fx Kvittering.
45.	Der fremkommer en ny gul bjælke, som udvides.
46.	Tilføj i det blanke felt den property, som Kvittering skal være afhængig af – altså Email property.
47.	Gem

**Genbrug af skema**

Schema’et kopieres ved at klikke på tekst og kopiere hele teksten. Denne tekst kan med fordel deles med kolleger.


## Sikkerhed
49.	Klik på sikkerhed
50.	Der er to sikkerhedsniveauer i opsætningen.
    * Sikkerhedsniveau 1 – hvem kan se databasen
    * Sikkerhedsniveau 2 – hvem kan rette i databasen
51.	Ved oprettelse af borgerindberetninger skal sikkerhedsniveau 1 altid sættes til alle.
52.	Tilpas sikkerhedsindstillinger (typisk Oprette:Alle, Opdatere:Bruger, Slette:Administrator)

## Straks
53.	Klik på ”Straks”, hvis der skal opsættes straksafgørelse. Som minimum, skal kommunegrænsen typisk oprettes. Det er ikke muligt at kopiere eller genbruge en straksafgørelse-opsætning. Denne skal laves for hvert emne.
54.	Sæt flueben i Inside, hvis der må indberettes inden for polygonen og fjern fluebenet, hvis der ikke må indberettes inden for polygonen.
55.	Beskrivelsesfeltet kan indeholde HTML. Feltet Link virker ikke, link skal skrives direkte i beskrivelsesfeltet som HTML kode.

## Emailtemplate

Email templates bør først sættes op efter der er lavet en brugerflade, da der genereres nogle id numre, som skal anvendes i emailen.

56.	Klik på emailtemplate og opret en email-kvittering
57.	Navnet på kvitteringen kommer til at stå i emailens emne-felt.
58.	Der kan oprettes en email-template for hver action (opret, opdater og slet)
59.	Klik på den oprettede kvittering
60.	Vælg action: opret, opdater eller slet
61.	Hav en css klar og kopier dette ind i CSS feltet (CSS = stylesheet).
62.	Hav en HTML klar og kopier denne ind i HTML feltet.
63.	Tilføj email template:
    1. Hvis indberetningens _attachment skal indsættes i email anvendes dette:
`<img src="http://geo.os2geo.dk/couchdb/[database-id]/<%= doc._id %>/billede 1">`
`<img src="http://geo.os2geo.dk/couchdb/[database-id]/<%= doc._id %>/tn_billede 1">`
    2. Alle andre oplysninger indsættes i emailen ved at skrive:
`<%= doc.properties.[property navn] %>`
    3. Det unikke id skal bruges til at linke til indberetningen. Det indsættes med:
`<a href="http://geo.os2geo.dk/couchdb/app-d2121ee08caf832b73a160f9ea022ad9/_design/app2/web/index2.html#/organizations/[Organisationenn id]/[brugerfladekonfigurationsid]/menu?layer=[id på laget i brugerkonfigurationen]&id=<%= doc._id %>" target="_blank" >Åben indberetning</a>`

64.	Tip! Det er bedst at sætte template op, når man har mindst én indberetning – ellers kan man ikke rigtig teste udseendet, og de forskellige id’er der skal indsættes genereres først når brugerkonfigurationen er oprettet.
65.	Text: indsæt noget tekst. Nogle mail-programmer kan ikke læse HTML, hvorfor der skal være en alternativ tekst. Teksten skal således være den samme som HTML Der skal være udfyldt noget i Text.
66.	Ved at klikke på opdater vises output-eksempel i højre side.
67.	Scroll ned i bunden
68.	Email felter: her skal man angive hvilket felt, der indeholder email-adressen, hvis indberetteren har angivet en sådan
69.	Udvid Email feltet
70.	Om en indberetter skal modtage en emailkvittering kan afhænge af om denne har sagt ja til at modtage email. En sådan afhængighed skal i så fald være sat som dependency i valideringsskemaet). Hvis der er indsat en afhængighed, skal der i email feltet tilføjes den property, som afhængigheden er hægtet op på. Dette kunne fx være en property, der hedder kvittering. Sæt et kryds.
71.	Personer, anvendes kun i de emailtemplates, som skal sendes til sagsbehandlere. Her vælges de sagsbehandlere, der skal have email. Når en person er tilføjet kan vælges hvornår en sagsbehandler skal modtage en email fx ved bestemte indberetningstyper.

## Fulltext
Fuldtekstsøgning (bliver kun brugt i metadata)
Kommer senere.


***


# Brugerflader
Med geo.os2geo.dk indsamles og eller redigeres data via en brugerflade.
P.t. eksisterer 4 typer brugerflader:

1.	App'en ”Rapportfrastedet.dk”, som er borgerindberetninger, der kommer til både Android, iOS og Windows mobile.
2.	Rapportfrastedet.dk anvendes også som sagsbehandlerløsning – sagsbehandlerløsningerne kan dog ikke ses for borgerne. Sagsbehandleren kan logge ind og redigere i data (sagsbehandlerregistrering og -redigering online og offline i marken og på kontoret) 
3.	Minimap til generel formidling på hjemmeside
4.	Metadata – 
Der kan videreudvikles mange flere app's til ønskede formål, hvis de ikke passer ind i én af ovenstående. 

# Opret brugerflade til rapportfrastedet.dk (borger og sagsbehandler)
1.	Log ind på geo.os2geo.dk
2.	Klik ind på din organisation
3.	Klik på brugerflader
4.	Klik på rapportfrastedet.dk – der åbnes en ny fane under overskriften Info

## Info
5.	Tilføj kommunelogo (80x80 px) (kun første gang)
6.	Rediger evt. navn

## Opsætning
7.	Klik på Opsætning
8.	Klik på Liste for at få en liste over eksisterende opsætninger

### Opret
9.	Klik på Opret for at oprette en ny opsætning
10.	Giv brugerfladen et navn og tilføj et logo
11.	Din opsætning fremgår nu af listen

# Din opsætning
12.	Klik på din opsætning

## Info
13.	Upload et illustrerende foto
14.	Rediger evt. opsætningens navn
15.	Vælg om opsætningen skal være synlig i app’en eller ikke

## Wizard
### Kort - baggrundskort (baselayers)

**Tiles (xyz) - Open street map**

16.	Som baggrundskort er Open Street Map (OSM) sat på default for hele Danmark. Dette kan justeres
17.	Udvid Open Street Map og scroll lidt ned til du kommer til Bounds
18.	Indsæt de koordinater, der afgrænser din kommune eller ønskede område
19.	Tip! Du kan få hjælp til at finde disse bounds på denne side: http://itouchmap.com/latlong.html, eller ved at omdanne din kommunegrænse i QGIS til EPSG:4326 og kigge i metadata.
20.	Attribution skal være udfyldt – det er et krav for at have lov til at anvende Open Street Map data.

**Tiles (xyz) - WMS fra Geodatastyrelsen**

21.	Klik på det lille plus til højre for Baselayers.
22.	Der fremkommer nu en grå bjælke uden indhold
23.	Udvid den grå bjælke
24.	Skriv et sigende navn for kortet
25.	Vælg Type Tiles (xyz)
26.	Hak af i ”Kræver ticket til Geodatastyrelsen” (der findes én fælles ticket, som benyttes for alle)
27.	Vælg projection UTM32 / ETRS89 (EPSG:25832)
28.	Sæt fx url til ortofoto forår: 
`http://{s}.kortforsyningen.kms.dk/orto_foraar?ticket={ticket}&request=GetTile&version=1.0.0&service=WMTS&Layer=orto_foraar&style=default&format=image/jpeg&TileMatrixSet=View1&TileMatrix={zoom}&TileRow={y}&TileCol={x}`
eller fx skærmkortet
`http://{s}.kortforsyningen.kms.dk/topo_skaermkort_daempet?ticket={ticket}&request=GetTile&version=1.0.0&service=WMTS&Layer=dtk_skaermkort_daempet&style=default&format=image/jpeg&TileMatrixSet=View1&TileMatrix={zoom}&TileRow={y}&TileCol={x}`
29.	I attribution skrives Geodatastyrelsen
30.	I options feltet skrives
` {"continuousWorld":true,"zoom":"function (layer) { if (layer.z < 10) { return 'L0' + layer.z; } else { return 'L' + layer.z; } }"}`
31.	Sæt maxZoom til ca. 15 afhængig af din kommunestørrelse – eksperimenter med værdier fra 10-20.
32.	Set Bounds
Tip! Du kan få hjælp til at finde disse bounds på denne side: [http://itouchmap.com/latlong.html](http://itouchmap.com/latlong.html), eller ved at omdanne din kommunegrænse i QGIS til EPSG:4326 og kigge i metadata.

**MBTiles - Offline kort**

33.	Hvis du ønsker at løsningen skal give mulighed for offline redigering, skal der oprettes et baselayer med MBtiles (dannelse af MBtiles er ikke med i denne vejledning).
34.	Klik på det lille plus til højre for Baselayers.
35.	Der fremkommer nu en grå bjælke uden indhold
36.	Udvid den grå bjælke
37.	Skriv et sigende navn for kortet
38.	Vælg MBTiles som Type
39.	Vælg hvilken MBTiles du ønsker (denne skal være uploaded til organisationen forinden, dette er ikke med i denne vejledning)

### Kort - Overlay
40.	Der kan laves overlay på flere forskellige måder, de mest anvendte er at bruge data fra databasen, GeoJSON filer, der uploades eller de strakslag, der er oprettet til løsningen. 
    * Vælg type GeoJSON og upload en en GeoJSON fil.

**Databasen**

41.	Tilføj et overlay ved at klikke på det lille plus ud for 'Overlays', udvid den blanke grå bjælke og giv det et sigende navn, fx Indberetninger, sæt kryds ved "Vis ved opstart" - scroll længere ned.


    1. Vælg Type Database og vælg herefter den database, der er oprettet ovenfor.
    2. Hvis et overlay er den database, der skal indeholde indberetningerne, skal der sættes kryds ved ”Repliker data fra app til server, så de kan opdateres offline”.
    3. Hvis sagsbehandleren skal kunne rette i felterne skal der krydses af i både "repliker data fra server til app" og "Repliker data fra app til server".

Repliker data fra server til app, så de kan vises offline: Borger/sagsbehandler får synkoniseret eksisterende indberetninger.
Repliker data fra app til server, så de kan opdateres offline: Borgerens/sagsbehandlerens indberetninger og ændringer synkoniseres med serveren, så snart der er netforbindelse igen.
Vis kun offline data: Borger/sagsbehandler får kun vist egne indberetninger. 

**Liste**

I listen vælges de properties som man kan se, når man klikker på sin indberetning.

**Formular geometry**

Under formular opsættes de felter, der bliver vist for borgeren som skal indberette.
43.	Tilføj geometry (vises ikke for borgerne selvom den sættes på)
44.	Udvid geometry og sæt typen til geometry (default).
45.	Under Geometrier vælges Geometri typer. Hvis borgeren kun må indberette punkter vælges fx kun Points
46.	Fold geometry sammen.

**Formular _attachments**

47.	Tilføj formular felterne: _attachments (hvis sådanne er oprettet i databasen), udvid _attachments og tilføj de felter der er oprettet i valideringsskeamet (fx Billed1 og Billed2).
48.	Udvid hvert felt og sæt typen til at være file.
49.	Fold _attachments sammen

**Formular properties**

50.	Tilføj properties og udvid derefter properties og tilføj de felter, som skal vises for borgeren.
51.	Udvid hvert felt og vælg den rigtige type afhængig af hvordan feltet skal fremstå for borgeren. Typen er default 'text'. Type er checkbox til booleanfelter, textarea eller text til stringfelter, email til Emailfelter, radio til valgfelter etc.
52.	Hvis et af felterne er en dato, hvori der skal stemples tid og dato for selve indberetningen skal denne have type timestamp. Dette vises ikke for borgeren, medmindre der sættes kryds i readonly.
53.	Felterne kan flyttes ved at trække og slippe

Fold Formular sammen

**Selection style**

Den stil hvormed et valgt object bliver vist.
Fold Selection style sammen.

**Tematisering**

Det kan anbefales at lave en enkelt indberetning med hver type, der skal tematiseres på. Dermed kan man under tematisering blot vælge feltet og dette bliver automatisk tematiseret.

54.	Vælg et felt
55.	Vælg en farveskala
56.	Udvid den grå bjælke, hvori der står default
57.	Giv tematiseringen et sigende navn
58.	Foretag evt. ændringer i stilen
59.	Fold den grå bjælke sammen (der stod før default, nu står der det navn du har valgt)
60.	Der er nu tre felter style, pointToLayer og onEachFeature.
61.	I style og pointToLayer står der default, men det skal erstattes med det nye navn. Det sker desværre ikke automatisk.

### Widgets
* Tilføj de ønskede widgets
* Adressesøgning: begræns evt. adressesøgningen til kun at dække kommunen ved i options at skrive kommunekode=[kommunekode med foranstillet 0]
* Indberetninger: Vælg hvilket lag, der er indberetningslaget
    * Beskrivelsen er den hjælpetekst som borgeren bliver mødt med.
    * Start ved opstart - Boksen med valgmulighederne 'Brug geometri' eller 'Placer punkt' vises ved opstarten.
    * Vis kvittering - giver mulighed for at skrive en afslutende bemærkning ala 'Tak for din indberetning' og valgmulighederne 'Tilbage til menu' og 'Ny indberetning' vises.
* Kortkontrol: hvis lag skal kunne vælges til og fra (vis ved opstart flueben har vist ingen effekt)
* Offlinemap: hvis løsningen skal kunne anvendes offline
* Matrikelsøgning: er endnu ikke udviklet
* Opgaver
* Position: viser enhedens position – her må man prøve sig frem med valgmulighederne
* Tracking: giver mulighed for tracking
* Opgaver: opgavestyring

### Sikkerhed
Tilføjes, hvis det kun skal være en sagsbehandlerløsning med adgangskode. Løsningen vil da ikke være synlig i rapportfrastedet appen.


## Tekst
Her kan hele opsætningen ses i kodeform. Den kan kopieres og genbruges i andre opsætninger og/eller deles med kolleger.
## Minimap
Ved at klikke på denne knap vises opsætningen som minimap i en browser.
## Online app
Ved at klikke på denne knap vises opsætningen i en browser, men som den kommer til at se ud online i løsningen. Direkte link til en online løsning er (kan hentes fra browserens url felt):
`http://geo.os2geo.dk/couchdb/app-d2121ee08caf832b73a160f9ea022ad9/_design/app2/web/index2.html#/organizations/d2121ee08caf832b73a160f9ea0024ff/89ebdc9e952a884d34802da0b1fcf4e6/menu`
### Offline app
Ved at klikke på denne knap vises opsætningen, som den kommer til at se ud offline i løsningen.
Tag det direkte link til onlineløsningen og erstat
`http://geo.os2geo.dk/couchdb/app-d2121ee08caf832b73a160f9ea022ad9/_design/app2/web/index2.html#/ `
Med
rfs:// så linket kommer til at se sådan ud:
`rfs://organizations/d2121ee08caf832b73a160f9ea0024ff/89ebdc9e952a884d34802da0b1fcf4e6/menu`

# onEachFeature
Hvis man i app’en vil lave links i popup (onEachFeature): <br>
<a onclick='window.open(\""+feature.properties.Link+"\", \"_system\")' style='cursor:pointer'>Link</a>

Version 2:
Tilføjet link til pakker og link til videoer

Version 3: 
Widgeten Mine indberetninger - stat ved opstart og mulighed for kvittering i app'en

Version 4:
Opdateret afsnittet vedr. overlays
