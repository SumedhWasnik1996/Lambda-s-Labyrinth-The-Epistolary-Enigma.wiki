# Scene 4: The Grand Reading Room (LV_GrandReadingRoom)

**Core Concept:** Solve a Currying puzzle by entering nested names into a UI.

## Key Components
- **BP_InteractiveScroll**  
  - Holds `CorrectNameA` and `CorrectNameB`.
  - Spawns UI on interaction.
- **UMG_CurryingInterface**  
  - Two text input boxes + "Submit" button.
  - Validates inputs and triggers `OnPuzzleSolved`.

## Implementation Steps
1. Create level `LV_GrandReadingRoom`.
2. Build `BP_InteractiveScroll` with correct answers.
3. Build `UMG_CurryingInterface`.
4. Implement logic to check answers and call `OnPuzzleSolved`.
5. Test flow:
   - Interact → input names → validate.
   - Correct: success chime, scroll destroyed, progression.
   - Incorrect: failure sound, retry.
