A quick list on the items we talked in July 12 meeting:

- Allow Cross-origin requests from within the webview/iframe - XMLHttpRequests - **Mandatory**
- Ability to obtain context info about users, rooms - multiplayer context within the webview/iframe - **Mandatory**
- Webhooks: RC should alert the game when a session ends; specific SECURED/authenticated webhook endpoint that is callable externally to indicate end of game -  ** highest priority AFTER mandatory**
- Storage for the games, scoped by user; this is NOT localstorage but a server-side storage mechanism accessible from within the webview/iframe
- Enable “game user” to communicate with users;  this can be and should be integrated with our core-competence - CHAT flow
- Cross promoting games mechanism - enable games to switch between themselves ([FBInstant.swtichGameAsync](https://developers.facebook.com/docs/games/instant-games/sdk/fbinstant6.3));  this means one UI app must be able to invoke another UI app with state transfer;  furthermore, it means that from a user-experience perspective the app changes within the iFrame/webview WITHOUT opening and closing or other distractive effects
- Optimize strategy in CDN caching of static and semi-static assets; to be worked out with FRVR

## The prototype of Rocket.Chat "Game Center"
### "Game Center" button
The Rocket.Chat will render a "Game Center" button on the tab bar of the top-right corner when the admin enables at least one game. It's the entry point to play Rocket.Chat games, as shown in the below:

<kbd>![image](https://user-images.githubusercontent.com/32427260/61538710-9127b800-aa6c-11e9-893c-81fc1b1d39b5.png)</kbd>

### "game" category
In order to add game support for our current [Apps.Engine](https://github.com/RocketChat/Rocket.Chat.Apps-engine) framework. We can add a new property "category" in the [app.json](https://gist.github.com/lolimay/a7af73bb9bf26ea2035445fbfe59d1a8) file. In this way, we can distinguish games from the installed Rocket.Chat apps much more easily and could put them in the Game Center.

**app.json forward compatibility considerations**: In terms of the previous version Rocket.Chat apps don't have `category` key declared in the `app.json`. With the following code, we avoid forward incompatibility issue:
```js
const activatedGames = data.apps.filter((app) =>
	app.status === 'manually_enabled'
	&& app.category // if "category" key is undefined, we regard it as a non-game
	&& app.category === 'game'
);
```
In this way, we can keep forward compatibility for the old version Rocket.Chat apps.

### Game List
![image](https://user-images.githubusercontent.com/32427260/61555415-f2ae4d80-aa91-11e9-9736-41a251b99d4a.png)

The "Game Center" renders all the activated games as a game list. The users could choose some games that he interested to play here.