Dit is onze functioneel ontwerp.

- Game
  - Concept
  - Final product
  - Diagrammen
    - Player diagram
    - Enemy diagram
    - Order systeem diagram
    - Arrow guide diagram
    - Timer diagram
  - Gameplay video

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
    A1([Start Game])-->A2((Game starts))-->A3[Spawn point players]-->A4[Players re-spawn in-game]-->A5[[Players receive new order]]-->A6[Players search for the ingredient needed for order]-->A7@{ shape: lean-r, label: Pick up ingredient }-->A8@{ shape: lean-r, label: Deliver ingredient }-->A9[Have all ingredients been delivered?]--> G1 & G3;

    B1[(Order System)]-->B2((Order))-->B3{{Is this the first order of the game?}}--> C1 & C3;

    C1@{shape: diamond, label: Yes}-->C2[Give players tutorial order]-->A5;

    C3@{shape: diamond, label: No}-->C4[Give players regular randomized order]-->A10;

    D1@{ shape: odd, label: Enemy }-->A2-->D3@{ shape: hex, label: Enemy walks around }-->D4@{ shape: hex, label: Does enemy see player? }--> F1 & F3;
    
    F1@{shape: diamond, label: Yes}-->F2[Enemy chases player they see]-->F4[Does enemy catch the player?]--> E1 & E4;
    F3@{shape: diamond, label: No}-->D3;

    E1@{shape: diamond, label: Yes}-->E2[Kills the player]-->E3[Player that got killed respawns]-->E5 & A3;
    E4@{shape: diamond, label: No}-->E5[Enemy checks his surroundings]-->D4;

    G1@{shape: diamond, label: Yes}-->G2[Adds time to timer]-->A10[[Players receive new regular randomized order]]-->A6;
    G3@{shape: diamond, label: No}-->A6;
 
    G2-->H1@{ shape: trap-t, label: Timer }-->H2[Is the timer 0?]--> I1 & I3;

    I1@{shape: diamond, label: Yes}-->I2([Game Ends])--> J1 & J3;
    I3@{shape: diamond, label: No}-->I4[Timer continues to count down]-->H2;

    J1@{ shape: notch-pent, label: Quit Game }-->J2[Exit game]
    J3@{shape: diamond, label: No}-->J4[Go back to start screen]-->J5[Start game?]--> K1 & K3;
    
    K1@{ shape: notch-pent, label: Yes }-->A1;
    K3@{shape: diamond, label: No}-->J1;

    L1@{ shape: delay, label: Arrow guide}-->L2[Arrow guides player to closest ingredient]-->A6;
    L1-->L3[Arrow guides players back to home to deliver ingredient]-->A8;
```

### Enemy diagram

Enemy diagram hier

### Order systeem diagram

Order systeem diagram hier

### Arrow guide diagram

Arrow guide diagram hier

### Timer diagram

Timer diagram hier

## Gameplay video

Hieronder zie je een video van de gameplay loop van Sprout Scouts. \
(video)