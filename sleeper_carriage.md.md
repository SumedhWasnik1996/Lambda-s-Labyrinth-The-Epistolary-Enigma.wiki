# Scene 3: The Sleeper Carriage (LV_SleeperCarriage)

**Core Concept:** Narrative-driven puzzle featuring recursive dialogue (Fixed-Point Expression).

## Key Components
- **BP_FortuneTeller**  
  - Stores `RecursivePhrases` (array of strings).
  - Tracks `PhraseIndex` to progress through dialogue.
  - Final interaction removes the character, signaling scene completion.

## Implementation Steps
1. Create level `LV_SleeperCarriage`.
2. Build `BP_FortuneTeller` with dialogue array + index tracking.
3. Implement interaction to display and increment phrases.
4. On final phrase, show conclusion → destroy actor.
5. Test flow:
   - Player interacts → dialogue cycles.
   - Ends with recursive conclusion + disappearance.
