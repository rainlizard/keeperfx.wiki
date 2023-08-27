If you find any step in this guide unclear, seek out help on the [discord](https://discord.gg/zKTjfDh).

### 1. Install KeeperFX Alpha
   - Ensure you're using the [latest alpha patch](https://keeperfx.net/downloads) of KeeperFX, otherwise issues can arise.

### 2. Install Visual Studio Code

   - Install [Visual Studio Code](https://code.visualstudio.com/), available for both Windows and Linux.

### 3. Set Up Your WSL Environment

WSL allows you run Linux commands on Windows, a necessity for compiling KeeperFX on Windows.

   - **(Linux users)**
      - Skip this step.
   - **(Windows users)**
      - [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install#prerequisites): Open a command prompt and type: `wsl --install`

### 4. Install Required Packages
First, let's open a terminal that accepts Linux commands:
   - **(Linux users)**
      - Option 1: Open your standard Linux terminal.
      - Option 2: Open Visual Studio Code, press `Ctrl` + `~` to open VSCode's integrated terminal.
   - **(Windows users)**
      - Option 1: Search for WSL in the Start Menu or type `wsl` into a command prompt.
      - Option 2: Open Visual Studio Code, press `Ctrl` + `~` to open VSCode's integrated terminal, then type `wsl` and press Enter to open the WSL terminal.

Then input these commands into your terminal:
```
sudo apt update
sudo apt install -y build-essential g++-mingw-w64-i686 libpng16-16 jq
```


### 5. Clone the Source Code
   - **(Linux users)**
      - Open a terminal, navigate to the directory you want to install the source code to, then clone the KeeperFX source code:
```
cd ~
git clone --recursive https://github.com/dkfans/keeperfx.git
```

   - **(Windows users)**
      - Download and install [Github Desktop](https://desktop.github.com/) if you haven't already.
      - Open Github Desktop and sign in with your GitHub account.
      - Click on File -> Clone repository.
      - In the 'URL' tab, paste the KeeperFX repository URL: https://github.com/dkfans/keeperfx.git.
      - Choose a local path where you want to download the source code.
      - Click on the Clone button to start the cloning process.
      - Once cloned, ensure that the source code is in a Windows directory, not the WSL directory for compatibility and performance reasons.

### 6. Open the Project in VSCode
   - **(Windows users)** Put VSCode in WSL Mode first before opening the project:
      - Open the Extensions tab.
      - Search for and install the "WSL" extension.
      - Click the blue icon in the bottom left corner to "Open a Remote Window" to enter WSL Mode.
   - Click on `File -> Open Folder` and select the `keeperfx` directory that was created when you cloned the KeeperFX source code.

### 7. Configure the Game Directory
   - After opening the project in VSCode for the first time, a `user.json` file will be created in the `/.vscode/` sub-directory. For the VSCode build task to work, this file needs to be edited to specify your game directory.

   - Navigate to the `/.vscode/` sub-directory and open the `user.json` file.

   - **Set Your Dungeon Keeper Game Directory**:
      - **(Linux users)** Example path:
      ```
      "game_directory": "/home/username/.wine/drive_c/dungeonkeeper/",
      ```
      - **(Windows users)** Use forward slashes and prefix the path with `/mnt/` followed by the drive letter in lowercase. For example, if your game directory is `D:/Games/DungeonKeeper/`, you should write it as:
      ```
      "game_directory": "/mnt/d/Games/DungeonKeeper/",
      ```
      - Modify the `game_arguments` section to set the map and campaign/mappack you wish to load immediately upon game launch.
      - Save the file after editing it. If you get a 'parse error' be sure the comma `,` is in the correct place.

### 8. Run the Build Task
   - In VSCode run the build task by pressing `Ctrl`+`Shift`+`B`, if you get an error follow its instructions or seek help.
   - After the executable is compiled it'll be automatically copied to your game directory (replacing your existing executable) and the game will automatically launch.
   - **(Windows users)** If you have trouble, ensure you're in WSL Mode first. _(see step 6)_

## Tips
   - To speed up development, edit `keeperfx.cfg` in your game directory and set `DISABLE_SPLASH_SCREENS=TRUE` and `SKIP_HEART_ZOOM=TRUE`
   - Press `Alt`+`F4` to close the game quickly.

## Compiling Manually

If you prefer to compile manually rather than using the build task in VSCode, follow these steps:

### 1. Compile the Source Code
- Open the terminal in VSCode by pressing `Ctrl` + `~`.
- Type `make all` to compile. For a faster compile, you can use `make -j8 all`.
- Once the compilation is complete, the compiled files will be located in the `/bin/` subfolder of your source code.
- **(Windows users)** If you encounter any issues, ensure you're in WSL Mode. Refer to _step 6_ from the main guide.

### 2. Transfer the Compiled Files to Your Game Directory
- In the 'Explorer' tab of VSCode, find the `/bin/` directory. Right-click on it and select "Reveal in Explorer" to view the compiled files.
- Manually copy the files from `/bin/` and paste them into your game directory, overwriting the existing files. Retain the copies in your `/bin/` directory for quicker future compilations.
- For a more efficient method, use the terminal in VSCode with the command:
   ```
   cp bin/* /mnt/d/Games/DungeonKeeper/
   ```
- **(Windows Users)** Ensure you use the Linux path format for your Dungeon Keeper game directory. For instance, `D:\Games\DungeonKeeper\` should be `/mnt/d/Games/DungeonKeeper/`.

### 3. Launch the Game
- Go to your game directory and double-click on `keeperfx.exe`. You can also use a shortcut if you have one.
- Alternatively, use the terminal in VSCode:
   ```
   cd /mnt/d/Games/DungeonKeeper/
   /mnt/d/Games/DungeonKeeper/keeperfx.exe -level 00021 -campaign personal -nointro -alex -altinput
   cd ~/keeperfx
   ```

### List of 'make' Commands
| *Command* | *Description* |
|:------- |:---------------- |
| standard | Build binaries for 'standard release' of KeeperFX
| heavylog | Build binaries for 'heavylog release' of KeeperFX
| clean | Removes files created during previous builds
| all | Cleans if necessary, then runs standard
| package | Compress binaries and other files into 7z archive
| pkg-languages | Generate text strings DAT files from PO/POT translation sources
| pkg-gfx | Generate all graphics DAT/TAB/RAW/PAL files from PNG bitmaps
| pkg-landviews | Generate only landview graphics
| pkg-menugfx | Generate only menu graphics
| pkg-enginegfx | Generate only engine graphics
| pkg-sfx* | Generate sound DAT files from wave files.

*This command currently does not work with WSL. You need MinGW with MSYS for it.

## WSL1 vs WSL2

On Windows there are two big aspects that will affect your compile speed, the directory you install the source code to and your WSL version.

You can check your current WSL version by typing `wsl --list --verbose` into a command prompt, which will also list the name of your distribution, and you can set the WSL version with `wsl --set-version <NameOfDistribution> <Version>`

Whether you should use WSL1 or WSL2 depends on where you've installed your source code. See this chart:
| | WSL1 | WSL2 |
|:------- |:------------------- |:------------------- |
| **C:\\Github\\keeperfx\\** | Fast | Slow
| **\\\\wsl$ directory** | Slow | Fast


So with that in mind, your two options are:
- Be on WSL1 with source code installed to a Windows directory
- Be on WSL2 with source code installed to the `\\wsl$` directory

But because the second choice has increased complexity and makes Github Desktop very slow to access the files, we recommend you stick with WSL1 and install the source code to a Windows directory.

So if you ever get this popup, just click `Don't show again`, because WSL2 does not guarantee increased performance and can massively slow things down if you don't know what you're doing.
![Untitled](https://github.com/rainlizard/keeperfx/assets/15337628/0cdb211d-8ce3-48c4-8f13-4aeb3d4d596f)

However if you'd still like to use WSL2 then be sure to install the source code to the `\\wsl$` directory by using `git clone` while in a WSL terminal (not a normal command prompt).

## Troubleshooting
   - **(Linux)**: On Ubuntu while compiling you may get the error `pkg_lang.mk:117: *** target pattern contains no '%'.  Stop.`, to fix this open the `pkg_lang.mk` file and comment out line 117 or whatever it is. (this may be a rare issue)
   - **(Windows)**: If you encounter compilation issues, try resetting WSL and starting over:
      - Open a command prompt and list distributions: `wsl --list`
      - Uninstall the distribution: `wsl --unregister distroName` (replace 'distroName' with your listed distribution's name)
      - Opt for WSL2 instead of WSL1: `wsl --set-default-version 2`
      - Install Ubuntu: `wsl --install -d Ubuntu`
   - Github Desktop users: Avoid using `File -> Clone repository` to the WSL directory. Instead please follow *step 5* and clone within a WSL terminal. However, afterwards you may use `Add local repository` and input the WSL directory you installed the source code to.
   - For any other issues, ask on the [discord](https://discord.gg/zKTjfDh).