# Background
**Gotta Type ‘em All** is a twist on the original **Typing of the Dead** arcade game. In the classic game, the player’s objective is to stop zombies from reaching the player character by typing displayed words assigned to each zombie. Much of the game mechanics should be the same in **Gotta Type ‘em All**, however the theme should be catching **Pokemon**. There are two very simple rules for the player:
* Type the words on each Pokemon before they reach their end destination (“escape”) and score points.
* The game ends when a certain number of Pokemon escape.

There are additional game designs that can be included as stretch goals, such as increased difficulty and bonus life. A comprehensive list will be outlined in the Functionality & MVP and Bonus Features sections.
# Functionality & MVP
In Gotta Type ‘em All , users should be able to:
* Start a game session from a lobby home screen.
* See Pokemon sprites with words display on screen.
* Have type input to clear words on the screen.
* Input a name before entering a game for leaderboard tracking.
* Accrue points in-game to be placed in the leaderboard.

In addition, this project should include:
* An About modal describing the background and rules of the game
* A production README

# Wireframes
(Wireframe visual coming soon)
This app should consist of a single screen with a game board, all other elements overlapping the game board as buttons. Selecting each button should open a modal. The About should describe the background and rules of the game, and include nav links to my Github, LinkedIn, and AngelList. There should be a text input intended for saving a username. The Play button should clear all overlapping elements and start the game on the existing game board. 

# Architecture and Technologies
This project should be implemented with the following technologies:
* `JavaScript` for game logic,
* `Canvas` for rendering the game, sprites, and animations.
* `HTML` and `CSS` to render and style the page.
* `Browserify` to bundle js files.
* `Firebase` to store leaderboard data.

In addition to the entry file, the following scripts should be involved in this project:
* `game.js`: this script will handle initializing the game and handling game logic.
* `pokemon.js`: the Pokemon class, responsible for drawing Pokemon and their associated words.
* `trainer.js`: the Trainer class, responsible for drawing a Pokemon trainer. Represents the player.
* `leaderboard.js`: the Leaderboard class, responsible for drawing the leaderboard and displaying stats using Firebase.
* `Pokedex.js`: dictionary that holds Pokemon objects. 

# Implementation Timeline
**Day 1**: Setup all necessary Node modules, including getting webpack up. Write a basic entry file and the bare bones of all scripts outlined above. Learn how to use Google Firebase.

**Day 2**: Make a basic Firebase connection with leaderboard.js. Setup the Pokemon objects in Pokedex.js. 

**Day 3**: Draw a canvas for the game. Create and render the buttons and modals that overlap the game canvas.

**Day 4**: Get the game to render a single Pokemon, then with an associated word. Time permitted, continuously render Pokemon.

**Day 5**: Get the game to render the Pokemon trainer. Create an input field for the user. Create the game logic to handle user input and detect for valid words. 

**Day 6**: Handle game over logic and saving data to display and update the leaderboard. Style the frontend, making it polished and professional.

## Bonus features
There are several ways to improve game design and readability:
* Add animating sprites for moving objects (Pokemon and Trainer).
* Add animations and effects to “catch” and clear Pokemon.
* Add a “level” scheme, where the user progresses through stages of increasing difficulty.
* Add a WPM UI element.
* Add toggle-able background music.

