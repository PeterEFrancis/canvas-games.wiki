In this tutorial we will develop the game Tic Tac Toe using HTML canvas. Players of the game will be able to take turns clicking the game board, placing X's and O's. The current player will be displayed at the bottom, and at the end of the game, a red line will be drawn to connect the winner's three symbols in a row. At the end of the game, clicking the board will reset the display and restart the game.

### 1. File Setup

Create an index.html and engine.js file in the same directory. Open both the files in a text editor and open index.html in a web browser. The HTML file will hold the canvas element and any other objects outside the canvas that should be displayed on the game page. The javascript file will control the game.

### 2. Setting up the HTML

In index.html, set up a basic html page structure. Make sure you set the lang attribute of the page to <u>en</u>glish.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
  </head>
  <body>
  </body>
</html>
```

In the head, set the page title to be "Play tic Tac Toe", set the charset to be UTF-8, and for proper resizing on different devices, set the content-width and initial scale of the page:

```html
<title>Play Tic Tac Toe</title>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
```

In the body, make a center block, and inside, create an H1 heading that says "Tic Tac Toe" and a canvas element that is 400 px wide and 500 px tall, separated by a break, `<br>`. Set the border of the canvas to be `1px solid black`. In order to access the canvas element from the javascript file, we need to give the canvas element an id, so set the canvas id to "display".

```html
<center>
  <h1 class="text-center">Tic Tac Toe</h1>
  <br>
  <canvas id="display" width="400" height="500" style="border: 1px solid black"></canvas>
</center>
```

At the bottom of the body tag, add a script tag to import engine.js.

```javascript
<script src="engine.js"></script>
```

The final index.html file should look like this:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Play Tic Tac Toe</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <center>
      <h1 class="text-center">Tic Tac Toe</h1>
      <br>
      <canvas id="display" width="400" height="500" style="border: 1px solid black"></canvas>
    </center>
    <script src="engine.js"></script>
  </body>
</html>
```

All of the content that will be placed on the canvas will be done so in javascript from engine.js.


### 3. Get the Canvas Context

In engine.js, create a constant variable `canvas` and use the id that we set to access the canvas element.

```javascript
const canvas = document.getElementById("display");
```

Then from `canvas`, get the context that we will use to edit the canvas element.

```javascript
const ctx = canvas.getContext("2d");
```

It will also be useful for us to make two constants that reference the canvas height and width:

```javascript
const HEIGHT = canvas.height;
const WIDTH = canvas.height;
```

The engine.js file so far should look like this:
```javascript
const canvas = document.getElementById("display");
const ctx = canvas.getContext("2d");

const HEIGHT = canvas.height;
const WIDTH = canvas.height;
```


### 4. Global Variable Game Setup

We will be displaying a board on the canvas display, but we will also need a more abstract representation of the board that allows us to check for a win. For this we will use an array of length 9, indexed by the "square number" as in this diagram:

||||
|-|-|-|
| 0 | 1 | 2 |
| 3 | 4 | 5 |
| 6 | 7 | 8 | 

For now, we will just create a global page variable `board` whose value we will set later, as well as a "current player" variable that will be updated on each turn.
 
```javascript
var board;
var current_player;
```

Make two more global constants that label players "X" and "O":

```javascript
const X = 1;
const O = 2;
```
The `current_player` variable will either be set to `X` or `O`.

The engine.js should now look like this:
```javascript
const canvas = document.getElementById("display");
const ctx = canvas.getContext("2d");

const HEIGHT = canvas.height;
const WIDTH = canvas.height;

const X = 1;
const O = 2;

var board;
var current_player;
```

### 5. Reset the Game

Now create a function `reset_game()` that will... reset the game. This function will be run once when the page loads and then again whenever the game ends and we wish to restart. It will reset `board`, clear the display, add back the game lines, and reset the current player back to `X`.

```javascript
function reset_game() {
    // reset board representation array
    // clear display    
    // add the grid lines
    // reset current player   
}
```

To reset the board array, simply assign a 9-element zero array to it:

```javascript
// reset board representation array
board = [0,0,0,0,0,0,0,0,0];
```

To clear the display, use `.clearRect()` and the height and width constants we defined earlier:

```javascript
// clear display
ctx.clearRect(0, 0, WIDTH, HEIGHT);
```

To add the grid lines, we will use a for loop to place thin grey rectangles on the canvas, two at a time. Before doing so, create a few more global constants that define the position of the rectangles.

```javascript
const SQUARE_WIDTH = 100;
const MARGIN = 50;
const LINE_WIDTH = 4; // works best if this is even
```

The `SQUARE_WIDTH` defines how large each square in the grid should be and `MARGIN` defines how far inset the grid should be, both in px. `LINE_WIDTH` is best an even number, since we are going to be placing the line directly on the boundary of two squares.

Now we can set the fill style on the context to be "grey" and make the for loop to place the lines:

```javascript
// add the grid lines
ctx.fillStyle = "grey";
for (var i = 1; i <= 2; i++) {
  var a = MARGIN - LINE_WIDTH / 2;
  var a = MARGIN + i * SQUARE_WIDTH - LINE_WIDTH / 2;
  ctx.fillRect(a, b, SQUARE_WIDTH * 3, LINE_WIDTH);
  ctx.fillRect(b, a, LINE_WIDTH, SQUARE_WIDTH * 3);
}
```

The variables `a` and `b` are the distances in px from the top left corner of the canvas from which the lines should be drawn. As you can see, they are used symmetrically while drawing a horizontal and a vertical line at once.

To reset the current player, simply set `current_player` back to `X` and display text on the canvas on who's turn it is.

```javascript
// reset current player
current_player = X;
ctx.fillStyle = "black";
ctx.font = "50px Arial";
ctx.fillText("It is X's turn", MARGIN * 1.5, MARGIN * 2 + 3 * SQUARE_WIDTH + 25);
``` 

In order to make this function execute when the page is loaded, add a call to `reset_game()` just below the declaration of `board` and `current_player`.

Now engine.js should look like this:

```javascript

const canvas = document.getElementById("display");
const ctx = canvas.getContext("2d");

const HEIGHT = canvas.height;
const WIDTH = canvas.height;

const X = 1;
const O = 2;

const SQUARE_WIDTH = 100;
const MARGIN = 50;
const LINE_WIDTH = 4; // works best if this is even

var board;
var current_player;

reset_game();


function reset_game() {
    // reset board representation array
    board = [0,0,0,0,0,0,0,0,0];

    // clear display
    ctx.clearRect(0, 0, WIDTH, HEIGHT);

    // add the grid lines
    ctx.fillStyle = "grey";
    for (var i = 1; i <= 2; i++) {
      var a = MARGIN - LINE_WIDTH / 2;
      var a = MARGIN + i * SQUARE_WIDTH - LINE_WIDTH / 2;
      ctx.fillRect(a, b, SQUARE_WIDTH * 3, LINE_WIDTH);
      ctx.fillRect(b, a, LINE_WIDTH, SQUARE_WIDTH * 3);
    }

    // reset current player
    current_player = X;
    ctx.fillStyle = "black";
    ctx.font = "50px Arial";
    ctx.fillText("It is X's turn", MARGIN * 1.5, MARGIN * 2 + 3 * SQUARE_WIDTH + 25);
}
```



