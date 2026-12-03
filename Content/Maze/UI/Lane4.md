# Lane 4 — UI, Audio & VFX

Open Maze_Chase.uproject in Unreal Engine 5.8.4, open L_Maze, and press Play. Select **Start match** to enter the arena. The **Pause** button opens the controls overlay, and **Resume match** returns to the arena. At the end of a round, **Play again** or **R** reloads the arena and returns to the start screen.

## HUD

- The chase order and survivor count update when the ring reconnects.
- The target and hunter cards identify the assigned participant slots. The ground indicators pair a solid green target ring with a dashed red hunter ring.
- The growth card reflects the current level, cumulative XP, and next threshold. An eliminated player keeps the arena view with a spectating banner until the result is decided.

## Presentation assets

| Folder | Contents |
| --- | --- |
| UI | BP_MazeHUD binds the existing match, participant, attack, growth and prey dispatchers. WBP_MazePresentation contains the English menus and HUD. |
| Audio | An original looping synth track, menu confirmation, melee attack, prey harvest, elimination, level-up and round-end cues. |
| VFX | Niagara bursts for melee, prey harvest, elimination and level-up, based on the Niagara templates included with Unreal Engine. |
| Materials | The shared ring shader and its green target and red hunter instances. |

The existing GameMode loads BP_MazeHUD. The result button uses the ring manager's RequestRestartMatch function, which also backs the existing R shortcut.
