# Lizzie v0.6+ (v0.7 preview)

# New feature

- The New UI layout that used multiple independent panes that can be dragged out.
  (Press Alt+W to Turn On Design Mode that can be dragged out the Pane and Press Alt+W again to Turn off Design Mode).
- Add Config dialog (press Ctrl+X to open)
- Add Gtp Console Dialog (Press E to toggle and Auto Start if turn on the option 'print-comms')
- Support the Leela Zero 0.17, Press 'L' to toggle lcb & Winrate by @yzyray
- Support the KataGo
-- Support the KataGo non-square boards (press Ctrl+X to setup)
-- Support the KataGo greater than 25x25 board
-- Merged the more support the KataGo by @yzyray and @kaorahi
- Support view some online go games (press Q and input the game url)
- Support Change the Move by shortcut Alt+M.
- Add the Avoid/Allow Dialog (Alt+A) for the Leela Zero next. (Will replace in the officil version)
- Allow change the komi by the GameInfo (press I) and the GtpConsole (press E)
- Support the remote ssh command line.
- Support more board size and can change by config dialog.
- Allow control branch move when mouse over
- Support pre-load the engine
- Refresh the engine info when change in the ConfigDialog
- Update play against AI (Press N), allow continue from current move
- Reduce the board margin
- Add Best Move & Branch Limit
- Double Click the Move to Jump
- Support persisted the window position
- Show the visits per second in the title bar.
- Support replay branch when press key 'R', replay interval by option 'replay-branch-interval-seconds' by @phiming
- Press '[' and ']' to adjust the main board position by @phiming
- Change some description
- Logo icon

# Bug fixed

- Fixed sgf tt pass bug
- Fixed sgf escape char process
- Fixed some issue for sgf parse
- Fixed clear board issue
- Fixed command quote issue

# Language
- ja_JP, ko, es, pl_PL, ru_RU

# Config item
- panel-ui(true): panelUI
- hold-bestmoves-to-sgf(true): holdBestMovesToSgf
- show-bestmoves-by-hold(true): showBestMovesByHold
- replay-branch-interval-seconds(1.0): replayBranchIntervalSeconds
- color-by-winrate-instead-of-visits(false): colorByWinrateInsteadOfVisits
- board-position-proportion(4): boardPositionProportion
- limit-best-move-num(0): limitBestMoveNum
- limit-branch-length(0): limitBranchLength
- min-playout-ratio-for-stats(0.0): minPlayoutRatioForStats
- show-lcb-winrate(false): showLcbWinrate
- show-katago-scoremean(true): showKataGoScoreMean
- show-katago-boardscoremean(false): showKataGoBoardScoreMean
- katago-scoremean-alwaysblack(false): kataGoScoreMeanAlwaysBlack
- katago-notshow-winrate(false): kataGoNotShowWinrate
- show-katago-estimate(false): showKataGoEstimate
- show-katago-estimate-bysize(false): showKataGoEstimateBySize
- show-katago-estimate-onsubbord(true): showKataGoEstimateOnSubbord
- show-katago-estimate-onmainboard(true): showKataGoEstimateOnMainbord
- TODO: scoreMeanLineColor
- gtp-console-style: gtpConsoleStyle

# New key shortcut
- Ctrl+X: open the config dialog
- E: toggle the gtp console dialog
- Q: open the online dialog
- L: toggle show winrate/LCB
- K: toggle the color by visits/winrate
- R: replay the branch
- []: move the board
- Alt+A: open the avoid move dialog
- Alt+M: open the change move dialog
- Alt+W: toggle the pane UI design mode
- Alt+Z: toggle the sub board


  The New UI layout that used multiple independent panes that can be dragged out.
  (Press Alt+W to Turn On Design Mode that can be dragged out the Pane and Press Alt+W again to Turn off Design Mode).
  Split the original single frame into the following panes:
    Main Board
    Basic Info
    Winrate
    Sub Board
    Variation Tree
    Comment
    ![image](https://user-images.githubusercontent.com/42595514/56209341-e32ffa80-6085-11e9-8df6-bb547740e9a7.png)

    At the same time, each Pane, like the JToolBar, can be dragged out to be a separate window so that we can display     

    them on different displays. The window will restore a pane when the window be closed.
    ![image](https://user-images.githubusercontent.com/42595514/56209512-5afe2500-6086-11e9-85c6-6fcdda3ae369.png)

Avoid/Allow Dialog (Alt+A):
![image](https://user-images.githubusercontent.com/42595514/54686890-42692080-4b55-11e9-93ab-14fe3020c527.png)

Gtp Console Dialog (press E or  Auto Start if turn on the option 'print-comms')):
![image](https://user-images.githubusercontent.com/42595514/54681762-21e69980-4b48-11e9-9cb4-c7b8020090d2.png)

Change Move Dialog (Alt+M):
![image](https://user-images.githubusercontent.com/42595514/54686747-f4ecb380-4b54-11e9-9a5f-341844e7ef4f.png)

Config dialog (Press Ctrl+X):
![image](https://user-images.githubusercontent.com/42595514/48660687-03409b00-eaa1-11e8-995e-6017136b88e3.png)
Engine wizard (Click '...' button:
1) Choose a engine:
![image](https://user-images.githubusercontent.com/42595514/48629084-acc95300-e9f3-11e8-9ac3-da0ce969fe2c.png)
2) Choose a weight file:
![image](https://user-images.githubusercontent.com/42595514/48629089-b3f06100-e9f3-11e8-94bb-88560f81fd3e.png)
3) Setup parameters:
![image](https://user-images.githubusercontent.com/42595514/48629111-bfdc2300-e9f3-11e8-9bb4-95adf3518cdf.png)

Replay branch
![41](https://user-images.githubusercontent.com/35087044/47603812-90a14a00-da23-11e8-8bf9-b8c225911149.gif)



# Lizzie v0.6

# New feature

- Support for displaying Sgf comments: press key 'T' to toggle comment graph
- Support read and write the Sgf with variations and more properties (TR, SQ, CR, MA, LB, MN and AW/AB/AE of Move)
- Support switch multiple engine heights
	"engine-command": "./leelaz --gtp --lagbuffer 0 --weights %network-file",
	"engine-command-list": [
	"./leelaz --gtp --lagbuffer 0 --weights leelaz_172_b1c",
	"./leelaz --gtp --lagbuffer 0 --weights human_best",
	"./leelaz --gtp --lagbuffer 0 --weights elf_1_62b",
	"./leelaz --gtp --lagbuffer 0 --weights leelaz_157_d35"
	],
- Support for custom theme and font, update new board and background
- Support save the winrate etc. into the comment of Sgf (need turn on "append-winrate-to-comment" in the config.txt)
- Support only display last move number: press key 'M' to toggle
- Support use mouse click to navigate in variation graph
- Support blunder bar in the winrate graph: press key Ctrl+W to toggle large winrate graph
- Support new key shortcut: Ctrl+Left(To branch top), Ctrl+Shit+Up/Down(To previous/next comment node), Ctrl+Home(To 

clear board)
- Support use different color to indicate move node in variation graph: press key 'Y' to toggle black/white color; press 

key Ctrl+T to toggle comment node
- Support detect the sgf/gib file encoding
- Support new move number in the branch, toggle by option 'new-move-number-in-branch'
- Enhance the variation graph display
- Fixed wrong winrate when playing a handicap game
- Fixed: Display latest stone for ghost dead stone
- Fixed some display issues
- Allow user turn on/off the border by option 'show-border', default is turn off.
- New theme 'yasnaya' by @ParmuzinAlexander

# New config option

## Support config.txt
- show-border(false): Show border
- only-last-move-number(0-All move number): Only show last move number
- new-move-number-in-branch(true): New move number in the branch
- large-winrate(false): To toggle large winrate graph show
- show-blunder-bar(true): Show blunder bar
- weighted-blunder-bar-height(false): The move change below 50% increases the display height, and the above 50% reduces 

the height. Currently only a simple weighted, the winrate change below 50% uses 75% of the display area, the above uses 

25% of the display area.
- dynamic-winrate-graph-width(false): To dynamically adjust the winrate graph width, when the move number is large, so 

can see clearly
- show-comment(true): Show the comment graph
- show-dynamic-komi: Show the dynamic komi by @alreadydone
- append-winrate-to-comment(false): To save the winrate etc. into the comment of Sgf
- show-coordinates(false): Show the coordinates

## Support config.txt & theme.txt
- black-stone-image: The black stone image path
- white-stone-image: The white stone image path
- board-image: The board image path
- background-image: The background image path
- font-name: The general font name
- ui-font-name: The UI font name
- winrate-font-name: The winrate font name
- solid-stone-indicator(false): Use solid current stone indicator
- shadow-size(100): The size of the shadow
- winrate-stroke-width(3): The stroke width of the winrate line
- winrate-line-color(Green): The color of the winrate line
- winrate-miss-line-color(Blue.darker): The color of the line that missed the winrate
- blunder-bar-color(255, 0, 0, 150): The color of the blunder bar
- minimum-blunder-bar-width(3): The minimum width of the blunder bar
- comment-background-color(0, 0, 0, 200): The background color of the comment graph
- comment-font-size(minimum-16): The font size of the comment
- comment-font-color(White): The font color of the comment
- node-color-mode(0): To toggle the node color mode (All node color -> only black -> only white)
- blunder-winrate-thresholds: The threshold list of the blunder winrate
- blunder-node-colors: The color list of the blunder node following the 'blunder-winrate-thresholds'
- show-comment-node-color(true): Show the node with the comment color
- comment-node-color(Blue.brighter): The color of the node with the comment


# New key shortcut

- D - Toggle show dynamic komi by @alreadydone
- M - Toggle show move number: [Not show] -> [All move number] -> [Only last move number]
- T - Toggle show comment graph
- Y - Toggle node color display: [All node color] -> [Only black] -> [Only white]
- Ctrl+0 - Switch default engine
- Ctrl+(1-9) - Switch engine
- Ctrl+W - Toggle large winrate graph
- Ctrl+T - Toggle show comment node color
- Ctrl+Left - Go to the branch top
- Ctrl+Home - Clear the board
- Ctrl+Shit+Up/Down - Go to the previous/next node with comment
