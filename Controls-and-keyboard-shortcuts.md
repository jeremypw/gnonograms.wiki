# Headerbar
The function of the headerbar controls are described in tooltips that appear when you hover the mouse over them and should be self-explanatory (if not, please file a issue report).

From left to right the headerbar controls are:

### 1. Close window  (Keyboard shortcut - `Ctrl-Q`)
The current puzzle is saved to a temporary file along with the current position and move hi story if in the middle of solving.  When the app is re-opened, you should be able to continue where you left off.

### 2. Open a saved puzzle (Keyboard shortcut - `Ctrl-O`)
The puzzle re-opens in the state in which it was saved.

### 3. Save the current puzzle (Keyboard shortcut to be implemented)
If previously saved or loaded from a file, saves the current state to the same file, overwriting the previous version. If a new puzzle a location to save is requested.

### 4. Save the current puzzle to a new file. (Keyboard shortcut - `Ctrl-S`)
A location to save is always requested.

### 5. Restart (Keyboard shortcut to be implemented)
If in design mode, the puzzle grid is cleared to empty.  If in solving mode, the working grid is cleared to unknown. In both cases, the move history is erased.

### 6. Undo (Keyboard shortcut to be implemented)
Goes back in history - reverts the changes to the most recently altered cell.

### 7. Redo (Keyboard shortcut to be implemented)
Goes forward in history - reverts the changes made by the most recent undo.

### 8. Undo errors (Keyboard shortcut to be implemented)
In solving mode, goes back in history (if necessary) until a state is reached where there are no errors in the working grid. Note that this may entail undoing some correct cells. Inactive in setting mode.

### 9. Solve by computer (Keyboard shortcut to be implemented)
The app attempts to solve the current puzzle from the clues and if successful gives a notification of the level of difficulty.  The working grid displays the final position reached (including indeterminate cells if there is more than one ambiguity).

### 10. Mode
There are three mode buttons. From left to right they are:

 * "SETTING" (Keyboard shortcut - `Ctrl-1`)
 * "SOLVING" (Keyboard shortcut - `Ctrl-2`)
 * "GENERATING" (Keyboard shortcut to be implemented)

When "SETTING" is selected, the grid shows the solution to the puzzle.  Drawing on the grid changes the clues accordingly. Cells are either filled (black) or empty (white).

When "SOLVING" is selected, the grid shows the current working position. Drawing on the grid does not change the clues.  Cells may be unknown (grey) as well as filled (blue) or empty (yellow).

When "GENERATING" is selected, the grid is cleared and the app attempts to generate a puzzle with the size and difficulty selected in the options.  This may take some time for large grids with high difficulty level.  The header bar displays a "Generating" label, a spinner and a cancel button.  Pressing the cancel button stops generating and returns to a cleared grid in the previous mode.  If generation succeeds, the app entered "SOLVING MODE".

### 11. Options
Clicking the options button displays a popup of the user adjustable parameters. Currently, these are:
 * Difficulty.  The relative difficulty of the generated puzzles can be selected from this drop-down list. This takes effect when the "GENERATING" mode is entered.
 * Board size.  The number of rows and columns may be changed using the sliders. This takes effect when the popup closes without cancelling.
 * Title. This gives a title to the current puzzle and is saved in the puzzle file.

To apply any changes press "Enter" or just click outside the popup.  To cancel any changes press "Escape".

# Grid
### Change cell (font) size
* Mouse:  Scroll up and down while holding `Ctrl` down.
* Keyboard: `Ctrl-minus` makes cells smaller, `Ctrl-plus` or `Ctrl-equal` makes cells larger.

### Move grid cursor
* Mouse:  Hover pointer over cell.
* Keyboard: Use arrow keys.

### Mark one cell FILLED
* Mouse:  Primary click.
* Keyboard: `F`.

### Mark one cell EMPTY
* Mouse:  Secondary click.
* Keyboard: `E`.

### Mark one cell UNKNOWN
* Mouse:  Double click or Middle click.
* Keyboard: `X`.

### Mark contiguous cells the same
* Mouse: Press and hold the required button.  Move the pointer over the cells to be painted.  Release button to end painting.
* Keyboard: Press and hold the required key. Use the arrow keys to move cursor over cells to be painted.  Release key to end painting.

# Clue labels
### Show degrees of freedom.
* Mouse:  Hover pointer over the clue.  A tooltip displays indicating the initial degrees of freedom for that clue calculated (for a row) from:

*DF = RowSize - BlockTotal - NumberOfBlocks + 1*.