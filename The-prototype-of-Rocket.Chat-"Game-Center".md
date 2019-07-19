## "Game Center" button
The Rocket.Chat will render a "Game Center" button on the tab bar of the top-right corner when the admin enables at least one game. **If there is no Rocket.Chat game installed, this button will be hidden.** It's the entry point to play Rocket.Chat games, as shown in the below:

<kbd>![image](https://user-images.githubusercontent.com/32427260/61538710-9127b800-aa6c-11e9-893c-81fc1b1d39b5.png)</kbd>

## "game" category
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

## Game List
![image](https://user-images.githubusercontent.com/32427260/61555415-f2ae4d80-aa91-11e9-9736-41a251b99d4a.png)

The "Game Center" renders all the activated games to a game list. The users could choose some interesting games to play here.