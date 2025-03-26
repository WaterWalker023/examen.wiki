1. maak een branch 
2. maak op de branch wat je moet maken 
3. maak een pull request en vertel tom dat je er een hebt gemaakt\
in het geval dat jij tom bent vraag mauro of bor
4. dan gaat tom kijken of er code tussen zit dat niet de conventies volgt\
als tom dit zou vinden zal hij dat aan geven met een comment\
herhaal dit tot alles werkt en de conventies volgt
5. dan kijkt tom of er merge conflict zijn en lost ze dan op
6. als dat allemaal gedaan is word de pull request in main gedaan

# branches: 
## Standart branches zijn: 
- Main: waar de final versie van het project komt te staan

- Final test/before sprint: waar feature branches naar toe gemerged worden en waar fixes gemaakt worden

- art: hier word alle art opgezet zodra het klaar is word het naar de dev branched gepulled zodat het geïmplementeerd kan worden

## normalle branches: 
- elke feature krijg zijn eigen branch met de naam feature/[feature name] or hotfix/[hotfix name]

- zodra een feature nodig is op Final test/before sprint word er een pull request aangemaakt en nagekeken door de gitmaster voor

- conflicten worden opgelost door te kijken wat de oorzaak is en als die niet tezien is bijvoolbeeld bij een secene word de main of Final versie gebruikt

# commits:

{Type} [Scope]: Subject

Type:
- Art: Alles wat met art te maken heeft (textures, models, materials)
- Rendering: Aanpassingen/Aanmaken van shaders/lighting builds
- Scene: Alle veranderingen aan een scene/level (ook creatie)
- Feat: Nieuwe feature
- Fix: Aanpassing aan code die een probleem oplost
- Project: Aanpassing aan Project settings/plugins
- Refactor: Code optimalisatie/restructure

Scope:
- Wat er aangepast/toegevoegd wordt.

Subject:
- Korte uitleg over wat er aangemaakt/veranderd is.

Voorbeeld:
{Art} [Player]: Added eyes to character material.