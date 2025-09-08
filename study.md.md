# Scene 1: The Study (LV_TheStudy)

**Core Concept:** Solve the Identity Function puzzle `(λx.x)` to progress.

## Key Components
- **BP_PeculiarParcel**  
  Implements `BPI_Interactable`, spawns the puzzle UI, handles success/failure.  
- **UMG_LexiconInterface**  
  Puzzle UI with parchment + symbol buttons.  
  - Sequence: `λ, x, ., x`  
  - "Reduce" button enabled only if sequence matches.

## Implementation Steps
1. Create `BPI_Interactable`.  
2. Create `UMG_InteractionPrompt`.  
3. Update `BP_ThirdPersonCharacter` to detect and interact.  
4. Create `BP_PeculiarParcel` with puzzle logic.  
5. Create `UMG_LexiconInterface`.  
6. Test interaction flow:
   - Detect computer → Show prompt → Press E → Puzzle UI → Solve → Transition.
