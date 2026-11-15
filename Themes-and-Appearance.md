The look of the Clipboard is a personal, client side setting. Nothing here affects the server or other players.

## Opening the appearance screen

Open the Clipboard and click the small settings button. Its tooltip reads **GUI Config**.

The screen has a live preview, and three buttons at the bottom: **Reset**, **Cancel** and **Apply & Save**.

## Themes

The **Theme** button cycles through three looks:

| Theme | Look |
| --- | --- |
| Default | The original dark panel. Colours are yours to change |
| AE | Light panel in the style of Applied Energistics 2 terminals |
| MineColonies | Parchment, in the style of the MineColonies windows |

The AE and MineColonies themes use fixed colours, so the colour pickers are locked while one of them is active. Switch back to Default to edit colours again.

The AE and MineColonies themes draw with textures from those two mods. If a resource pack removes them, the Clipboard falls back to the Default look without changing your saved choice.

## What you can change

* **Background**, **Title Bar** and **Borders** colours (Default theme only)
* **Border width**
* **Opacity**, down to 10 percent. Text and items always stay fully visible, and buttons never go below half opacity so they remain usable
* **Scale**, from 0.5 to 1.5 times the normal size

## Where it is stored

In `colonylink_gui.json`, in the `config` folder of your game. Delete the file to go back to the defaults.

Gameplay settings are a different file, owned by the server. See [Configuration](Configuration).
