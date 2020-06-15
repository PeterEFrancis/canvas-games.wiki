We will develop this Tic Tac Toe game in two files: one HTML file (index.html) and one javascript file (engine.html). The HTML file will hold the canvas element and any other objects outside the canvas that should be displayed on the game page. The javascript file will control the game.

### 1. File Setup

Create the index.html and engine.js file in the same directory. Open both the files in a text editor and open index.html in a web browser.

### 2. Create the Canvas Element

In index.html, set up a basic html page structure and set the page title to be "Play tic Tac Toe". In the body, make a center block, and inside, create an H1 heading that says "Tic Tac Toe" and a canvas element that is 400 px wide and 500 px tall, separated by a break, `<br>`. Set the border of the canvas to be `1px solid black`.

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
      <canvas width="400" height="500" style="border: 1px solid black"></canvas>
    </center>
  </body>
</html>
```

### 3. C


