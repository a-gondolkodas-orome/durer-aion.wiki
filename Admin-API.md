Endpoints:
All admin endpints use basic auth autorizations.
### `/team/admin/filter?filter=<search words>`
Returns the list od full teamState where `search words` are found in the teamStates `other` field
### `/team/admin/<match ID>/logs`
Returns the logs for the match
### `/team/admin/<match ID>/state`
Returns the match state
### `/team/admin/<match ID>/metadata`
Returns the match metadata
### `/team/admin/all`
Returns all teams in the TeamObject format


```ts
  fetch('/team/admin', {
    headers: {
      'Authorization': `BASIC ${base64encode(`${user}:${password}`)}`
    }
  });
```
