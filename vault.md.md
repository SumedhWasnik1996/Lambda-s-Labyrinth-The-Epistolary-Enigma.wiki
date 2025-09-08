# Scene 5: The Subterranean Vault (LV_TheVault)

**Core Concept:** Arrange data fragments in correct order to solve Mainframe Sorting puzzle.

## Key Components
- **BP_Record**  
  - Implements `BPI_Interactable`.
  - Spawns `UMG_RecordReconstruction`.
  - Contains `OnPuzzleComplete` event.
- **UMG_RecordReconstruction**  
  - Holds draggable `UMG_DataFragment` widgets.
  - Stores `CorrectOrder` array.
  - Compares player’s arrangement against solution.

## Implementation Steps
1. Create level `LV_TheVault` with server-rack maze.
2. Build `BP_Record` with interaction logic.
3. Build `UMG_DataFragment` (draggable widget).
4. Build `UMG_RecordReconstruction` with drag-and-drop + validation.
5. Test flow:
   - Player interacts → puzzle UI appears.
   - Rearrange fragments → check order.
   - Correct: success chime, UI closes, game progresses.
