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











