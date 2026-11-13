UI
---
The design with the visual elements of the UI are in the figma file.

### Persistent State
To have the persistent state in the UI the usage of the [`teamState`](./Dürer-Online-boardgame.io-fork#teamstate) is required. The expected behaviour for the UI si, thet upon initialisation a router component is used to determined where the user supposed to be. This router may redirect to subpages. This router uses the [`teamState`](./Dürer-Online-boardgame.io-fork#teamstate) and the [`teamState`](./Dürer-Online-boardgame.io-fork#teamstate) is fetched from an api endpoint if the user is autnehticated.
![image](https://user-images.githubusercontent.com/33357968/195207336-2a75931d-e70c-44e8-89c1-42133547c28e.png)


### Authentication
For user authentication a full page is reserved, and this page should accept the authentication code via get parameters. This page is supposed to have the same URL as the countdown page, so if people bookmark the webpage they get logged in.
User session should store the [`teamState`](./Dürer-Online-boardgame.io-fork#teamstate) in persistent sortage, preferably in not an easy to access manner.

### Typical screen size

as of 2026-11-13

Umami already records this, no code needed: **Overview → Environment → More → Screen** gives screen sizes, and the Devices panel gives the desktop/mobile split.

Last 90 days (606 visitors, likely bots excluded; home page, `/jatekok/` and `/valto/` together):

| Screen | Visitors | Pageviews |
|---|---|---|
| Phone, portrait (<500 px wide) | 52% | 34% |
| Laptop/desktop 1280–1919 | 30% | 38% |
| Desktop ≥1920 | 13% | 9% |
| Tablet, portrait (500–899) | 4% | 18% |
| Landscape phone / other | 1% | <1% |

For design:
- Phone widths run 320–444 px, median 390; the site should work well at 360 and not break at 320.
- 1366×768 is the single screen with the most time spent, so on laptops the height (~650 px after browser bars) is the tight constraint.
- Landscape phones are negligible.

This is the screen, not the browser window, so desktop numbers are an upper bound; phones are accurate. Tracking the real viewport via `umami.identify()` (it would show under Sessions → Properties) remains an option if that ever matters.