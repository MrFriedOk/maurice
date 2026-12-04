<h1 align=center>maurice</h1>
<h6 align=center>Continuation of previous ricing attempt.</h6>
<div align=center>

![Git](https://img.shields.io/github/last-commit/MrFriedOk/maurice)

</div>

---
<img src='assets/blue.png' alt='Image of blue ahh desktop'>
 <div align=center> <sub>The tool used in the screenshot is [`jellyfin-tui`](https://github.com/dhonus/jellyfin-tui) </sub> </div>

---
## About
### Dev Process
**boring dev stuff**
It's not good. It was a fun project though, and I'm not super disappointed by it. Was I able to meet my ambitious dreams? Heck no, that's ridiculous, but it borught me closer. I'm writing this weeks after I declared maurice "done for now", because I simply didn't want to work on it any more. 

I do remember starting very simple, you can look at the releases and see how much has changed. My philosophy too was to try to go minimal, but the specs say otherwise. I did *everything* other than try to make a "rice" that anybody could use. I mean, I'd think that it'd probably run on my e-waste laptop, but that's not really the same thing.

Once I got the hang of Quickshell, I couldn't stop myself from just making random widgets. This is likely the very first exposure to... just *typing code* ever.

I wanted something that would interface with my music, and thankfully Quickshell has MPRIS interfacing. I didn't stop there, I wanted the entire desktop to sync with my music. I made the lock screen visualize, I added that beat thing that kind of doesn't really work but also sort of does.
## Installing
### Dependencies 
#### Prereqs
This rice does not handle system (or much user) services, please ensure necessary services (like the ones required by Hyprland) are enabled.
The code in this repo depends on packages/applications besides Quickshell.
  - `brightnessctl`, used for backlight display/manipulation (currently not working anyway lol)
  - [`hyprland`](https://hypr.land/), this is a Hyprland rice. Lua version preferable
  - `pipewire`, used for audio display/manipulation
  - `upower`, battery stuff
  - `cava`, visualizer stuff, disabled by default
  - `matugen`, creates colors for the shell
  - `curl`, for album art cache
  - `MapleMono-NF`, bundled in the repo, see [LICENSE](maurice/quickshell/data/assets/fonts/MapleMono-NF/LICENSE.txt)
  - `fish`, shell used with kitty
  - `starship`, shell customization
  - `nvim`, the best text editor!
  - `rofi`, the launcher used (for now)
  - `hyprpicker`, on-screen color picker
  - `hyprshot`, screen shot utility
  - Bibata cursor theme, available on the AUR
  - `eza`, fish aliases `ls` and others to eza, so it is needed
  - `networkmanager`, not super clear on this but I believe the Quickshell docs state that `Quickshell.Networking`'s only backend is NetworkManager
#### Other
These are listed in the code (Hyprland's `stuff/keybind.lua`) but are not necessarily required and can be adjusted as needed (and will probably be available for customizing via Quickshell?). The shell will run without them, Hyprland will probably ignore it, the keybinds to them just wont do anything.
  - `firefox`
  - `libreoffice`
  - `dolphin`
  - `gitui`, listed in fish config but not needed
#### Arch
```
sudo pacman -S --needed hyprland brightnessctl upower cava pipewire quickshell curl matugen fish starship rofi hyprpicker hyprshot networkmanager
```
### Guided
For a standard install, step-by-step
- **Ensure all dependencies are installed, packages for Arch Linux are listed above**
- Download the latest release from github
- Navigate to the `.zip` and extract (anywhere works, just be sure to extract)
- Run the `install.sh` script
> [!WARNING]
> The file must be executable in order to run. It should work already but if not, check permissions on the file.
> Please don't run random scripts! I know this one works but be careful!
- A backup of any existing Quickshell configs is created at `~/.config/quickshell.bak<timestamp>` before contents are copied over
- The script copies the contents of the extracted folder you downloaded, so you will need to get rid of that folder as you see fit
- A basic Hyprland config is set up by the script, you should still follow the guidelines that the [Hyprland wiki](https://wiki.hypr.land/getting-started/master-tutorial/) establishes, as system-wide configuring is *not* handled by anything in this project. If Hyprland configuration must be done, refer to the guides that the site gives, and the config file located at `~/.config/hypr/*` (asterisk indicating wildcard, just all the stuff inside the directory). The file structure follows a pattern, but it generally does not matter where you put any configs. If you want to put auto execs in `stuff/keybinds.lua` (amazing directory name, I'm sorry), it's your rice.
- Hyprland is the biggest thing to potentially configure, but the fish shell is another. If you want fish to be your default shell outside of the kitty terminal (kitty should launch with fish if installed correctly), use the `chsh` command, but this is not a requirement at all. You can find its config at `~/.config/fish/*`.
- Kitty's config is at, you guessed it, `~/.config/kitty/*`. You can change the theme and stuff in it, or configure fonts or whatever. Kitty is great.
- To run Quickshell, use the `qs` command in a terminal and add the `-d` flag if you don't want ugly logs and warnings (sorry..) showing up on terminal. If you want Quickshell to run on login, put this line somewhere in your Hyprland config (using Lua, not Hyprlang),
`hl.exec_cmd('qs')`
- For the Hyprlang version,
`exec-once = qs`
### Post-Install
Quickshell *will* conflict with any other notification daemons (`dunst`, for example), ensure those are disabled and do not start anywhere, or they'll just occupy the notifications instead.
## Keybinds
The Hyprland keybinds in this rice are highly subjective, I just personally prefer them. They are also easily configured if you don't want them. Standard XF86 keybinds also exist, such as media control and brightness control.
- Super T, open `kitty`
- Super {num}, change workspaces
- Super Shift {num}, move workspace and follow
- Super S, open "special" workspace (known as scratchpad in [illogical-impulse](https://github.com/end-4/dots-hyprland/) I think?)
- Super F, fullscreen focused window
- Super D, maximize focused window
- Super arrow, focus in direction
- Super Shift arrow, move window in direction
- Super A, launch `rofi` (the launcher)
- Super P, `hyprshot` (screenshot utility)
- Super Shift P, `hyprpicker` (color picker utility)
- Super L, lock screen
- Super N, menu (4th item down is the notifications center thing. 1st item is the settings thing, which only contains part of the global settings as of now).
- Super E, `dolphin` (you may not have this installed, or you want to use something else. There are variables up at the top of the `keybind.lua` file which should adjust the keybind).
- Super B, `firefox`, same thing. I'm sorry, I don't know how to "detect a browser and launch it".
- A few others that aren't really notable... like office suite or text editor (`libreoffice` and `nvim` respectively, subjective of course and not needed as keybinds).
### Lock Screen
- Ctrl Space, toggle play/pause
- Ctrl H, vim-like keybind, play the previous song
- Ctrl L, play the next song
The lock screen's keybinds are not via Hyprland, so they are not configured the same. It'd require modifying the Quickshell config
## MkDocs
MkDocs is used to display this repo's docs, simply install MkDocs and serve from this directory!
> [!NOTE]
> Alternatively, you can use the `site` directory, it should contain stuff to serve. From there you can serve the directory any way you want (as long as I remember to keep it up-to-date //v//).
## LLM Use
An LLM was used to generate some code in this repo. `/maurice/layers/bar/universal/Scramble.qml` was created by an LLM and modified by me, I did not make any of the logic. Same goes with `/maurice/layers/bar/universal/Scroll.qml` (was late to cover that one).
The install script was also created by an LLM and modified by me. `art.sh`'s logic is also all by an LLM with modifications by me.
Some debugging was also done with an LLM, no agent touched my files though.
## Licensing
This repo is covered by an MIT license, see [license](./LICENSE). [`demo.mp4` ](./demo/demo.mp4) contains a track "Local Forecast" by Kevin MacLeod (incompetech.com) and is licensed under Creative Commons: By Attribution 4.0 License http://creativecommons.org/licenses/by/4.0/. The MIT does not cover this track and remains under its own terms.
### SVG
Modified by changing color, original SVG by:
<a href="https://github.com/krystonschwarze/coolicons?ref=svgrepo.com" target="_blank">Krystonschwarze</a> in CC Attribution License via <a href="https://www.svgrepo.com/" target="_blank">SVG Repo</a>
### Fonts
Maple Mono NF, copyright 2022, The Maple Mono Project Authors. Licensed under SIL Open Font License, Version 1.1.
See [LICENSE](maurice/quickshell/data/assets/fonts/MapleMono-NF/LICENSE.txt).
## References
- RexCrazy804's Quickshell [`basic_bar` example](https://github.com/Rexcrazy804/quickshell-examples/)
- SelfMadeSystem's Quickshell [`shader_wallpaper` examaple](https://github.com/SelfMadeSystem/quickshell-examples/)
- [Quickshell docs](https://quickshell.org/docs/v0.3.0/types/)
- [QtQuick docs](https://doc.qt.io/qt-6/qtquick-index.html)
- [matugen-themes](https://github.com/InioX/matugen-themes/)
- [MapleMono NF](https://github.com/subframe7536/maple-font/releases)
- [illogical-impulse](https://github.com/end-4/dots-hyprland/)
- Hyprland's example [hyprland github](https://github.com/hyprwm/Hyprland/)
- [Kitty themes](https://github.com/dexpota/kitty-themes/blob/master/themes/Glacier.conf)
- [`edgy.nvim` and its guide](https://github.com/folke/edgy.nvim)
- [Bezier Generator](https://www.cssportal.com/css-cubic-bezier-generator/)
