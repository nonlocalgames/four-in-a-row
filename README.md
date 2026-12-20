# FOUR IN A ROW

A self-contained, responsive Four in a Row (Connect Four) game for two local players.

- Single `index.html` file — no build step, external assets, or dependencies.
- No animations or transitions.
- Landscape screens use 7 columns × 6 rows.
- Portrait screens use 7 rows × 6 columns (the board rotates; discs drop from the left).
- Winning four highlighted in gold with check marks.
- Tap, click, or keyboard controls.
- Reset button starts a new game.

## Play

Open `index.html` directly in a browser, or serve the folder locally:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000/>.

## Controls

- **Landscape:** select a column to drop a disc.
- **Portrait:** select a row to drop a disc from the left.
- **Keyboard:** Tab to a cell; use arrow keys to move; press Enter or Space to drop.
- **Reset:** starts a new game with Red to move.
