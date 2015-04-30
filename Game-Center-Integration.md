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


Thoughts added April 29 2015
----------------------------

#### Game Center authentication

In response to the section "Identified problems" further up, I have thought a bit more about the process of Game Center authentication.

- Initiating the authentication process as early as possible, even before `SetupApplicationCommand` is executed, is OK.
- When Game Center invokes our authentication handler, we can store the authentication result somewhere (e.g. in `GameCenterModel`) where it will be picked up by "someone" when `SetupApplicationCommand` has finished executing.
- Two of the outcomes are final (user is authenticated, user is not authenticated) and need no other handling than setting the appropriate state, e.g. in `GameCenterModel`.
- The third outcome is when Game Center passes a view controller for logging in. When we process the result of the authentication process we simply present that VC. The result of that is, again, authenticated or not authenticated.


#### Different Game Center users on the same device

What I didn't think of in the original outline above is that different users can log in to Game Center on the same device. Not at the same time, but sequentially. This has some consequences...

First, we need to expand our storage mechanism with an additional hierarchy level, i.e. we need to store game data per user. It's probably best to have a separate folder for each user. Tempting as it is, I don't think we should use the Game Center player ID as the folder name. The Game Center Programming Guide strongly tells us to treat the player ID as an opaque token of unknown length and formatting, but folder names have certain restrictions (e.g. no "/" characters). I would therefore recommend keeping a map somewhere (e.g. `GameCenterModel`) that maps player IDs to folder names. When a new player ID is seen we need a mechanism to determine a folder name for that. A simple mechanism would be to use a pattern like this: "gcplayer-nnn", where "nnn" is a monotonously increasing number.

Second, when the app launches, or comes to the foreground from being in the background, it needs to check whether the currently authenticated Game Center user is the same as the one that was authenticated when the app was last sent to the background. If the current application state includes stuff that is specific to a Game Center user, then we need to discard that stuff. For instance:

- The user currently views a Game Center game. That game must be discarded. TODO: Can we possibly lose data here?
- The user currently views his list of Game Center games. The app must switch out the list with a list for the new player.


#### Access to Game Center games of un-authenticated users

Let's assume we have two Game Center users A and B. User A begins a Game Center game, then logs out of Game Center. Should we allow (read-only) access to user A's Game Center games while A is not logged in? Is the answer different or the same if user B logs in to Game Center?

Points to consider:

- Not allowing access simplifies the application
- Not allowing access may be tedious for the user: The user has to logout/login again in Game Center if all he wants to do is have a quick review of one of his games.
- Not allowing access may be a problem if a user forgets his game center password: In that case he would be permanently blocked from ever seeing again his old games.


#### ELO rating system

In response to ELO rating question in the section "Open questions" further up: As outlined in [issue #164](https://github.com/herzbube/littlego/issues/164) we clearly need a rating system for two things:

- Match-making (essential)
- Game Center leaderboards (less important)

Any rating system should be fine as long as we think it is fair. We should choose wisely because I expect it will be difficult to change the system once it has been established and people have invested effort in getting a better rank. But regardless of which system we choose, we can always expect criticism from competitive players - one suit never fits all.


#### End-of-game handling

Users agree on a set of game parameters when they start a new game (see UC2). These game parameters include a rule that determines how many consecutive pass moves are required to end the game.

- Option A: Two consecutive pass moves end the game.
- Option B (aka IGS rule): Three pass moves consecutive pass moves end the game.


UC8. End of the game

1. Users take alternate turns as described in UC3, until one of them makes a pass move with which the number of consecutive pass moves required to end the game is reached.
2. The application does not submit the pass move to Game Center as described in UC3. Instead, the application ends the game and activates scoring mode.
3. Continue with UC9.


#### Determining the score

Add information to the `GameCenterGame` class (see "Design guidelines" section further up) that describes the game score, which stones are dead and which stones are in seki.

UC9. Scoring phase

1. The application automatically activates scoring mode when the game ends (see UC8).
2. The user who made the last pass move can now prepare a scoring suggestion by marking stones that he thinks are dead or are in seki.
3. The application continuously updates the score in response to the user's actions.
4. The user can discard the pass move to take back the move at any time before he has submitted his scoring suggestion.
  - 4a. The application deactivates scoring mode.
  - 4b. All information from the scoring suggestion is lost.
  - 4c. The application reverts the game to in-progress.
  - 4d. The user must make a different move.
  - 4e. The use case ends.
5. The user must submit his pass move along with his scoring suggestion to continue with the use case.
6. The application updates the .sgf, `GameCenterGame` .plist and `GoGame` .plist
7. Application submits move and scoring suggestion to Game Center. Data submitted to GameKit consists of .sgf and `GameCenterGame` .plist
8. Loaded game remains the same. If user does nothing else in the meantime he will be able to continue playing when opponent responds.
9. Device of opponent receives response
10. The same sequence of events and actions (described in other use cases) occurs as if a normal move had been played, until the opponent finally has loaded the updated game in front of him.
11. Opponent sees pass move and scoring suggestion.
12. Opponent decides between one of the following actions:
  - 12a. Accept the scoring suggestion. The application submits the final score to Game Center. The use case ends.
  - 12b. Resume play. Continue with UC10.
  - 12c. Change the scoring suggestion. The use case continues.
13. Opponent changes the scoring suggestion by marking different stones as dead or in seki.
14. Opponent submits the new scoring suggestion to continue with the use case.
15. The use case continues with step 6.


#### Resolving life & death disputes

Users agree on a set of game parameters when they start a new game (see UC2). These game parameters include rules that determine how play is resumed after the game has ended, with the goal to resolve a life & death dispute that arose during the scoring phase.

- Option A (aka IGS rule): If the rule was selected that three consecutive pass moves end the game, this also determines that the game must be resumed by discarding the last pass move, and that play then continues with alternating moves. This is the same end-of-game and dispute resolution mechanics that is also used on IGS (Pandanet).
- Option B: If the rule was selected that two consecutive pass moves end the game, then players can agree that play must be resumed with _alternating_ moves.
- Option C: If the rule was selected that two consecutive pass moves end the game, then players can agree that play must be resumed with _non-alternating_ moves.


UC10. Resolving life & death disputes

1. User resumes play by doing one of the following:
  - 1a. If option A is in force: Discard the third pass move. If user is the alternate player it is now his turn.
  - 1b. If option B is in force: Select the "resume play" game action. If user is the alternate player it is now his turn.
  - 1c. If option C is in force: Select the "resume play" game action. It is always the user's turn.
2. If it is user's turn
  - 2a. User makes a move.
  - 2b. User submits move.
  - 2c. Application submits move to Game Center.
  - 2d. The use case ends.
3. If it is not user's turn
  - 3a. User submits game resumption.
  - 3b. Application submits game resumption to Game Center.
  - 3c. The use case ends.


#### Ending the game with 4 pass moves

Users agree on a set of game parameters when they start a new game (see UC2). These game parameters include a rule that specifies what happens if 4 consecutive pass moves are made:

- Option A: Nothing special happens.
- Option B: The game ends immediately. All stones on the board are deemed alive.

Option B is borrowed from the AGA rules. It is available only if the rule was selected that two consecutive pass moves end the game. The option lets players end a game "semi-gracefully", i.e. without forcing them to accept a specific scoring suggestion that they do not agree with.


#### Player not responding

Although it's not considered to be nice, a Player is always free to walk away from a game, leaving it unfinished. This can be resolved by giving the remaining player the option, after a certain amount of time, to ask for the game to be recorded as forfeited.

To keep this fair, players must agree when they start a new game (see UC2) how much time must elapse before the forfeit option becomes available.

Open question: How should we score a forfeited game in the leaderboards? As resignation? Or somehow differently?


#### Infinite loop of scoring suggestion exchanges

Another annyoing situation may arise if players cannot agree on a score, but neither player wants to resume play. To prevent this from becoming an infinite loop of scoring suggestion exchanges, we need to establish a "loop break condition".

I suggest that the condition is a maximum number of scoring suggestion exchanges. To keep things simple we could prescribe a fixed maximum, or we could let players agree on the maximum when they start the game (yet another game parameter, see UC2).

When the loop break condition is reached, I suggest that the behaviour is as if the "4 pass moves end the game" rule had taken effect, i.e. the game ends immediately, with all stones on the board deemed alive. This makes sense, IMO, because players are at the same impasse.


#### Infinite game due to stubborn player

A stubborn player may keep on playing instead of resigning or ending the game by passing. In the mild form the game becomes agonizingly prolongued for the other player, but eventually ends. In the virulent form the game never ends because the stubborn player keeps on playing indefinitely.

If the stubborn player is on the winning side, he is probably trying to maximize his score. Whatever his motives are, the losing player can simply resign to resolve the situation.

If the stubborn player is on the losing side, he might be trying to win despite all odds, or he might simply be a troll. To resolve this situation _fairly_ we would have to provide the winning player with an option to end the game, and still make sure that the game is recorded either as a win, or at least not recorded at all. Unfortunately such an option probably can't be implemented at all:

- Obviously, the option would have to be usable only by the player who is winning, otherwise the losing player might use it to back out of the game, or completely warp the result. Since the app is unable to reliably determine the score on its own, it is also impossible to provide the option to the winning player only.
- In addition, the option has the potential for being exploited: Someone who temporarily has the upper hand might use the option to end the game in his favor.

The question is: How do other online Go playing communities solve this problem? In a moderated environment it might be possible to flag/ban a troll, but we don't have such an environment.


#### More open questions

- Do we want to allow nigiri (randomly chosen player plays black) in even games?
- How do we handle resuming a Game Center game on a different device?
- Adding the "gamekit" capability in `Info.plist` indicates that the app _requires_ Game Center to run. Is this the right approach? Strictly speaking, the app is perfectly capable of running without Game Center, so if we make Game Center a requirement we unnecessarily limit the app to devices that have Game Center support. It is technically feasible to weakly link against the Game Kit framework, and to test for its presence at runtime. The [SDK Compatibility Guide](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/cross_development/Introduction/Introduction.html) describes how this can be done.
- Do we use the various UI screens provided by Game Center (e.g. the login screen) or do we design our own?
- Do we use custom Game Center sounds (esp. the one for invitation)?
- Do we need to make decisions about "Game Groups" in advance, or is it safe to wait and create groups later on, e.g. when a new version has an incompatible change? See the [Game Center Configuration Guide for iTunes Connect](https://developer.apple.com/library/ios/documentation/LanguagesUtilities/Conceptual/iTunesConnectGameCenter_Guide/Groups/Groups.html).
