# Order System - Texts Niet Meer Zichtbaar Op Momenten Wanneer Orders Compleet Zijn.

Ik had een fout waarbij als mijn order texts gelijk waren aan 0 dan zetten ze de text uit.
Hierdoor wanneer alle orders dan op 0 staan zet hij de texts op false, waardoor je ze dan niet ziet.
Hoewel je dan wel nieuwe orders hebt, zie je ze alleen niet omdat de texts op false werden gezet. 

Hoe ik dit heb opgelost is als de texten niet gelijk zijn aan 0 dan zet hij de texts op true, hierdoor zie je weer je nieuwe orders met texts.

Error
```mermaid
graph TD;
    A(["Order Text"])-->B(["= 0"])-->C(["Text = false"])-->D(["Texts no longer visible"]);
    D-->F(["Receiving new orders"])-->E(["Not visible because text false"])
```
Fixed error
```mermaid
graph TD;
    A(["Order Text"])-->B(["= 0"])-->C(["Text = false"]);
```

# Main Menu - Start Button Wil Niet Werken

Wanneer je de game wou starten, kon je wel klikken op de start knop maar het deed niks.
Eerst dacht ik dat het aan mijn code lag, dus ging ik doorgrondig door mijn code heen maar vond uiteindelijk niks.

Wat het dus bleek is dat tijdens mijn pull request een benaming van de start functie is verandert, hierdoor was het "GameBegin" ipv "gameBegin.
Hetzelfde gelde voor "quitGame" naar "QuitGame".

Ik heb deze toen opnieuw gereconnect naar de buttons & toen werkte ze weer perfect.

# Main Menu - Bewegen Terwijl Je In De Main Menu Bent

We hadden een probleem dat terwijl je in de main menu was, dat jij de speler er gewoon kon bewegen.
Ik probeerde eerst de movement uitdoen in een hert script maar het half, je kon dan namelijk niet meer bewegen maar wel rondkijken met je camera.

Toen heb ik met behulp van Mauro variable gemaaakt met PlayerInputManager als class. Dan hebben we het hele movement script gepakt & het dan uitgezet.
Dan wanneer je op start hebt geklikt, dan zetten we het script weer aan. Dan kan je niet bewegen terwijl je in de main menu zit, maar wel wanneer de game begint.

# Arrow Guide - Kijkt naar het huis terwijl die daar niet naar hoort te kijken

Dit was een probleem dat als je een ingredient op pakt, dan wijst de arrow terug naar het huis. Als je het daar inleverde terwijl je het vasthield.
Ging de ingredient zoals het hoort weg, maar dan bleef de arrow wijsen naar het huis terwijl hij hoort te wijsen naar de dichtsbijzijnde ingredient.

Dit had ik eerst gefixt met een if statement en een getter om te kijken of je een object vasthoud en of een getal boven de 0 was.
Als je het object vasthoude dan wijste het naar de huis. Maar zodra de ingredient weg gaat, checkt de if statement of het getal boven 0 is. Zo ja, dan kijkt ie naar de dichtsbijzijnde ingredient.

Later heb ik dit beter gefixt met Mauro waar we alleen de if statement behouden & 1 getter. 
De if statement checkt of je het object vasthoud, zo ja kijk dan naar het huis. 
Dan gebruiken we een else om te zeggen dat de arrow anders altijd naar de dichstbijzijnde ingredient moet wijsen.

# Game Over - Je kan je camera horizontaal bewegen terwijl de game voorbij is.

Eerst had ik dit half gefixst dat 1 player z'n camera niet meer kon bewegen.
Maar ik kon moeilijk iets bedenken wat de camera movement stopte.

We hebben het uiteindelijk kunnen fixen door een varaible te maken waarin staat all objecten met de tag "Player".
We gebruiken dan een foreach loop om daarvan alle players te pakken.
Van de object met de tag zijn parent zetten we de playermovement script uit & de camera.
En dan kan je niet bewegen wanneer de game voorbij is.