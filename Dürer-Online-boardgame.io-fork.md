boardgame.io fork
---
The original boradgame.io is forked to be able to create fixed lobbies with bots(, and hookers).
It makes teh creation of games easy, and automaticly adds bots to the games.

Bots
----
TODO describe automatic bot addition, detail interface(s)

Games
-----
TODO detail other stuff handled here


`teamState`
---
``matchID`` is for backend to track wich match the user belongs to.
Team state have fixed fields.
``pageState`` can be:  
* INIT: User hasn't started any of the challenges.
* RELAY: User is in the *Relay* challenge.
* STRATEGY: User is in the *Strategy* challenge
* FINISHED: User finished all of the challenges.

A challange can have two different ``states``:
* "IN PROGRESS"
* "FINISHED"

```
teamState: {
  "name": "Valami Únikód árvíztűrő tükörfúrógép",
  "playerName": "ekezet nelkul valami csapatnev esetleg",
  "credentials": "random generált cucc, a matchhez bejelentkezett játékos",
  "relay": {
    //"FINISHED","IN PROGRESS"
    "state": "FINISHED",
    "score": 123,
    "startAt": "2022-10-09 13:28:00Z01:00:00",
    "endAt": "2022-10-09 13:28:00Z01:00:00",
    "matchID": "RANDOM"
  },
  "strategy": {
    //"FINISHED","IN PROGRESS"
    "state": "IN PROGRESS",
    "startAt": "2022-10-09 13:28:00Z01:00:00",
    "endAt": "2022-10-09 13:28:00Z01:00:00",
    "matchID": "RANDOM"
  },
  // INIT, RELAY, STRATEGY, FINISHED
  "pageState": "RELAY"
}

```
