The games page should be implemented as follows.

**Controller**: Games

**Model**: Game

## Controller Actions:
* `games#list`: Shows a table of previous games. For each game, show the amount of players, the winner, and a link to see more details about that game (links to `games#show`). [Mockup Is Here](http://dl.dropbox.com/u/80891/HvZ/games1.jpg).
* `games#show`: The detailed results for a game. This page should contain as many of the following things as possible:
    * A count of players in each of the possible factions (humans, zombies, and deceased)
    * (Low priority for now) A graph showing the number of humans, zombies, and deceased over time
    * A list of Original Zombies
    * The entire scoreboard for that game. [See Scoreboard Mockup](http://dl.dropbox.com/u/80891/HvZ/registrations2.jpg)
    * Perhaps make this paginated, but I don't really care.
* `games#edit`: _(Admin Only)_ Allows modification of game properties such as short_name, registration_begins, registration_ends, game_begins, and game_ends, as well as provides links to other things. [Mockup Here](http://dl.dropbox.com/u/80891/HvZ/games2.jpg).
* `games#new`: _(Admin Only)_ Allows admins to set the initial properties of a game.
## Model Actions:
* None, yet.

***

As `games` is implemented, this document should be kept up to date with any methods added and what they do.