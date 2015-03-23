
# Forberedelse

1.	Option: Dan en tabel template i MSSQL eller som shapefil i QGIS, som kan danne basis for at oprette skemaer i geo.os2geo.dk (script i pakke)
2.	Eksporter denne template til GeoJSON (UTF-8, EPSG:4326) – brug QGIS til dette
3.	Eksporter GeoJSON med polygon til straksafgørelse, der må kun være én polygon pr. GeoJSON, eksempel én fil til kommunegrænse inden for hvilken man gerne må indberette og én fil til statsveje inden for hvilken man ikke må indberette. Der skal som minimum være en afgrænsning af det område inden for hvilket der må indberettes, typisk kommuen.
4.	Option: Hav en email-template klar (se i pakke) (hav evt. en prototype af en emailkvittering klar som pdf eller skitse i anden form)
5.	Option: Et regneark eller lignende med overblik over alle indberetningsemner og typer.
6.	Option: Folder med ikoner til indberetninger
7.	Option: Folder med kommunelogo samt logo til email-kvittering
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
1.	Log ind på geo.os2geo.dk (eller geo.os2geo.dk, når det er klar)
2.	Opret en ny database under din organisation

## Validering, Upload og Data
Valideringsskema på baggrund af eksisterende GeoJson fil (Upload og data)

3.	Klik på Upload
4.	Upload en GeoJson fil til databasen – dermed oprettes automatisk et valideringsskema, som dog skal rettes til i forhold til datatype. Der må ikke være null værdier i GeoJson filen.
5.	Du kan se indholdet i tabellen ved at klikke på ”Data” og under visning vælge /properties/
6.	Klik på Validering
7.	Der oprettes automatisk et valideringsskema med geometri ud fra den uploadede GeoJSON. Skemaet skal nu tilpasses. Et skema er bygget op af en række forskellige niveauer, som opsætningen afspejler.
8.	Nederst i skemaer ses en blå bjælke, hvori der står object. Udvid den blå bjælke.
9.	Du kan nu finde en grå bjælke, hvori der står properties – denne er allerede udvidet. Herunder igen er der properties, hvor du finder en række gule bjælker. Læg mærke til de gule overskrifter ”geometry” og ”properties”, det er primært dem der skal redigeres. Derudover skal der tilføjes en ekstra property, _attachments, hvis man fx ønsker at kunne vedhæfte billeder og/eller filer til en registrering, se videre forklaring nedenfor.

### _attachments
10.	Klik på det lille plus ud for properties i den grå bjælke, hvori der står properties.
11.	Der tilføjes en gul bjælke, hvori der står et langt id.
12.	Omdøb id’et til _attachments.
13.	Udvid _attachments
14.	additionalProperties sættes til Ja
15.	Udvid den blå bjælke, hvori der står string
16.	Vælg Object som type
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
29.	Geometry skal være required (default)
30.	Der fremkommer en blå object bjælke, udvid denne og scroll lidt ned til du ser seks gule bjælker, der hver indeholder en geometritype.
31.	geometry behøver ikke nødvendigvis at blive tilrettet, da det styres gennem brugerfladen, hvilke geometrityper, der må indberettes.
32.	Hvis det er meget nødvendigt at skemaet kun indeholder en eller flere bestemte geometrityper kan de overflødige typer slettes ved at klikke på det lille kryds til højre i den gule bjælke.
33.	Scroll op til geometry overskriften og fold denne sammen
34.	Gem

### properties
35.	Udvid properties
36.	Der fremkommer en grå bjælke, hvori der står type (bemærk at det ikke er den gule bjælke lige nedenunder, hvor der også står type)
37.	Udvid den grå bjælke og herunder den blå bjælke hvori der står object og scroll lidt ned.
38.	De kolonner, der var med i den uploadede GeoJSON fil er automatisk blevet oprettet som properties.
39.	Udvid hver property én for én
    1.	Hvis en property er påkrævet skal der afkrydses ud for ”required”.
    2.	Hvis en property altid skal være udfyldt med en default værdi skrives dette i default feltet
    3.	I titlen kan skrives en mere sigende beskrivelse, der bliver synlig i formularen.
40.	Hver property har en grå bjælke hvori der står type, udvid denne og kontroller eller tilpas datatypen:
    1.	Hvis en property skal have foruddefinerede valgmuligheder, skal typen være string og værdierne tilføjes under enum.
    2.	Hvis en property er en dato skal typen være string og formatet skal sættes til data-time
    3.	Hvis en property skal anvendes som ja/nej felt-typen skal vælges boolean. Hvis borgeren fx skal angive om denne ønsker en email kvittering, skal der være en property til at indeholde denne information. Den kunne fx hedde Kvittering.
41.	Der kan tilføjes flere properties efter behov.
42.	Hvis en borger skal have en kvittering såfremt denne har opgivet sin emailadresse og valgt at ville modtage en kvittering, skal der sættes dependencies.
43.	Lige under de forskellige gule bjælker med properties er der en grå bjælke, hvori der står dependencies.
44.	Klik på den lille +property knap i den grå bjælke, med et langt id. Dette omdøbes til fx Kvittering.
45.	Der fremkommer en ny gul bjælke
46.	Dernæst tilføjes i det blanke felt den property, som Kvittering skal være afhængig af – altså Email property.
47.	Gem

Genbrug af skema
48.	Schema’et kopieres ved at klikke på tekst og kopiere hele teksten. Denne tekst kan med fordel deles med kolleger.


## Sikkerhed
49.	Klik på sikkerhed
50.	Der er to sikkerhedsniveauer i opsætningen.
Sikkerhedsniveau 1 – hvem kan se databasen
Sikkerhedsniveau 2 – hvem kan rette i databasen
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
58.	Der kan oprettes en email-template for hver action (opret, )
59.	Klik på den oprettede kvittering
60.	Vælg action: opret,
61.	Hav en css klar og kopier dette ind i CSS feltet
62.	Hav en HTML klar og kopier denne ind i HTML feltet.
63.	Tilføj email template:

    1.	Hvis indberetningens _attachment skal indsættes i email anvendes dette
`    <img src="http://geo.os2geo.dk/couchdb/[database-id]/<%= doc._id %>/billede 1">`
`    <img src="http://geo.os2geo.dk/couchdb/[database-id]/<%= doc._id %>/tn_billede 1">`

    2.	Alle andre oplysninger indsættes i emailen ved at skrive
    <%= doc.properties.[property navn] %>

    3.	Det unikke id skal bruges til at linke til indberetningen. Det indsættes med
`    <a href="http://geo.os2geo.dk/couchdb/app-d2121ee08caf832b73a160f9ea022ad9/_design/app2/web/index2.html#/organizations/[Organisationenn id]/[brugerfladekonfigurationsid]/menu?layer=[id på laget i brugerkonfigurationen]&id=<%= doc._id %>" target="_blank" >Åben indberetning</a>`
