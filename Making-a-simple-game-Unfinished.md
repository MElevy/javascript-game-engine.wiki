## Project structure
Firstly, we have to make a folder to house our code. This will be our project folder:
<pre>jumpy-game/
  index.html
  index.js
  packages/
    game.js</pre>
### index.html
<pre lang="html">&lt;!DOCTYPE html&gt;
&lt;head&gt;
  <title>Jumpy Game</title>
&lt;/head&gt;
&lt;body onload="start()"&gt;
  <script src="packages/game.js"></script>
  <script src="index.js"></script>
&lt;/body&gt;</pre>
## Making the game
### Basic file structure
In index.js add
<pre lang="js">const game = new Game(); // Create instance of game
const start = () => {
    game.start(() => { // Gameloop });
}; // Start function</pre>
### Creating the player
Now, we have to create the player. To do this, we will make a _Player_ class that extends from _Rect_. So now, add the following code directly after the creation of the game instance.
<pre lang="js">...
class Player extends Rect {
  constructor() {
    super(game, game.width / 2, game.height / 2, 15, 25, 'blue'); // Rect(gameObj, x, y, width, height, fillColor)
  }
  update() { // Update method }
}

const player = new Player();
...</pre>
and inside the gameloop
<pre lang="js">player.draw();</pre>