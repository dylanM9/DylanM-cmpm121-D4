# Design

Description of project and choices made throughout. To be updated when game is changed.

## Target

_Our character is a pizza rat (a rat who eats pizza), when they eat the pizza they're tail grows. It lives in the NYC Subway and we'll see how playing feels like._

## Menu choices

Two items from two different groups (see the D4 guide's "The menu" tab).

| Item | Group | Done when (in your words) |
| --- | --- | --- |
| _Levels in text files_ | _Language_ | _There will be at least 2 different maps a player can navigate between and play_ |
| _Powerup_ | _Systems_ | _Three different flavors of pizza that each give your character a different ability, butilt off of a common interface_ |
| _Enhanced models_ | _Bonus_ | _Add some wacky cool totally tubular low-poly 3D models to spice up the visuals. Hell yeah! Also, Adam said this is cool during 4pm seciton on 12/3/26, so I hope he's cool with this :D_ |

## Words we use

Each word your project uses, what it means, and where it lives in code. A few are
already here from the starter; keep them accurate as you change things.

| Word | Meaning | In code |
| --- | --- | --- |
| cell | one square of the grid | `Vector2i` |
| session | one run at the game, from the first tick until it ends; owns the board and the dragon | `Session` in `core/session.gd` |
| tick | one step of the rules; the dragon moves one cell | `Session.tick()`, `Dragon.tick()` |
| tile kind | what a cell is made of, such as `floor` or `wall` | `Board.TILES`, `TILES` in `tools/build_art.py` |
| piece | one model in the kit: head, straight, turn, tail | `Kit.Piece`, `PIECES` in `tools/build_art.py` |
| score | the value and label the stores and showcases the amount of pizza eaten | `score` in `session.gd` and `main.gd` |
| collectables |  | The storage system for the voxel tiles that can be consumed. Currently food and hypothetically power ups | | `build_art.py` in `.tools`|


## Where things live

`app/main.gd` is where the game is run and drawn.
`core/session.gd` are where the generl rules are set. 
Rules for the Dragon and Borad are set in their respective files `core/dragon.gd` and `core/board.gd`


## Adding a tile kind

 Add a unique letter and name plus a hex code to `make_materials` in `tools/build_art.py`. In the same file place it into the `TILES` array and you are good to add it to any of the designs (`build_blank`).

## Patterns, and what they bought us

We used the command pattern to handle inputs into the game. All inputs are handled by `_unhandled_input` which calls differnet helper functions based in the button pressed. This allows the code keep from becoming redudant when adding all of the interable buttons (ex. all arrow keys) and prevents the Long Class code smell while still being easy to read and understand.

## One idea we carried over

- _**Seperating rules from running game** If your rules are mixed throughout your game you are forced to change many file any time you want to change anything in your game._
- _**Rules belong to their own class** To solve this you create files that specfically hold rules for both the entire game and for specific types of game object. Here this would be session for general game rules, dragon for rule on the dragon object, and board for the board rules._
- _**The mechanism:** Other that the language being written in this specfic idea did not feel too different from our TypeScript examples._

## Sources we relied on

Claims about how Godot or Blender behaves, checked against the documentation for the
versions we run (Godot 4.7, Blender 5.2). Add a row when a decision depends on one.

| Claim | Source (link) | How we checked it |
| --- | --- | --- |
|vector2i | [Godot Documentation](https://docs.godotengine.org/en/stable/classes/class_vector2i.html) | Saw the concept being used for prebuilt parts of the game and wanted to understand how it works before implementing food |
