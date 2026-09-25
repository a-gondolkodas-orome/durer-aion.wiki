Welcome to the durer-jatekok-new wiki!
---

> ℹ️ Setup, operations and deployment live in the repo: [README](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/README.md), [CONTRIBUTING](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/CONTRIBUTING.md), [DEPLOYMENT](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/DEPLOYMENT.md). This wiki holds background and design notes and may be out of date.

This is a little experiment to see if GitHub's documnetations are any good.
The main goal of durer-jatekok-new is to create a framework, where the competition coud be organized in online fashion.

The project is based on [Boardgame.io](https://boardgame.io) library, which allows for an easy creation of online, real time table games.
To create functionalities nescessery for the Durer competition, a fork was created, which implement these specific functionalities. You can find the documentation of the changes [there](./Dürer-Online-boardgame.io-fork)


Important links
---
* [boardgame.io fork](https://github.com/radl97/boardgame.io/tree/de1c91d37af0779c4d07223d88052dec66bf4a14)
* [UI Figma prototype](https://www.figma.com/file/F6mwxPOwlSzWHOcp9timKI/Online-fordul%C3%B3)
* [worflow in Figma](https://www.figma.com/file/Zhey0CniYJh9CHS3nkxFJt/Online-Fordul%C3%B3-Flowchart?node-id=0%3A1)

Basic concept of the Online Competition
---
The online competition is described in detail on the [official website](https://durerinfo.hu/szabalyok/matematika-kozepiskola/) of the competition but
but the main concept is summed up here.

The online competition has a global time range, when the competing teams are allowed to participate in two different challenge.
These two challenges are: *Relay*, and *Strategy*. These have time limits as well, and these time limits are specific for the challenges. It is not explicitly forbidden to participate in teh two challeges concurrently, altough it is ultimately a bad decision to make.

The participants of the competition are teams sudents with 3 persons, ranging in between grade 8 and 12. They are notified via email, and different medias how they can participate in the online competition round.


UX workflow
-----------
### Description
The basic UX workflow is a simple linear graph. This graph is broken only when the user has the choice to choose between which game he starts with.
The workflow contains an easy "authentication" based on a pre generated token, distributed via email. 

The workflow accepts multiple users for the same team, as the concurrency is handled exclusively by boardgame.io. From the UX standpoint the UI should be persistend to page reloads, syncronous on all concurrent views, based on the team.

The workflow looks like this:
![image](https://user-images.githubusercontent.com/33357968/195199446-f53d5e84-dd98-4008-a03b-cbad85ca7972.png)

### Login / Logout
Users shoud have the option to log out from a persistent user session to allow multiple users from the same browser. The logout should be always available. The users should experience a presistent user session, even if the browser crashes, or gets refreshed for any reasons. This is helped by the backend with the storage of the user session state in the `teamState` modell.

### Out of scope
The components marked with green are outside of the scope of this program. Registration is done by a different team, the data is available on request.

### Emailing
The components marked with yellow marks email sending. Due to earlier frustration with own email templating, this year (2022) we use an external program for email templating. For the tempalting structured user data may required.

### Landing & Countdown
The users may have two different enry point for the webpage: via an email link, which can log the in aoutmaticly, or via a landing page.
The Landing page is referred as *Homepage*, and the logged in screen is referred as *Countdown*.
When the user is logged in it is presented a countdown page, reffered as *Countdown* which shows the remaining time before the online competition starts.

### Competition UX
When competition time is open, they are presented with a *Splash* page, where they can decide wich challenge they want to start with. Each challenge has a timeout page, which is a summary of the achived result. If the end of teh challenge is reached before timeout, they are presented the same page without the timeout notifications.

After they finished all of the challenges, or the competition time period is closed, they presented a final results page, with optional staistical infomrations.

### Links
UI: https://www.figma.com/file/F6mwxPOwlSzWHOcp9timKI/Online-fordul%C3%B3

Workflow: https://www.figma.com/file/Zhey0CniYJh9CHS3nkxFJt/Online-Fordul%C3%B3-Flowchart?node-id=0:1