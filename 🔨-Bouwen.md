**Tijdens het bouwen van mijn visitekaartje, ben ik eigenlijk terug naar de basics gegaan. Ik heb geen gebruik gemaakt van een library of van een framework. Hierbij heb ik mezelf uitgedaagd om met behulp van HTML, CSS & Javascript mijn visitekaartje te bouwen.**

## 🥅 User Goal
Tijdens het bouwen van dit project heb ik één ding in mijn achterhoofd gehouden. wat is mijn **_user goal_**? Wie is mijn gebruiker? Hierbij heb ik als user goal bedacht: Als gebruiker wil ik contact opnemen met Justin, zodat ik met hem contact kan opnemen.

## 🎣 Fetching
[Tribe API](https://tribe.api.fdnd.nl/) is ontwikkelt door docenten van FDND en CMD Minor Web met daarin de gegevens van studenten van deze 2 opleidingen. Om de gegevens van de tribe api te gebruiken voor mijn visitekaartje, heb ik eerste API gefetched.

```
js

const req = await fetch(`${API_URL}/member`);

```

## ⛈ Thunder Client
Aangezien wij geen PATCH konden gebruiken in de code (op dit momen), heb ik met behulp van een client de data van geupdate. deze Client heet Thunder Client. Thunder Client is een VS Code Extensie voor het testen van API's.




