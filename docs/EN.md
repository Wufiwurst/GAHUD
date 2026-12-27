# GAHUD 0.19.27 | Thief II with NewDark 1.29

Tested with Thief II and NewDark 1.29 in the first mission of the original campaign and in fan missions.

## New since 0.19.22

- **Drunken characters and senses:** A beer mug identifies characters marked as drunk by the game. Ear and eye icons indicate hearing and vision that differ from average: light blue = reduced, orange = above average. Normal and unknown values have no icon. Being drunk does not necessarily mean impaired senses.
- **Non-hostility:** A hand shows the game’s configured combat policy: green = always non-hostile, yellow = non-hostile until damaged, orange = non-hostile until threatened. Such characters may still detect Garrett, become alerted or react differently through mission scripts.

The additional icons can be toggled individually. They appear in a compact, gap-free row, balanced around the coloured alert dot where possible.

![Actor icons](../graphics/ttlg/large/actors-en.png)

## Installation and upgrades

1. Exit Thief II and back up your saved games, cam_mod.ini and user.bnd.
2. If you have a test version, move its mod folder outside the game folder as a backup, even if it is already called GAHUD.
3. Copy the complete GAHUD folder next to Thief2.exe. It should directly contain dbmods, intrface, sq_scripts and strings.
4. Open cam_mod.ini. Lines starting with a semicolon are comments. If there is no active mod_path line, add this line:

   `mod_path GAHUD`

   If there is an active line, append +GAHUD, for example mod_path MyMod+GAHUD. Replace any previous Toolbox entry with GAHUD. If GAHUD is already listed, leave that entry unchanged. Keep all other mods and save the file.
5. Set up the seven controls as described below. Start a new mission and open “Toolbox - Settings”. Look for GAHUD 0.19.27 in the top left corner.

## Key bindings

The suggested shortcuts are not assigned automatically. Your existing bindings stay intact. Open the Thief II controls menu and assign unused keys to the seven entries beginning with “Toolbox”. You can keep any bindings you’ve already set up.

To set up the keys manually, exit Thief II and back up user.bnd in your game folder. Open it and the supplied GAHUD_Keybindings.txt file in the GAHUD folder with a text editor.

Check user.bnd for conflicts before copying any lines. If e+alt+ctrl is taken, change only the e in the example to a letter that is free with those modifiers. Leave the command in quotes unchanged. Append only the missing bindings to user.bnd and save the file.

These bindings are suggestions. The in-game hints reflect your own settings.

- `Ctrl + Alt + E` – Open or close settings
- `Ctrl + Alt + W` – Next entry or scroll down the location list
- `Ctrl + Alt + V` – Previous entry or scroll up the location list
- `Ctrl + Alt + A` – Select or toggle an entry
- `Ctrl + Alt + S` – Open or close the floor map
- `Ctrl + Alt + T` – Switch floors
- `Ctrl + Alt + G` – Show or hide the entire HUD

If something goes wrong, exit Thief II and restore your backup of user.bnd.

If GAHUD is missing in just one mission, either something went wrong or the mission has disabled mods. To change this, exit Thief II and back up fm.cfg in the mission folder. If you find apply_dbmods 0, put a semicolon in front of it (;apply_dbmods 0). Save the file and start the mission via “New Game”. If you run into problems, restore your backup.

Ordinary food labels are hidden by default. To restore them, add gahud_show_food on a separate line in cam_ext.cfg.

To roll back, close Thief II and restore your original cam_mod.ini, previous mod folder and save as needed.
