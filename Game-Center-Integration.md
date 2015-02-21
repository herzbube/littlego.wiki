Architecture guidelines
-----------------------
- I would like to separate Game Center communication from the rest of the application as much as possible, similar to how I did it with `GtpClient`
- Let's create two new folders
  - src/gamecenter
  - src/command/gamecenter
- Move `GameCenterTurnBasedMatchHelper` to the first of these folders and rename it to something slightly more important-sounding :-). ...Helper kind of sounds like a class with only class (= static) methods. I'll call it `GameCenterTurnBasedMatchManager` so that I have a name to refer to, but you can name it differently, of course.
- Let `GameCenterTurnBasedMatchManager` be the main interface to the Game Center
- When the UI or any other part of the app needs to interact with Game Center, let the UI submit a command that encapsulates the interaction. The command interfaces with `GameCenterTurnBasedMatchManager` or other classes from the "gamecenter" module. The command can also do other things that may need to be done to change the app state.
  - One example of this that I can already see is the `switchTurn` method in `GameCenterTurnBasedMatchHelper`, which should be made into something like `SwitchTurnCommand`
- When a notification comes in from Game Center, let `GameCenterTurnBasedMatchManager` or some other class from the "gamecenter" module be the initial handler of the notification. The handler submits a command that "translates" the event into meaningful actions to change the app state
- If necessary or even convenient, add classes that wrap GameKit objects and add application-specific methods and properties. When I say "wrap" I want to express that I am an adherent to the "prefer composition over inheritance" design principle.


Design guidelines
-----------------
- Add a `GameCenterModel` class
  - Stores Game Center related application state such as "is the user currently authenticated to the Game Center"
  - Stores Game Center related user preferences
  - Is tied into the preferences loading/saving mechanism just as the other model classes are
- Add a `GameCenterGame` class
  - Represents a Game center match. Not to be confused with `GoGame`, which (along with its cluster of classes) is the in-memory model of an actual game.
  - Has an ID (probably provided by GameKit)
  - Contains the game parameters specified when a new game is started
  - Contains the game state (e.g. WaitingForMatchMaking, WaitingForTurn, etc.)
  - Contains references to the 2 players involved in the game (probably one of the references needs to be nil during match-making)
  - Contains the last move made
  - Contains which of the two players made the last move
  - Can be archived as a .plist
  - Let `GameCenterModel` manage `GameCenterGame` objects, unless `GameCenterModel` threatens to turn into a monster class :-) in which case I would prefer to have a separate model class.
- Add a `GameCenterPlayer` class
  - Has an ID (provided by GameKit)
  - Has a name (provided by GameKit)
  - Not sure how this connects to the already existing `Player` class. Subclassing might be OK in this case, but I can also imagine to create a `Player` object on the fly when an actual `GoGame` is started
  - Let `GameCenterModel` manage `GameCenterPlayer` objects, unless... (see comment under `GameCenterGame`)


Storage guidelines
------------------
- Each Game Center game should store its data in a sub-folder (see it as some sort of document bundle)
- When the local player makes his move, store both the .sgf and an archived representation of `GoGame` (a .plist) in the bundle. The reason for the `GoGame` .plist is that it can be loaded MUCH faster than the .sgf. The classic "Blood-vomiting Game" with 246 moves on a 19x19 board requires 7.4KB for the .sgf and 62KB for the .plist. Let's round this up to 100 KB per game (for future growth of the .plist) and assume a full set of 60 concurrent games, and we arrive at merely 6 MB of required storage.
- It might also be a good idea to store the archived `GameCenterGame` as a .plist in the bundle instead of in `NSUserDefaults`. There are now two .plist files: The `GoGame` .plist and the `GameCenterGame` .plist.
- `GameCenterPlayer` objects should probably also not be stored in `NSUserDefaults` - there's too much in there already. It's probably better to archive them somewhere in a separate .plist.
- Location: Store things in the "Documents" folder if we want to give access to the data via iTunes. Otherwise store things in the "Application Support" folder
- Data submitted to GameKit: .sgf files are clearly below 64KB, so even together with one or two .plist files there is no danger of overstepping that limit. Even though the size limit is not a problem, it is probably still easiest to zip together multiple files into a single archive that can then be converted into a single `NSData` stream. ZipKit may even provide methods to zip directly to `NSData`.


UI guidelines
-------------
- A separate UI area is needed to manage Game Center games
  - Either an entirely new tab titled "Game Center" (or maybe some catchier name). This requires a new icon.
  - Or expanding the "Archive" tab, adding a segmented control to the navigation item at the top of the screen (replacing the current title "Archive") which lets the user switch between archived games, and Game Center matches. This requires a new name for the "Archive" tab.
- A new action to submit a Game Center game turn is required on the Play tab (see towards the end of use case UC3)


Use cases
---------
UC1. User views Game Center games

1. User navigates to list of Game Center games
2. Application lists all games currently in progress, including their current status (WaitingForMatchMaking, WaitingForTurn, etc.). Sort order is alphabetical, by opponent's name. In a future version this may be expanded to other sort orders.
3. User selects a game
4. Application displays the game details (e.g. game parameters)
5. Application offers actions appropriate for the current game state (e.g. play a move if it is his or her turn, review the game state before he turned the game over to the opponent, abandon the game, etc.)
5. User navigates back to list of games
6. Application again displays list of games


UC2. User starts a new Game Center game (simplified, leaving out Game Center mechanics like invites, auto-match or declines)

1. Initiating user selects game parameters
2. Application creates new Game Center game. Document bundle contains an .sgf (with no moves, but with board size, handicap and komi), a `GameCenterGame` .plist and a `GoGame` .plist.
3. Application initiates the Game Center match-making process. Data submitted to GameKit consists of the .sgf  and the `GameCenterGame` .plist.
4. Opponent selects game offer (TODO: where?)
5. Application extracts .sgf and `GameCenterGame` .plist to a temporary location, restores the `GameCenterGame` object from the .plist archive, and displays the game parameters
6. Opponent reviews game parameters, then decides to accept or reject
7. If opponent rejects the use case ends.
8. If opponent accepts, and if it is opponent's turn, opponent must play first move. If opponent aborts playing the first move the use case ends.
9. Application updates .sgf and `GameCenterGame` .plist if opponent played first move
10. Application creates new Game Center game and permanently stores the updated .sgf, `GameCenterGame` .plist and a newly created `GoGame` .plist.
11. Application submits response to match-making process to Game Center. Data submitted to GameKit consists of .sgf and `GameCenterGame` .plist
12. Device of initiating user receives response
13. Application extracts .sgf and `GameCenterGame` .plist and updates existing Game Center game
14. Game Center displays notification to user
15. User navigates to list of Game Center games
16. Application displays updated game status


UC3. User loads a Game Center game

1. User loads a Game Center game from the game details screen, either to play a move (if it is his turn), or to review the game (if it is not his turn)
2. If there are unsaved changes the application displays a warning. If the user confirms the current game is lost and the use case proceeds. If the user does not confirm the load command is cancelled and the use case ends.
3. Application first tries to restore the game from the saved `GoGame` .plist. If successful, go to 7.
4. Application deletes `GoGame` .plist
5. Application falls back to loading the game from the saved .sgf. Some of the data required to create a GoGame is not in the .sgf (Ko rule, scoring system). Application uses data from `GameCenterGame` .plist for this.
6. Application saves `GoGame` .plist
7. If it is user's turn and ...
  - 7a. ... if GoGame was restored from `GoGame` .plist: The state in the `GoGame` .plist does not include the move played by opponent. The application uses the "last move" information from the `GameCenterGame` .plist to play opponent's move on top of the restored `GoGame`.
  - 7b. ... if GoGame was created by loading from .sgf: The .sgf already includes the move played by opponent.
8. If it is not user's turn
  - 8a. User can perform all actions except those that change the game. For instance, user can score, save game, display game info or move to old board positions, but user cannot play, let the computer play, discard or resign.
  - 8b. Saving the game creates a new archived game
  - 8c. If the user performs any action that causes a new game to start (e.g. load game from archive) all changes are lost. The use case ends.
  - 8d. The use case ends anyway since there is nothing else the user can do
9. If it is user's turn
  - 9a. User can perform all actions except letting the computer play
  - 9b. Saving the game creates a new archived game
  - 9c. After user plays a move or resigns, user can not play a second move or resign, but user can discard to take back the move, or undo resign.
  - 9d. If the user performs any action that causes a new game to start (e.g. load game from archive) all changes are lost. The use case ends.
  - 9e. User must submit the move to continue with the use case
10. The application updates the .sgf, `GameCenterGame` .plist and `GoGame` .plist
11. Application submits move to Game Center. Data submitted to GameKit consists of .sgf and `GameCenterGame` .plist
12. Loaded game remains the same. If user does nothing else in the meantime he will be able to continue playing when opponent responds.
13. Device of opponent receives response
14. Continue with UC7


UC4. User deactivates application while Game Center game is loaded

1. Application saves state as usual. Information includes which Game Center game is currently loaded.


UC5. Game Center authentication

1. User launches application
2. Application triggers Game Center authentication in the background
3. Game Center informs the application of the result via the authentication handler
  - 4a. Authentication succeeds: User can perform all Game Center related activities. The use case ends.
  - 4b. Authentication fails: User cannot perform any Game Center related activities. The use case continues.
5. User navigates to Game Center related UI area
6. Application displays note that Game Center authentication failed
7. User taps button to log in
8. Application displays Game Center login view controller
9. User authenticates
10. See 4a and 4b for possible outcomes

Variation: User activates application. In this scenario Game Center triggers authentication on its own and informs the application of the result via the authentication handler.


UC6. Application activates in response to turn event

1. Application is not active
2. Game Center receives turn event
3. Application activates in response to turn event
4. Application extracts .sgf and `GameCenterGame` .plist and updates existing Game Center game
5. Application checks application state
6. If currently loaded game is the Game Center game for which the turn event is received, the application updates the current game in progress as follows.
  - 6a. Application terminates scoring mode if it is enabled. Any scoring information is lost.
  - 6b. Application moves the game to the last board position if an earlier board position is selected.
  - 6c. Application plays the opponent's move as described in UC3.
  - 6d. The use case ends.
7. If currently loaded game is not the Game Center game for which the turn event is received, the application runs the "Load Game Center game" command with the following possible outcomes.
  - 7a. If there are unsaved changes the application displays a warning. If the user confirms the current game is lost and the use case proceeds. If the user does not confirm the load command is cancelled and the use case ends.
  - 7b. The Game Center game is loaded as if the user had triggered the action (see UC3).


UC7. Application already active when turn event is received

1. Application extracts .sgf and `GameCenterGame` .plist and updates existing Game Center game
2. Game Center displays notification to user
3. Application does not take any actions in order not to disturb the user's current actions.
4. If user does not respond to notification: The use case ends.
5. User responds to notification by navigating to list of Game Center games
6. Application displays updated game status


Identified problems
-------------------
- Timing at startup
  - `GameCenterTurnBasedMatchHelper` authenticateLocalUser is invoked synchronously from `ApplicationDelegate` before `SetupApplicationCommand` has had a chance to run
  - `GameCenterTurnBasedMatchHelper` installs the authentication handler on the `GKLocalPlayer` object
  - Apparently the handler is then invoked asynchronously because I see `SetupApplicationCommand` called before the authentication handler is invoked.
  - Without a mechanism that guarantees synchronization, however, it is my opinion that it is merely coincidence that `SetupApplicationCommand` is run first
  - I would like to see game center authentication be triggered at a more appropriate place, for instance somewhere in `SetupApplicationCommand`?
  - A synchronization mechanism may still be needed
  - Also `GameCenterAuthenticationCommand` is async but interacts with UIKit - this is bad! `GameCenterAuthenticationCommand` should probably switch internally to the main thread (`performSelectorOnMainThread`). Or even better: Not use any UI stuff at all, as outlined in UC5.
  - Final note to self: The whole startup mechanism has become almost insanely complicated. I should *really* start to think about simplifying things!
- Do not show the loading HUB when app is activated in response to turn event (see UC6)


Open questions
--------------
- End of game
  - Yes, there definitely needs to be some kind of exchange
  - We should exchange the following data
    - List of dead stones
    - List of seki stones
    - To simplify things, probably also some kind of "dirty" flag, i.e. to indicate whether the other player changed something
  - If both players don't change anything, the application could automatically declare that the game is done. But maybe this is too harsh, scoring is a sensitive area for many people... the question is how to do it then? How do other Go servers handle this?
  - We probably also need some maximum number of exchanges, otherwise one player can prevent the game from ever ending. Again, how do other Go servers handle this?
- How can people communicate? This may be important during scoring.
- How do we deal with abandoned games? What constitutes an abandoned game?
- How does ELO rating work? Where is this rating done? Where is it stored? In Game Center?
- What happens if a Game Center player changes his name? This is relevant because our Player objects use the "displayName" property of `GKPlayer`. Is this possible at all?
- Do we need a mechanism where an abandoned game needs to be "connected" to a different Game Center player? For instance, a remote party got confused and had to create a new game center identity. Is this possible at all?
- Player database management
  - When do players get removed from the player DB? Do we want to keep a record of past games?
  - Can the player database grow too large to be stored in a .plist?
- Memory management: Do we need to retain Game Center objects? Where?
