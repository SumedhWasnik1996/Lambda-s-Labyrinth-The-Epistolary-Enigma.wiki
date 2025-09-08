# Core Architectural Systems

The foundation of the game is a robust, modular system designed for a **third-person character**.

## 1.1 Interaction System
- **Blueprint Interface (BPI_Interactable)**  
  Defines core functions for interactable objects:  
  - `ShowInteractionPrompt`  
  - `HideInteractionPrompt`

- **Player Character Blueprint (BP_ThirdPersonCharacter)**  
  - Uses a **Sphere Collision** to detect interactables.  
  - Displays prompts via `ShowInteractionPrompt`.  
  - Stores a reference to the nearest interactable.  
  - Sends `Event Interact` when the player presses **E**.  

- **Interaction Prompt Widget (UMG_InteractionPrompt)**  
  - Displays `"Press E"`.  
  - Controlled by `BP_ThirdPersonCharacter`.  

## 1.2 Game State & Progression
- **BP_ThirdPersonGameMode** ensures consistent settings and manages transitions.  
- **Puzzle Actors** signal narrative progression via custom events (e.g., `OnPuzzleSolved`).  
