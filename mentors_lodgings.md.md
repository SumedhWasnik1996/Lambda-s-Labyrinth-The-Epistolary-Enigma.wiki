# Scene 2: Mentor's Lodgings (LV_MentorsLodgings)

**Core Concept:** Scavenger hunt puzzle where the player collects password fragments to unlock a hard drive.

## Key Components
- **BP_PasswordProtectedHardDrive**  
  - Holds arrays: `CipherFragments` and `FoundFragments`.
  - Unlocks only when all fragments are collected.
- **BP_CipherFragment**  
  - Each fragment has a `FragmentID` and a reference to the parent hard drive.
  - On interaction, adds ID to `FoundFragments` and destroys itself.

## Implementation Steps
1. Create level `LV_MentorsLodgings`.
2. Build `BP_PasswordProtectedHardDrive`.
3. Build `BP_CipherFragment`.
4. Place fragments + hard drive in the level.
5. Test flow:
   - Collect fragments → update `FoundFragments`.
   - If all found → hard drive unlocks → progress narrative.
