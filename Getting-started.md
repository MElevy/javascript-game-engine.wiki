## Creating the game class
Before we begin, we have to embed the game engine's script into the html, to do this we write <pre lang="html"><script src="path/to/game.js"></script></pre> in your html. 

Then, in your javascript code, we create an instance of the game: <pre lang="javascript">const game = new Game();</pre>
## Creating the gameloop
To make the gameloop, we have to call the _game.start_ method, which takes one parameter: the game loop.
<pre lang="javascript">const game = new Game();
game.start(() => {
  // Gameloop
})</pre>
## Adding a rectangle
To add a rectangle we have to make a new instance of the _Rect_ class:
<pre lang="javascript">const game = new Game();
const myRect = new Rect(game, 0, 0, 50, 50, "red"); // Rect(gameObj, x, y, width, height, fillColor)
game.start(() => {
  myRect.draw(); // draw the rectangle
})</pre>
### Moving the rectangle
<pre lang="javascript">const game = new Game(); // Create game instance
const myRect = new Rect(game, 0, 0, 50, 50, "red"); // Rect(gameObj, x, y, width, height, fillColor)
game.start(() => {
  myRect.x += 1; // Move the rectangle to the right
  myRect.draw(); // Draw the rectangle
})</pre>
And there you have it: the basics of the game engine
<a href="https://github.com/MElevy/javascript-game-engine/wiki/Making-a-simple-game" style="padding:5px;margin:5px;color:white;background-color:16a814;text-decoration:none;">Next</a>