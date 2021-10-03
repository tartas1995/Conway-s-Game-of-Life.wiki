# Game
this is a dependency-free javascript implementation of [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life). 
## What do I mean with "dependency-free"?
I mean that I don't use any frameworks or libraries. I use e.g. Web Workers, which are not supported by Opera Mini (at the time of writing this). So one could argue that it was some dependencies if one want to do so.
## Controls
### Camera
```
to zoom = scroll
to move (with mouse) = click and drag 
to move (with keyboard) = wasd or arrow keys
```
### game control
```
to pause = [SPACE] or [P] or click on the "Play/Pause" Button on the screen
to freeze = [F] ("freeze" stops the drawing of frames and stops the game;
                 only really useful of people that want to "debug")
to toggle cell = click on cell
to change MS between steps = open the console and type "game.updateMS(x)"; 
                             X being the amount of MS between Steps.
```
