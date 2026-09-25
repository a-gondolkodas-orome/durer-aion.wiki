> ⚠️ **Partly outdated.** Current endpoints: [`swagger.yaml`](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/swagger.yaml). Importing teams: README § [Operations → Admin](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/README.md#admin) and DEPLOYMENT.md § [7. Import the teams](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/DEPLOYMENT.md#7-import-the-teams). The `teamState` design notes below are still useful background.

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

# TEAM API

## Game finalising
A match is considered stale, is based on the `teamState` proerties, the match time is over, but the match is not closed yet.
Stale matches are checked on every interaction with matches. Matches are automaticly closed, when a match reashea the gameOver state.
## Allowed to start
A match is allowed to start if:
* based on `teamState` the match is not yet started.
* based on `teamState` the players are not in an active match
* based on server time they are in the competition time window. THIS NOT IMPLEMENTED YET.

Match information is stored primaly inside `teamState`
## Endpoints:
### `/team/join/<join code>`
Request a team GUID, based on the join code.
returns a single guid string.:
```ts
GUID:string
```
warning: This interface will be modified, to return json

### `/team/<GUID>`
Checks if there is a stale match, and modifies the game state to be finished if so.
returns the `teamState` corresponding to team `GUID`.

returns a `teamState` object:
```ts
team:teamState
```
may returns `Error 404` if team `GUID`is not found.
### `/team/<GUID>/relay/play`
Checks if there is a stale match, and modifies the game state to be finished if so.
Checks if the team is allowed to strat the game. If not, returns `Error 403`
Chreates a relay game, initialises the game timer, joins bots automaticly.
retruns:
```ts
{matchID:string}
```
### `/team/<GUID>/relay/result`
returns: `ERROR 501` Not implemented

### `/team/<GUID>/strategy/play`
Checks if there is a stale match, and modifies the game state to be finished if so.
Checks if the team is allowed to strat the game. If not, returns `Error 403`
Chreates a strategy game, initialises the game timer, joins bots automaticly.
retruns:
```ts
{matchID:string}
```
### `/team/<GUID>/strategy/result`
returns: `ERROR 501` Not implemented

Interfaces
---------
![image](https://user-images.githubusercontent.com/33357968/196274466-806add86-a993-4079-b303-01cec6ca40c1.png)
The endpoints use GUID as an in URL token to authenticate. 
The /team/{{GUID}} endpoint returns the teamState object, nescesseery for the UI.
There are react components to create boards and clients automaticly from the `matchID`, and `category` properties.


Importing teams
---
The registration is created at a diffrerent site, by different team. To import the user data, an interface is created. In later versions of the game, probably an identity manager will be used, instead of manual imports.

Usage on teh backend docker image or representative backend deployment in cmd:
```bash
npx babel-node --extensions '.ts,.js' --presets @babel/preset-env,@babel/preset-typescript src/server.ts <args>
# or instead you can use the shell script:
./import_teams.sh <filename.tsv>
```
'teams.tsv' format: records separated by new lines, columns separated by tabulators
First line is a column header, and it is ignored, the data categories are:
* Teamname: `unicode string` (required)
* Category : `string` 'C' | 'D' | 'E'  (required)
* Email: `string`(requied for convinience, backend doesn't uses this data) all of the emails associated with the team, comma separated 
* ID : `string` (optional, will be filled) internal user id 
* Login Code :`string` (optional, will be filled) login code to send out in emails multidecimal number in readable  format
* Other : `string` (optional) additional informations comma separated, to help identifying the teams for admin users

Example file:
```
Teamname, Category, Email, Other, ID, Login Code,
Alabard\<TAB>C\<TAB>alabard@gmail.com\<TAB>\<TAB>\<TAB>
```
The file is written back with the generated ID and Login Code
```
Alabard\<TAB>C\<TAB>alabard@gmail.com\<TAB>123456-12345678-123456\<TAB>111-2222-333\<TAB>
```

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
  "playerName": "ekezet nelkul valami csapatnev esetleg"
  "category": "kategóia"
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
    "gamename": "tic-tac-toe",
    "startAt": "2022-10-09 13:28:00Z01:00:00",
    "endAt": "2022-10-09 13:28:00Z01:00:00",
    "matchID": "RANDOM"
  },
  // INIT, RELAY, STRATEGY, FINISHED
  "pageState": "RELAY"
}

```
