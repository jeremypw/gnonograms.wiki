# Headerbar
The function of the headerbar controls are described in tooltips that appear when you hover the mouse over them and should be self-explanatory (if not, please file a issue report).

From left to right the headerbar controls are:

### 1. Close window
The current puzzle is saved to a temporary file along with the current position and move hi story if in the middle of solving.  When the app is re-opened, you should be able to continue where you left off.

### 2. Open a saved puzzle
The puzzle re-opens in the state in which it was saved.

### 3. Save the current puzzle
If previously saved or loaded from a file, saves the current state to the same file, overwriting the previous version. If a new puzzle a location to save is requested.

### 4. Save the current puzzle to a new file.
A location to save is always requested.

### 5. Restart
If in design mode, the puzzle grid is cleared to empty.  If in solving mode, the working grid is cleared to unknown. In both cases, the move history is erased.

### 6. Undo
Goes back in history - reverts the changes to the most recently altered cell.

### 7. Redo
Goes forward in history - reverts the changes made by the most recent undo.

### 8. Undo errors (solving mode only)
Goes back in history (if necessary) until a state is reached where there are no errors in the working grid. Note that this may entail undoing some correct cells.

### 9. Solve by computer
The app attempts to solve the current puzzle from the clues and if successful gives a notification of the level of difficulty.  The working grid displays the final position reached (including indeterminate cells if there is more than one ambiguity).

### 10. Mode
There are three mode buttons. From left to right they are "SETTING", "SOLVING" and "GENERATING". 

# Grid
## Move grid cursor