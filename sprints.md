# Sprint 1
Voorbereiding presentatie 

Voorafgaand aan het gesprek hebben we samen de presentatie doorgenomen. Alle slides van de PowerPoint zijn verdeeld onder de teamleden die het meeste wisten over de betreffende onderwerpen. 

We hebben ervoor gekozen om vooral de nadruk te leggen op het concept en iets minder op de technische kant, zoals het coderen. Deze keuze hebben we bewust gemaakt, omdat we in onze presentatie wilden focussen op wat wij denken dat de klant het meest aanspreekt en relevant vindt. 

 

Verloop presentatie 

De presentatie verliep helaas niet zoals we hadden gehoopt. We merkten dat we ons concept niet duidelijk genoeg hadden overgebracht, waardoor de klant waarschijnlijk geen goed beeld kon vormen van onze game. Daarnaast gaf hij aan graag meer verdieping in de gameplay te willen zien. Onze blockout liet op dat moment nog niet de kernmechanics zien, wat ervoor zorgde dat het geheel minder overtuigend overkwam. De klant had bovendien verwacht dat we verder zouden zijn in ons ontwikkelproces. 

## Feedback van Linx 

### Feedback: 
Zorg dat je concept simpel en concreet is ga niet dingen toevoegen terwijl je basis er nog niet staat. 

 

### Verwerking:

De belangrijkste manier waarop we de situatie konden aanpakken, was door onze game terug te schalen. Samen hebben we de core gameplay opnieuw besproken en bepaald wat realistisch en haalbaar is binnen de beschikbare tijd. We hebben alle essentiële mechanics op een rij gezet en geprioriteerd, zodat we gericht te werk kunnen gaan: 

 

* Oppakken van ingrediënten + duo-mechanic 
De basis van onze gameplay: spelers moeten objecten kunnen oppakken, en bij zwaardere ingrediënten (zoals een wortel) is samenwerking vereist. 

* Enemy AI 
Het implementeren van de vijand is belangrijk zodat we zo snel mogelijk kunnen beginnen met playtesten. Deze mechanic vormt de basis voor spanning en uitdaging. 

* Verstopmechaniek (Hide) 
Spelers moeten zich kunnen verstoppen voor de vijand. Deze mechanic hangt nauw samen met de enemy AI, maar is ook afhankelijk van de environment. Daarom is het logisch om eerst de enemy te ontwikkelen, zodat we daarna gericht kunnen inspelen op hoe deze zich door de omgeving beweegt. 

* Objecten inleveren bij het huisje 
Dit mechanisme komt als laatste. We willen eerst de gameplay-elementen ontwikkelen die het spel echt interessant en uniek maken, voordat we focussen op het afronden van een level. 

 

Door deze gestructureerde aanpak creëren we een duidelijke roadmap voor ontwikkeling en zorgen we dat we de kern van onze game sterk kunnen neerzetten. 


### Feedback: 
Wat doe je elke seconde? Maak een gameplay script. 

 

### Verwerking:

We kregen als tip om een gameplay script te schrijven. Hierin beschrijf je stap voor stap wat er tijdens het spel gebeurt: hoe de speler door de omgeving navigeert, welke handelingen worden uitgevoerd, en hoe lang de speler zich gemiddeld in een bepaalde zone of omgeving bevindt. 

 

Een gameplay script helpt om inzicht te krijgen in de flow van de game, de opbouw van spanning, en welke mechanics op welk moment worden gebruikt. Het dwingt ons ook om kritisch na te denken over tempo, balans en de volgorde van gebeurtenissen binnen de spelervaring.  

 

Na overleg hebben we besloten om een gameplay script op te stellen op basis van onze core mechanics. We merkten al snel hoe waardevol dit was: het gaf ons de mogelijkheid om een duidelijke gameplay loop te formuleren die aansluit op de spelerservaring. 

 

Daarnaast hielp het script ons om beter in kaart te brengen welke assets we nodig hebben. Hierdoor konden we direct prioriteiten stellen in de productie en wisten we precies waar we als eerste mee aan de slag moesten. 

 

### Feedback: 
Is de kat te groot voor het environment vergeleken met de fairy? 

 

### Verwerking:

De klant gaf aan dat de kat mogelijk te groot zou zijn binnen onze environment. Om dit goed te onderbouwen, hebben we besloten een schaalonderzoek te doen. In Blender hebben we verschillende dieren geplaatst zoals een kat, rat, bij, vogel en kever. Daarnaast voegden we ook groenten en planten toe om een realistische vergelijking te maken met de schaal van onze fairy. 

 

Uit dit onderzoek bleek dat de fairy, oorspronkelijk 5 cm groot, visueel te klein was ten opzichte van de omgeving. Daarom hebben we besloten haar hoogte aan te passen naar 10 cm, zodat ze beter opvalt naast de planten en props. Ook werd bevestigd dat de kat inderdaad te groot was; we hebben daarom gekozen om deze te vervangen door een rat. De rat is een kleiner dier, maar vormt nog steeds een geloofwaardig gevaar voor de fairies en past beter binnen onze wereld. 

 

             

### Feedback: 
Zichtbaarheid je in game camera view in verband met de environment (gras/planten in je camera) 

 

### Verwerking:

Op dit moment is de wereld lastig te navigeren, vooral door het hoge gras. De huidige schaal en dichtheid van het gras zorgen ervoor dat het terrein te vol aanvoelt en het overzicht voor de speler beperkt is. 

 

We gaan dit oplossen door het gras minder dicht te plaatsen en beter te verdelen over de omgeving. Door meer ruimte tussen de grassprieten te laten, creëren we een betere leesbaarheid en wordt het navigeren voor de speler een stuk aangenamer. 

  

## Doel voor volgende sprint 

Playtest: 

In de eerste week na de start van de sprint willen we een eerste playtest uitvoeren. Om dit mogelijk te maken, hebben we als team besproken wat we daarvoor nodig hebben. We hebben een lijst opgesteld met de benodigde scripted mechanics en assets die minimaal aanwezig moeten zijn om een werkbare testomgeving te creëren. 

 

Denk hierbij aan: 

* De basismechanic van het oppakken van ingrediënten (incl. duo-mechanic) 

* Een werkende enemy AI met bijbehorende verstopmechanic 

* Een eenvoudige speelbare omgeving met voldoende interactie 

* UI-elementen zoals een receptenlijst 

* Tijdelijke placeholder-animaties en feedbacksystemen 

 

Door deze onderdelen te prioriteren, kunnen we gericht toewerken naar een succesvolle eerste test en waardevolle feedback verzamelen. 

 

### Gameplay testen op verschillende doelgroepen: 

Om onze game goed te kunnen testen, willen we verschillende doelgroepen betrekken bij de playtest. We gaan contact leggen met meerdere mensen, waaronder ook personen die weinig tot geen game-ervaring hebben. Op die manier kunnen we testen of onze game ook toegankelijk en begrijpelijk is voor een breder publiek. 

 

De feedback die we verzamelen uit deze tests zullen we vervolgens analyseren en verwerken, zodat we de game verder kunnen verbeteren op het gebied van gebruiksvriendelijkheid, duidelijkheid en speelplezier. 

 

### Laat zien hoe je de enemy in de environment wordt verwerkt: 

Een effectieve aanpak die we hebben bedacht, is het gebruik van bestaande FBX-modellen van dieren die online beschikbaar zijn. Hiermee kunnen we snel testen welk type en formaat dier het beste past binnen onze omgeving. 

 

Na deze tests willen we de gekozen optie verder valideren door middel van playtests. Op die manier hebben we een goed onderbouwde keuze voordat we starten met het maken van ons definitieve 3D-model. 

 

We hebben er bewust voor gekozen om eerst te focussen op het uitwerken van de spelerkarakters. Dit sluit aan bij het vertrouwen dat de klant uitsprak in onze character designs en stelt ons in staat om met zekerheid de juiste richting in te slaan voor de enemy. 

 

### Praktishe dingen om rekening mee te houden: 

We blijven voorlopig bij het idee van een zoogdier als vijand, aangezien er al een script is opgezet dat specifiek werkt met dit type dier. Daarom is het belangrijk om goed te onderzoeken welke grootte het beste past binnen onze wereld en gameplay. 

 

Het ontdekken en testen van verschillende formaten is cruciaal om de vijand geloofwaardig én functioneel te maken binnen de omgeving en interacties met de speler. 

 

Hebben jullie vertrouwen in jullie game?    

Dit is natuurlijk een ontzettend belangrijke vraag om bewust bij stil te staan: hebben we vertrouwen in onze game? 

Tijdens de presentatie hebben we hier duidelijk en krachtig op geantwoord, maar we hebben dit onderwerp daarna ook intern besproken om te kijken hoe dit zich in de praktijk vertaalt. 

De belangrijkste afweging die we maakten, was of het concept haalbaar is voor de developers. Voor het art gedeelte hadden we al sterk het gevoel dat we dit binnen de beschikbare tijd goed konden realiseren. Na overleg kwamen we gezamenlijk tot de conclusie dat we voldoende vertrouwen hebben in onze game en het ontwikkelproces. 

We vonden het bovendien belangrijker om verder te bouwen op ons bestaande concept waarin al veel denkwerk en voorbereiding zit dan om helemaal opnieuw te beginnen. Door dit fundament te behouden, kunnen we ons nu focussen op het versterken van de gameplay en de uitvoering. 

 

### Wat willen we beter doen voor de volgende sprint: 

Voor de komende sprint willen we meer communiceren met elkaar en de devs. Ook willen we eerder knopen door hakken. Dit willen we doen zodat we niet te lang blijven haken op bepaalde punten. 

 

Tijdens het gesprek werd ons gevraagd of we vertrouwen hadden in onze game. Als team waren we het erover eens dat ons concept goed was doordacht en zeker haalbaar is. Na de presentatie zijn we samen gaan zitten om alles te evalueren. We bespraken welke stappen we moeten nemen om het concept verder te concretiseren en haalbaar te maken, zodat we in de volgende fase sterker voor de dag komen. 

# Sprint review 2 

 

Feedback: 

* De vibe van de tuin is wel cool. Het is niet helemaal duidelijk waarom je iets doet.  

* Mijn Tik-Tok generatie brein moet binnen 5 sec weten wat je moet doen.  

* Waar moet ik heen? Pijltje? De tijd doet niks. (zit geen druk achter.)  

* Rat doet niks 

* Frustratie als je iets oppakt want je kan dan niet meer springen. 

* Zorg dat de spelers zich slim kunnen voelen 

 

## Plan playtest: 

Woensdag einde dag playtest ready na de vakantie, zodat we kunnen gaan playtesten vrijdag
 

## Wat willen we beter doen voor de volgende sprint: 

Communicatie onder de dev gaat heel goed alleen met de artists gaat het een stuk minder. Hopen dat we dat kunnen verbeteren. Op github 
hebben we vaak merge conflicts deze kosten best wel veel tijd om op te lossen. Dus meer zeggen met welke files je bezich bent.
 


# Sprint review 3
Feedback:

* Goed geplaytest
* Goed dat er grote veranderingen waren
* Niks samen, Tweeën in een level
* Geen fun
* Leuke setting
* Animatie aan het begin goed.
* Waar is de vlinder?
* Geen proof of concept
* Mechanic waar je de andere nodig hebt.

## Stel we hebben meer tijd hoe verwerken we de feedback
We zouden de game meer fun maken door de 2 player pickup goed te implementeren.
Op die manier heb je dan ook een samen werk mechanic. Ook zouden we de rat zo
maken dat hij goed werkt. Door echt de verstop mechanics er in te hebben. Dat de rat
ook echt van speler switcht als een speler zich verstopt. Ook dat er een overgooi
mechanic komt. Dat de rat altijd op jouw afkomt als je een ingrediënt vast hebt. Dan
moet je overgooien met de andere speler zodat de rat jouw niet opeet. We denken door
deze mechanics toe te voegen. Dat het wel een leuk spel word met uitdagingen voor 2
spelers in plaats van een 2 player solo ingrediënten oppakken. Met extra tijd zouden we
ook een vlinder toevoegen.

## Wat kon beter?
De rat deed wat hij wilde, wat betekende dat hij niet goed functioneerde voor het doel
van de game. Dit liet ons inzien dat we het project toch te laag hadden ingeschat en dat
het veel meer werk vereiste dan verwacht. Dit kwam vooral terug in de gameplay, waarin
nog veel cruciale elementen ontbraken.

Een belangrijk gemis was de two player pick up, dit was juist het onderdeel dat onze
game verbond met het samenwerkings element. Ook misten we hierdoor delen van de
UI in de game en characters, omdat de focus lag op het oplossen van andere bugs.
Een ander verbeterpunt dat we zelf hebben aangekaart, is dat onze conceptfase te lang
duurde. Dit kwam vooral doordat we gewend zijn om langer te concepten voordat we
starten, en omdat we het project te eenvoudig inschatte. Daarnaast zat er veel tijd in de
documentatie, wat soms ook voor vertraging zorgde.

Dit is hoe we de planning zouden willen doen volgende keer.

* 1e week: concepten af
* 2e week: blockout en naar de klant opsturen
* 3e week: feedback verwerken van de klant en dan laten zien tijdens de sprint review.
We hadden wat conflicten in het team wat ervoor zorgden dat we minder goed
communiceerden. Waardoor we achter liepen in het concept waardoor er vertragingen
waren.

## Wat ging goed
De communicatie en samenwerking in groepsverband verliepen beter dan in het begin.
We raakten een paar keer gefrustreerd met elkaar, maar gelukkig gebeurde dit in de
laatste weken niet meer. Als er problemen waren, kwamen we daar altijd samen uit en
losten we deze op.

Vanaf het begin hebben we een groot deel van onze werkzaamheden goed vastgelegd in
de documentatie. Dit was een sterke keuze, aangezien we vooraf al verwachtten dat dit
veel tijd zou kosten. Doordat we hier vroeg mee begonnen en er consequent aan
werkten, hadden we in de laatste week helemaal geen stress over de documentatie. We
waren namelijk altijd up to date.
  