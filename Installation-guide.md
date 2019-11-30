### Installing
Download and install [Node](https://nodejs.org/en/) and [Processing](https://processing.org/) if you want to process the data yourself.<br>
A tutorial on how to prepare your own data with Processing can be found [here](https://www.youtube.com/watch?v=gX7U6WA7Ffk)<br>
The program runs on the browser using the P5 Library for Javascript, after installing Node run the command:<br>
`npm install -g browser-sync`<br>
Then cd into the project folder and run command: <br>
`browser-sync start --server -f -w`<br>
Then head in to localhost:3000 and open the console on your browser to see the model be trained for 5 epochs, and when it's done you can try to draw yourself in the canvas.
