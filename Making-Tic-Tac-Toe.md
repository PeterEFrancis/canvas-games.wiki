In this tutorial we will develop the game Tic Tac Toe using HTML canvas. Players of the game will be able to take turns clicking the game board, placing X's and O's; the current player will be displayed at the bottom. At the end of the game, a red line will be drawn to connect the winner's three symbols in a row and clicking the board will reset the display and restart the game.

You can try out what we will be making now, here: [Play Tic Tac Toe](https://peterefrancis.com/canvas-games/games/tictactoe/tutorial/).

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
const WIDTH = canvas.width;
```

The engine.js file so far should look like this:
```javascript
const canvas = document.getElementById("display");
const ctx = canvas.getContext("2d");

const HEIGHT = canvas.height;
const WIDTH = canvas.width;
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
const WIDTH = canvas.width;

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
  var b = MARGIN + i * SQUARE_WIDTH - LINE_WIDTH / 2;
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
      var b = MARGIN + i * SQUARE_WIDTH - LINE_WIDTH / 2;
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

The web browser showing index.html will now have a grid and a message.

### 6. From Clicking the Board to Taking Action!

We will make a function `game_step()` that will register user clicks on the canvas and interpret them. If you remember the behavior we want, clicking will place a mark on the board if the game is not over. If the game is over, clicking the board will call `reset_game()`. This will be done in a few steps, starting with the click. We outline the function calls below.

```javascript
function game_step() {
  // check the game state with get_game_state()
  // if the game is over
    // reset via reset_game()
  // otherwise, if the user clicked on the board
    // get the row and column that was clicked
    // if the square is empty
      // update the board array
      // update the display with add_mark(square_num)
      // check the game state again
      // if the game is not over,
        // switch player
        // update message
      // if a player won
        // update message
      // if it is a draw
        // update message
      // if the game is over
        // print message to reset
}


function get_game_state() {
  // search board array for three same marks in a row with find_three()
  // if there are three in a row
    // return the winner, X or O
  // else if the game board is not full, return UNFINISHED
  // otherwise the game ended in a tie, so return TIE
}


function find_three() {
  // iterate over every possible three-in-a-row combos
    // if there is a three in a row
      // return the array of board indices
  // if there is no three-in-a-row,
    // return [-1]
}

function add_mark(square_num) {
  // use square_num to get the x and y coordinates for placing the image
  // draw the image
  // for now, we will just print to the console
  console.log(["X", "O"][current_player - 1] + " clicks square " + square_num);
}
```

### 7. Game Step

Before constructing `game_step()`, we need to define some more constants that define different game states,

```javascript
const UNFINISHED = -2;
const TIE = -1;
```
and another that we can use to test if a board square is empty.
```javascript
const BLANK = 0;
```

Filling in this function is not difficult but it is a doozey! When updating the message at the bottom of the board, it is necessary to determine the specific coordinates at which to place the text of different sizes. 

```javascript
function game_step() {
  // check the game state with get_game_state()
  var game_state = get_game_state();
  // if the game is over
  if (game_state != UNFINISHED) {
    // reset via reset_game()
    reset_game();
    return;
  }

  // get the coordinate that was clicked
  var rect = canvas.getBoundingClientRect();
  var user_x = (event.clientX - rect.left) * (canvas.width / canvas.clientWidth);
  var user_y = (event.clientY - rect.top) * (canvas.height / canvas.clientHeight);


  // otherwise, if the user clicked on the board
  if (user_x > MARGIN && user_y > MARGIN && user_y < SQUARE_WIDTH * 3 + MARGIN && user_x < SQUARE_WIDTH * 3 + MARGIN) {

    // get the row and column that was clicked
    var row = ((user_y - MARGIN) - ((user_y - MARGIN) % SQUARE_WIDTH)) / SQUARE_WIDTH;
    var col = ((user_x - MARGIN) - ((user_x - MARGIN) % SQUARE_WIDTH)) / SQUARE_WIDTH;
    var square_num = row * 3 + col;

    // if the square is empty
    if (board[square_num] == BLANK) {

      // update the board array
      board[square_num] = current_player;

      // update the display with add_mark(square_num)
      add_mark(square_num);

      // check the game state again
      game_state = get_game_state();

      // reset context to update message
      ctx.clearRect(0, MARGIN + SQUARE_WIDTH * 3, WIDTH, HEIGHT - MARGIN * 2 - 3 * SQUARE_WIDTH);
      ctx.fillStyle = "black";
      ctx.font = "50px Arial";

      // if the game is not over,
      if (game_state == UNFINISHED) {
        // switch player
        current_player = X + O - current_player;
        // update message
        ctx.fillText("It is " + (current_player == X ? "X" : "O") + "'s turn", MARGIN * 1.5, MARGIN * 2 + 3*SQUARE_WIDTH + 25);
      }

      // if a player won
      else if (game_state == X || game_state == O) {
        // update message
        ctx.fillText((current_player == X ? "X" : "O") + " wins!", MARGIN * 2.5, MARGIN * 2 + 3*SQUARE_WIDTH + 25);
      }

      // if it is a draw
      else {
         // update message
        ctx.fillText("Draw!", MARGIN * 2.8, MARGIN * 2 + 3*SQUARE_WIDTH + 25);
      }
      // print message to reset
      if (game_state != UNFINISHED) {
          ctx.font = "20px Arial";
          ctx.fillText("Click the board to reset.", MARGIN * 2, MARGIN * 3 + 3*SQUARE_WIDTH + 10);
      }
    }
  }
}
```

In order to trigger `game_step()`, we will add an event listener to the canvas element"

```javascript
canvas.addEventListener('click', game_step);
```

### 8. Getting the Game State by Finding Three in a Row

Now we will fill in the functions `get_game_state()` and `find_three()`, starting with `find_three()`.

We will set yet another constant, `WINNING_COMBOS`, an array of arrays that contain the board array indeces of all of the possible ways to get three in a row.

```javascript
const WINNING_COMBOS = [[0,1,2], [3,4,5], [6,7,8], [0,3,6], [1,4,7], [2,5,8], [0,4,8], [2,4,6]];
```

```javascript
function find_three() {
  // iterate over every possible three-in-a-row combos
  for (i = 0; i < WINNING_COMBOS.length; i++) {
    var combo = WINNING_COMBOS[i];
    var a = board[combo[0]];
    var b = board[combo[1]];
    var c = board[combo[2]];
    // if there is a three in a row
    if (a != BLANK && a === b && b === c) {
      // return the array of board indices
      return combo;
    }
  }
  // if there is no three-in-a-row,
    // return [-1]
  return [-1];
}
```

We can now use `find_three()` to define `get_game_state()`:

```javascript
function get_game_state() {
  // search board array for three same marks in a row with find_three()
  var three = find_three();
  // if there are three in a row
  if (three[0] != -1) {
    // return the winner, X or O
      return board[three[0]];
  }
  // else if the game board is not full, return UNFINISHED
  for (i = 0; i < 9; i++) {
    if (board[i] == 0) {
      return UNFINISHED;
    }
  }
  // otherwise the game ended in a tie, so return TIE
  return TIE;
}
```


### 9. Adding a Mark to the Board

At this point, the game is entirely functional...but you have to look at the console to see who plays and where. Now we need to show the changes made to the board array on the grid.

We are going to use images of an "X" and an "O" to place on the board. You can find your own images or you can use [the ones that I am using](https://github.com/PeterEFrancis/canvas-games/tree/master/tictactoe). Either way, save them in the same directory as index.html and engine.js as "X.png" and "O.png".

Edit `add_mark(square_num)` as follows:

```javascript
function add_mark(square_num) {
  // use square_num to get the x and y coordinates for placing the image
  var x = MARGIN + SQUARE_WIDTH * (square_num % 3) + SQUARE_WIDTH * 0.2;
  var y = MARGIN + SQUARE_WIDTH * Math.floor(square_num / 3) + SQUARE_WIDTH * 0.2;
  
  // draw the image
  // create an image object
  var image = new Image();
  // set the image source depending on the 
  if (board[square_num] == X) {
    image.src = "X.png";
  } else {
    image.src = "O.png";
  }
  // add the image to the canvas
  image.onload = function() {
      ctx.drawImage(image, x, y, SQUARE_WIDTH * 0.6, SQUARE_WIDTH * 0.6);
  }
  
  // print to the console
  console.log(["X", "O"][current_player - 1] + " clicks square " + square_num);
}
```


### 10. Draw the Winning Line

Finally, all that is left is to draw a winning line when a player wins the game. It is important that the line be drawn on top of the last mark that was placed on the board. Since the mark is an image, we have to wait for it to load before it is placed on the canvas. This is done asynchronously (quite annoyingly), so we will need to draw the winning line only **after** a mark is loaded and placed.

We will define a function `draw_winning_line()` that we will call in `add_mark()` after the mark image is loaded and placed.

```javascript
image.onload = function() {
  // add the image to the canvas
  ctx.drawImage(image, x, y, SQUARE_WIDTH * 0.6, SQUARE_WIDTH * 0.6);

  // draw winning line
  draw_winning_line();
}
```

The `draw_winning_line()` function will first use `find_three()` to find a three-in-a-row. If we don't find any, we do nothing. If we do find a three-in-a-row, we use the the array returned to find the end points of the line to be drawn. For aesthetic reasons, we the shift the ends depending on what kind of line is being drawn (diagonal, horizontal, vertical) so that they start just outside the center of squares.

```javascript
function draw_winning_line() {
  // find three
  var three = find_three();
  // if we find three-in-a-row
  if (three[0] != -1) {
    // find endpoints of line
    x1 = MARGIN + ((three[0] % 3) + 0.5) * SQUARE_WIDTH;
    y1 = MARGIN + (Math.floor(three[0] / 3) + 0.5) * SQUARE_WIDTH;
    x2 = MARGIN + ((three[2] % 3) + 0.5) * SQUARE_WIDTH;
    y2 = MARGIN + (Math.floor(three[2] / 3) + 0.5) * SQUARE_WIDTH;
    // make adjustments
    // vertical
    if (x1 == x2) {
      y1 -= SQUARE_WIDTH * 0.2;
      y2 += SQUARE_WIDTH * 0.2;
    }
    // horizontal
    else if (y1 == y2) {
      x1 -= SQUARE_WIDTH * 0.2;
      x2 += SQUARE_WIDTH * 0.2;
    }
    // top-right to bottom-left diagonal
    else if (x1 == y2) {
      x1 += SQUARE_WIDTH * 0.2;
      y1 -= SQUARE_WIDTH * 0.2;
      x2 -= SQUARE_WIDTH * 0.2;
      y2 += SQUARE_WIDTH * 0.2;
    }
    // top-left to bottom-right diagonal
    else {
      x1 -= SQUARE_WIDTH * 0.2;
      y1 -= SQUARE_WIDTH * 0.2;
      x2 += SQUARE_WIDTH * 0.2;
      y2 += SQUARE_WIDTH * 0.2;
    }
    // draw line
    ctx.strokeStyle = "red";
    ctx.lineWidth = 15;
    ctx.beginPath();
    ctx.moveTo(x1, y1);
    ctx.lineTo(x2, y2);
    ctx.stroke();
  }
}
```


### 11. A Finished Product

You made it! Here is what index.html should look like now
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

and engine.js should be

```javascript
const canvas = document.getElementById("display");
const ctx = canvas.getContext("2d");

const HEIGHT = canvas.height;
const WIDTH = canvas.width;

const X = 1;
const O = 2;
const UNFINISHED = -2;
const TIE = -1;

const BLANK = 0;

const SQUARE_WIDTH = 100;
const MARGIN = 50;
const LINE_WIDTH = 4; // works best if this is even

const WINNING_COMBOS = [[0,1,2], [3,4,5], [6,7,8],
                        [0,3,6], [1,4,7], [2,5,8],
                        [0,4,8], [2,4,6]];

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
      var b = MARGIN + i * SQUARE_WIDTH - LINE_WIDTH / 2;
      ctx.fillRect(a, b, SQUARE_WIDTH * 3, LINE_WIDTH);
      ctx.fillRect(b, a, LINE_WIDTH, SQUARE_WIDTH * 3);
    }

    // reset current player
    current_player = X;
    ctx.fillStyle = "black";
    ctx.font = "50px Arial";
    ctx.fillText("It is X's turn", MARGIN * 1.5, MARGIN * 2 + 3 * SQUARE_WIDTH + 25);
}


canvas.addEventListener('click', game_step);

function game_step() {
  // check the game state with get_game_state()
  var game_state = get_game_state();
  // if the game is over
  if (game_state != UNFINISHED) {
    // reset via reset_game()
    reset_game();
    return;
  }

  // get the coordinate that was clicked
  var rect = canvas.getBoundingClientRect();
  var user_x = (event.clientX - rect.left) * (canvas.width / canvas.clientWidth);
  var user_y = (event.clientY - rect.top) * (canvas.height / canvas.clientHeight);


  // otherwise, if the user clicked on the board
  if (user_x > MARGIN && user_y > MARGIN && user_y < SQUARE_WIDTH * 3 + MARGIN && user_x < SQUARE_WIDTH * 3 + MARGIN) {

    // get the row and column that was clicked
    var row = ((user_y - MARGIN) - ((user_y - MARGIN) % SQUARE_WIDTH)) / SQUARE_WIDTH;
    var col = ((user_x - MARGIN) - ((user_x - MARGIN) % SQUARE_WIDTH)) / SQUARE_WIDTH;
    var square_num = row * 3 + col;

    // if the square is empty
    if (board[square_num] == BLANK) {

      // update the board array
      board[square_num] = current_player;

      // update the display with add_mark(square_num)
      add_mark(square_num);

      // check the game state again
      game_state = get_game_state();

      // reset context to update message
      ctx.clearRect(0, MARGIN + SQUARE_WIDTH * 3, WIDTH, HEIGHT - MARGIN * 2 - 3 * SQUARE_WIDTH);
      ctx.fillStyle = "black";
      ctx.font = "50px Arial";

      // if the game is not over,
      if (game_state == UNFINISHED) {
        // switch player
        current_player = X + O - current_player;
        // update message
        ctx.fillText("It is " + (current_player == X ? "X" : "O") + "'s turn", MARGIN * 1.5, MARGIN * 2 + 3*SQUARE_WIDTH + 25);
      }

      // if a player won
      else if (game_state == X || game_state == O) {
        // update message
        ctx.fillText((current_player == X ? "X" : "O") + " wins!", MARGIN * 2.5, MARGIN * 2 + 3*SQUARE_WIDTH + 25);
      }

      // if it is a draw
      else {
         // update message
        ctx.fillText("Draw!", MARGIN * 2.8, MARGIN * 2 + 3*SQUARE_WIDTH + 25);
      }
      // print message to reset
      if (game_state != UNFINISHED) {
          ctx.font = "20px Arial";
          ctx.fillText("Click the board to reset.", MARGIN * 2, MARGIN * 3 + 3*SQUARE_WIDTH + 10);
      }
    }
  }
}


function get_game_state() {
  // search board array for three same marks in a row with find_three()
  var three = find_three();
  // if there are three in a row
  if (three[0] != -1) {
    // return the winner, X or O
      return board[three[0]];
  }
  // else if the game board is not full, return UNFINISHED
  for (i = 0; i < 9; i++) {
    if (board[i] == 0) {
      return UNFINISHED;
    }
  }
  // otherwise the game ended in a tie, so return TIE
  return TIE;
}

function find_three() {
  // iterate over every possible three-in-a-row combos
  for (i = 0; i < WINNING_COMBOS.length; i++) {
    var combo = WINNING_COMBOS[i];
    var a = board[combo[0]];
    var b = board[combo[1]];
    var c = board[combo[2]];
    // if there is a three in a row
    if (a != BLANK && a === b && b === c) {
      // return the array of board indices
      return combo;
    }
  }
  // if there is no three-in-a-row,
    // return [-1]
  return [-1];
}

function add_mark(square_num) {
  // use square_num to get the x and y coordinates for placing the image
  var x = MARGIN + SQUARE_WIDTH * (square_num % 3) + SQUARE_WIDTH * 0.2;
  var y = MARGIN + SQUARE_WIDTH * Math.floor(square_num / 3) + SQUARE_WIDTH * 0.2;

  // draw the image
  // create an image object
  var image = new Image();
  // set the image source depending on the
  if (board[square_num] == X) {
    image.src = "X.png";
  } else {
    image.src = "O.png";
  }
  image.onload = function() {
    // add the image to the canvas
    ctx.drawImage(image, x, y, SQUARE_WIDTH * 0.6, SQUARE_WIDTH * 0.6);

    // draw winning line
    draw_winning_line();
  }

  // print to the console
  console.log(["X", "O"][current_player - 1] + " clicks square " + square_num);
}


function draw_winning_line() {
  // find three
  var three = find_three();
  // if we find three-in-a-row
  if (three[0] != -1) {
    // find endpoints of line
    x1 = MARGIN + ((three[0] % 3) + 0.5) * SQUARE_WIDTH;
    y1 = MARGIN + (Math.floor(three[0] / 3) + 0.5) * SQUARE_WIDTH;
    x2 = MARGIN + ((three[2] % 3) + 0.5) * SQUARE_WIDTH;
    y2 = MARGIN + (Math.floor(three[2] / 3) + 0.5) * SQUARE_WIDTH;
    // make adjustments
    // vertical
    if (x1 == x2) {
      y1 -= SQUARE_WIDTH * 0.2;
      y2 += SQUARE_WIDTH * 0.2;
    }
    // horizontal
    else if (y1 == y2) {
      x1 -= SQUARE_WIDTH * 0.2;
      x2 += SQUARE_WIDTH * 0.2;
    }
    // top-right to bottom-left diagonal
    else if (x1 == y2) {
      x1 += SQUARE_WIDTH * 0.2;
      y1 -= SQUARE_WIDTH * 0.2;
      x2 -= SQUARE_WIDTH * 0.2;
      y2 += SQUARE_WIDTH * 0.2;
    }
    // top-left to bottom-right diagonal
    else {
      x1 -= SQUARE_WIDTH * 0.2;
      y1 -= SQUARE_WIDTH * 0.2;
      x2 += SQUARE_WIDTH * 0.2;
      y2 += SQUARE_WIDTH * 0.2;
    }
    // draw line
    ctx.strokeStyle = "red";
    ctx.lineWidth = 15;
    ctx.beginPath();
    ctx.moveTo(x1, y1);
    ctx.lineTo(x2, y2);
    ctx.stroke();
  }
}
```

Now that you're done, play! Be sure to look out for any errors or ways that you can improve your game. If you are looking for an extra challenge, try adding an undo button.