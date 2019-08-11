# Summary

This wiki page contains material related to developing iMessage extension support. The corresponding ticket in the issue tracker is [issue #333](https://github.com/herzbube/littlego/issues/333)

# Comparison to Game Center Integration

There are, undoubtedly, certain similarities between an iMessage extension and the Game Center Integration feature that was requested a few years ago. Cf. the corresponding [wiki page](Game-Center-Integration) and [issue #164](https://github.com/herzbube/littlego/issues/164).

The main point probably is that Little Go is no longer in total control of how a game is managed:
* A game no longer happens on only one iOS device. Game data is transferred back and forth between two or more iOS devices via an external channel (Game Center or iMessage).
* Little Go is not in control of how the game data is transferred.
* Many iOS devices can be connected to the same Game Center or iMessage account. Two devices can therefore have different versions of the game data, i.e. data that refers to different states of the same game.
* Gameplay is asynchronous.

TODO: Any other similaries? Could also be technical, as soon as more is known about the actual mechanics of iMessage integration on the API level.

# Open questions

* What happens if an iMessage conversation contains more than two participants?
* What happens if a recipient does not have the app installed?
* What happens if a recipient has a different version of the app installed?

# Use Cases

### UC1. User starts a new iMessage game

1. Initiating user opens iMessage.
1. Initiating user selects message recipients. TODO: How do we deal with more than 1 recipient, i.e. the possibility of more than two players?
1. Initiating user selects the app symbol.
1. Initiating user selects "New game".
1. Application displays the "New game" screen within the iMessage context.
1. Initiating user selects game parameters.
1. Application creates new iMessage game. TODO: Where does the application store the game data?
1. Application shows the game board within the iMessage context so that the initiating user can now play the first move.

### UC2. User interacts with the game

1. User opens iMessage.
1. User selects the conversation that contains the game.
1. User selects the message that represents the current game state.
1. Application shows the game board within the iMessage context.
1. If it is not user's turn
    1. User can perform all actions except those that change the game. For instance, user can score, save game, display game info or move to old board positions, but user cannot play, let the computer play, discard or resign.
    1. Saving the game creates a new archived game.
    1. The use case ends since there is nothing else the user can do.
1. If it is user's turn
    1. User can perform all actions except letting the computer play.
    1. Saving the game creates a new archived game.
    1. After user plays a move or resigns, user can not play a second move or resign, but user can discard to take back the move, or undo resign.
    1. User must confirm the move or resignation to continue with the use case.
1. Application updates game data.
1. Application submits game data to iMessage.
1. Recipient devices receive game data.
1. iMessage on recipient devices displays notification to user.

### UC3: Scoring
* TODO: Write a use case that describes the interaction during scoring. The asynchronous interaction implemented in [lg4w](https://github.com/herzbube/littlego-web) is probably useful as a blueprint ([specs in German](https://github.com/herzbube/littlego-web/blob/master/doc/specs.md)). Some thoughts can also be found on the [Game Center Integration wiki page](Game-Center-Integration). 

### UC4: Setup board
* TODO: Write a use case that describes how the user can set up a board at the beginning of the game.
