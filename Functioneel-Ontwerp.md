Dit is onze functioneel ontwerp van de game Sprout Scouts.

- Game
  - Doelgroep
  - Game doel
  - Controls
    - Muis en keyboard
    - Controller
  - Concept
  - Final product
  - Diagrammen
    - Player diagram
    - Enemy diagram
    - Order systeem diagram
    - Arrow guide diagram
    - Timer diagram
  - In-game UI
  - Gameplay video

## Doelgroep

Deze game is gemaakt voor een brede doelgroep (12-90 jaar).

## Game Doel

Het doel van de game is om met z'n tweeën zo veel mogelijk ingrediënten te verzamelen. Zo houd je de timer hoog en kan je langer doorspelen. Ontwijk de ratten die jullie graag willen opeten. De game heeft mechanics die mensen gemakkelijk kunnen oppaken zodat ze snel samen een leuk spel gelijk kunnen beginnen met spelen.

## Controls

### Met muis & keyboard
Forward = W \
Left = A \
Right = D \
Backward = S \
Jump = Spacebar \
Look around = Mouse movement \
Pick Up = E \
Throw = Left click

### Met controller
Movement = Linker stick \
Jump = X knop \
Look around = Rechter stick \
Pick Up = Δ knop \
Throw = Rechter trigger

## Concept

Samen met je medespeler ga je potions maken. Je krijgt potion orders binnen van klanten, dit zie je rechtsboven in je scherm. In het vakje zie je een aantal ingrediënten die je moet pakken, rechts van je ingrediënten zie je hoeveel je ervan moet hebben. Bijvoorbeeld je moet een wortel pakken en een paddenstoel, rechts van de ingrediënt zie je hoeveel. Dus 2 wortels en 1 paddenstoel.

![image](https://github.com/user-attachments/assets/09051ec4-fa2c-4bba-83c4-edbcbe973fae)
_Concept art Game UI by Camilla_

Onder de vak rechtsboven is er een time balk, hierin zie je de huidige tijd van je wereld. Wanneer het dag is haal je ingrediënten en zorg je ervoor dat je de juiste pakt. In de avond ga je met je medespeler koken en je orders completen. In de avond moet je de order completen, als dat helaas niet lukt dan heb je de order gefaald. Linksonder zie je hoeveel levens je hebt samen met je medespeler, wanneer de vijanden jouw aanvallen krijg je een half hartje damage.

Wanneer dat is gebeurt ben je jouw ingrediënt kwijt en word je terug ge-teleporteerd naar het huis. Vanaf het huis moet je dan proberen je ingrediënt terug te krijgen op 1 of andere manier. Je houd een score bij met hoeveel dagen je het kan overleven met hoeveel orders het jullie is gelukt om te completen.

De game zal eindigen op 2 manieren. 1: Jijzelf stopt de game met je medespeler, jullie krijgen de score te zien en die score zal worden toegevoegd aan een leaderbord die je kan terugzien in de main menu. 2: De game stopt wanneer jullie levens op zijn, jullie krijgen de score te zien en die score zal worden toegevoegd aan een leaderbord die je kan terugzien in de main menu.

## Final product

Aan het begin van de game spawn jij in samen met je medespeler. In het midden van jouw scherm staat er een order lijst met je ingredienten.
Rechts van de ingredienten staat er hoeveel je ervan nodig hebt. Samen gaan jullie met behulp van de pijl die boven de spelers hanght opzoek naar ingredienten.

De pijl wijst naar de dichstbijzijnde ingredienten, dus volg de pijl. Maar kijk uit want jullie hebben maar een bepaald aantal tijd voordat jullie mislukt hebben. De tijd die je hebt staat onderaan de order lijst, wanneer deze 0 is eindigt de game. Jullie kunnen je tijd verlengen door ingredienten orders te vervullen.

Ook moet je uitkijken voor ratten die rondlopen, zij eten graag een fairy op met wat voor ingredient ze vasthouden. Maar ratten houden niet van uien en voor jullie huis ligt een rij aan uien. De ratten zullen hier niet voorbij komen, van de rij uien aan de kant van jullie huis zijn jullie veilig.

## Diagrammen

In de diagram hieronder zie je de gameplay loop van Sprout Scouts.

### Player diagram

```mermaid
graph LR;
    A1([Start Game])-->A2((Game starts))-->A3[Spawn point players]-->A4[Players re-spawn in-game]-->A5[[Players receive new order]]-->A6[Players search for the ingredient needed for order]-->A7@{ shape: lean-r, label: Pick up ingredient }-->A8@{ shape: lean-r, label: Deliver ingredient }-->A9[Have all ingredients been delivered?]--> B1 & B3;

    B1@{ shape: stadium, label: Yes }-->B2[Add time to timer]-->A5;
    B3@{ shape: stadium, label: No }-->A6;
```

### Enemy diagram

Enemy diagram hier

```mermaid
graph LR;
    A1@{ shape: odd, label: Enemy }-->C1-->A2@{ shape: hex, label: Enemy walks around }-->A3@{ shape: hex, label: Does enemy see player? }--> B1 & B3;
    
    B1@{shape: diamond, label: Yes}-->B2[Enemy chases player they see]-->B4[Does enemy catch the player?]--> E1 & E4;
    B3@{shape: diamond, label: No}-->A2;

    E1@{shape: diamond, label: Yes}-->E2[Kills the player]-->E3[Player that got killed respawns]-->E5;
    E4@{shape: diamond, label: No}-->E5[Enemy checks his surroundings]-->A3;

    C1((Game starts));
```

### Order systeem diagram

Order systeem diagram hier

```mermaid
graph LR;
    A1((Game starts))-->A2[Players receive new order]-->A3[Players complete order]-->B3;

    B1[(Order System)]-->B2((Order))-->B3{{Is this the first order of the game?}}--> C1 & C3;

    C1@{shape: diamond, label: Yes}-->C2[Give players tutorial order]-->A2;

    C3@{shape: diamond, label: No}-->C4[Give players regular randomized order]-->A2;
```

### Arrow guide diagram

Arrow guide diagram hier
```mermaid
graph LR;
    A1((Game starts))-->A2[Players spawn in]-->A3[Players receive order]-->A4[Players search for ingredient]-->A5[Players found ingredient and pick it up]-->A7[Players deliver it]-->A4 & B2;

    B1@{ shape: delay, label: Arrow guide}-->B2[Arrow guides player to closest ingredient]-->A4;
    B1-->B4[Arrow guides players back to home to deliver ingredient]-->A5;
```

### Timer diagram

Timer diagram hier
```mermaid
graph LR;
    A1((Game starts))-->
 
    B1@{ shape: trap-t, label: Timer }-->B2[Timer is counting down]-->B3[Is the timer 0?]--> C1 & C3;

    C1@{shape: diamond, label: Yes}-->C2([Game Over])-->C5[Back to start screen or quit game?]--> J1 & J3;
    C3@{shape: diamond, label: No}-->C4[Timer continues to count down]-->B2;

    J1@{ shape: notch-pent, label: Quit Game }-->J2[Exit game]
    J3@{shape: diamond, label: Back to start screen}-->J4[Goes back to start screen]-->J5[In start screen]-->J6[Start game?]--> K1 & K3;

    K1@{ shape: notch-pent, label: Yes }-->A1;
    K3@{shape: diamond, label: No}-->K4[Remain in start screen]-->K5[Start game or quit game?]--> D1 & D3;

    D1@{ shape: notch-pent, label: Start game }-->A1;
    D3@{shape: diamond, label: Quit game }-->J1;
```

## In game UI

Hierbij laat ik je de UI zien van onze game. Hiermee zal ik je vertellen wat alles betekent en hoe het eruit ziet.

Hieronder zie je de start screen van onze game, daarbij zie je een knop waarmee je de game start en een knop waarmee je de game stopt en eindigt.
![StartScreen](https://github.com/user-attachments/assets/646e6f04-5e2f-4472-af1b-80a44216ac60)

Als je op de start knop drukt gaat de game beginnen. Zodra je in de game spawned krijg je samen met je medespeler je 1e order, in de foto hieronder zie je hoe dat eruit ziet. In het midden van je scherm zie je alle soorten ingredienten die je kan krijgen voor orders.

![TutorialOrder](https://github.com/user-attachments/assets/03843154-1f12-4ad8-a9b6-791a987574a7)
Sinds dit jullie 1e order is van de game krijg je altijd dat als 1e order dat jullie 1 stukje ui moet pakken en leveren bij het object waar "Items Here" staat. Wanneer je de ui hebt afgeleverd bij "Items Here" krijgen jullie een normale random order die jullie dan moeten inleveren.
Dit kan heel erg verschillen sinds het gemaakt op random is. In de foto hieronder als voorbeeld kregen wij dat wij 3 stukjes sla moesten pakken.
![RegularOrder](https://github.com/user-attachments/assets/864f139b-0b97-4631-a75f-588276931081)

Onder de order zie je een timer, die verteld hoeveel tijd jij nog hebt voor het einde van de game. Wanneer de timer 0 is eindigt de game.

## Gameplay video

In de link hieronder kan je meerdere playtest gameplay footage bekijken van onze game in early en late build. \
[**Playtest gameplay footage**](https://drive.google.com/drive/folders/1JiFm2vFUASRPaOONVZ2S48C3mLuAQz-r?usp=sharing)
<br />
