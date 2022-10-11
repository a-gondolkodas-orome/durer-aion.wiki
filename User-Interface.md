UI
---
The design with the visual elements of the UI are in the figma file.

### Persistent State
To have the persistent state in the UI the usage of the [`teamState`](./Dürer-Online-boardgame.io-fork#teamstate) is required. The expected behaviour for the UI si, thet upon initialisation a router component is used to determined where the user supposed to be. This router may redirect to subpages. This router uses the [`teamState`](./Dürer-Online-boardgame.io-fork#teamstate) and the [`teamState`](./Dürer-Online-boardgame.io-fork#teamstate) is fetched from an api endpoint if the user is autnehticated.
![image](https://user-images.githubusercontent.com/33357968/195207336-2a75931d-e70c-44e8-89c1-42133547c28e.png)


### Authentication
For user authentication a full page is reserved, and this page should accept the authentication code via get parameters. This page is supposed to have the same URL as the countdown page, so if people bookmark the webpage they get logged in.
User session should store the [`teamState`](./Dürer-Online-boardgame.io-fork#teamstate) in persistent sortage, preferably in not an easy to access manner.
