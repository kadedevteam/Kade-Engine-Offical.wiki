### Building Kade-Engine

**Note**: This is for building kade-engine BY SCRATCH, if you just want to play kade play it with a stable build or in your browser!
- [Browser Build](https://funkin.puyo.xyz/)
- [Latest Download](https://github.com/KadeDev/Kade-Engine/releases/tag/1.6.1)

**Another Note**: you must be familer with the commandLine, IF not then check out this sick [guide by ninjamuffin](https://ninjamuffin99.newgrounds.com/news/post/1090480)

## Required Programs

1. Install Haxe 4.1.5. You should use 4.1.5 instead of the latest version because the latest version has some problems with Friday Night Funkin’: Kade Engine.
2. After installing Haxe, Install HaxeFlixel.
3. instal `git`
   - Windows: install from the git-scm website.
   - Linux: install the git package: sudo apt install git (ubuntu), sudo pacman -S git (arch), etc… (you probably already have it)
4. Install and set up the necessary libraries:
- haxelib install lime 7.9.0
- haxelib install openfl
- haxelib install flixel
- haxelib run lime setup
- haxelib run lime setup flixel
- haxelib install flixel-tools
- haxelib run flixel-tools setup
- haxelib install flixel-addons
- haxelib install flixel-ui
- haxelib install hscript
- haxelib install newgrounds
- haxelib install linc_luajit
- haxelib git faxe https://github.com/uhrobots/faxe
- haxelib git polymod https://github.com/larsiusprime/polymod.git
- haxelib git discord_rpc https://github.com/Aidan63/linc_discord-rpc
- haxelib install actuate
- haxelib git extension-webm https://github.com/KadeDev/extension-webm
- lime rebuild extension-webm <ie. windows, macos, linux>
