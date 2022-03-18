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
### Making the player move
Inside the start function, before the `game.start(() => { ... })` block add
<pre lang="js">game.on_key(LEFT_ARROW, () => { player.x -= 1; });</pre>
Now, the player will be able to move to the left if we press the left arrow.
#### What is `LEFT_ARROW`?
The `on_key` function works by waiting until a key is pressed, then in an array, the keycode's index is set to true. `LEFT_ARROW` is a constant containing the keycode for the left arrow key.
### Making the player accelerate
What if we want the player to accelerate? To do so, inside the `player` class' `constructor` method, after the `super()` block we add
<pre lang="javascript">this.dirX = 0;
this.dirY = 0;</pre>
and in the update method we add 
<pre lang="javascript">this.x += dirX;
this.y += dirY;
if (this.dirY &gt; 0) {
  this.dirY -= 1;
} else if (this.dirY &lt; 0) {
  this.dirY += 1;
}
if (this.dirX &gt; 0) {
  this.dirX -= 1;
} else if (this.dirX &lt; 0) {
  this.dirX += 1;
}<pre>