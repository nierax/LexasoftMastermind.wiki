In this Wiki we provide the Lexasoft Mastermind Documentation.

This Project consists of two projects:
* ls-mm-core - Core implementation of the Master Mind Logic
* ls-mm-cli - Simple CLI sample application

## ls-mm-core
This core implementation of the logic provides the features needed, to implement a master mind game application.

### Model
This is the model of the master mind core implementation:
![Model of the master mind logic](https://raw.githubusercontent.com/nierax/LexasoftMastermind/master/design/model-logic.JPG)

Packages
* The logic is implemented within the package de.lexasoft.mastermind.core.
* The api to the loigc is situated in de.lexasoft.mastermind.core.api.

Hole
* Can be empty or hold a pin
* Pins can be put in and be removed
* Representation: de.lexasoft.mastermind.core.Hole<T>

Pin
* Has a color, which can not change
* It can be a color to guess or black or white as colors to answer
* Representations: de.lexasoft.mastermind.core.api.QuestionPin and de.lexasoft.mastermind.core.api.AnswerPin

Color
* Color has a range between 0 and the number of colors -1 in the game
* Color for the answer can just be 0 or 1 (white or black)
* Representation: de.lexasoft.mastermind.core.api.PinColor

Bank
* Gathers the holes of both questions and answers.
* The number of holes must be the same over the whole game.
* The number of holes is at least 4
* Consequently there are 2 forms: Questionbank and AnswerBank
* Representation: de.lexasoft.mastermind.core.AnyBank<T>

QuestionBank
* Has holes, which take the pins with the colors to guess
* Can compare itself with another QuestionBank and answer (rate the question)
* Representation: de.lexasoft.mastermind.core.QuestionBank

AnswerBank
* Has holes, which take the answer pins (black or white) to answer the question.
* Can signalize, when the answer is completely given.
* Representation: de.lexasoft.mastermind.core.AnswerBank

Move
* Represents one move in the game, combining question and answer.
* Move is open until question is complete and the answer is given
* Representation: de.lexasoft.mastermind.core.Move

Game Board
* All moves in the game, thus representing the whole game. 
* Can know solution. 
* All other information regarding the game, such as the number of colors, holes and moves are stored here.
* Always one move open to enter a question or answer, until the solution is found
* Takes an answer either by providing a question or an answer
* If the question is given, the answer can be given and than leading to the next move.
* Representation: de.lexasoft.mastermind.core.GameBoard
The Player is not yet being implemented, as the logic does not need this kind of object. It should be part of an application, that realises the game.
## ls-mm-cli
Simple CLI application to show, how to use the ls-mm-core.
The implementation is situated in the class de.lexasoft.mastermind.cli.MMCLI