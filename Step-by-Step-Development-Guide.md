### 1. Install KeeperFX Alpha
   - Ensure you're using the [latest alpha patch](https://keeperfx.net/downloads) of KeeperFX. Mismatched versions can cause issues.

### 2. Install Visual Studio Code

   - Install [Visual Studio Code](https://code.visualstudio.com/), available for both Windows and Linux.

### 3. Set Up Your WSL Environment

WSL allows you run Linux commands on Windows, a necessity for compiling KeeperFX on Windows.

   - **(Linux Users)** Skip this step.
   - **(Windows Users)**
      - [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install#prerequisites): Open a command prompt and enter `wsl --install`
      - To launch WSL: either search for WSL in the Start Menu or type `wsl` into a command prompt. Within VSCode, you can activate WSL Mode (more on this in _step 6_)

### 4. Install Required Packages

   - Open a WSL terminal or Linux terminal and use these commands:
      ```
      sudo apt update
      sudo apt install -y build-essential g++-mingw-w64-i686 libpng16-16
      ```

### 5. Clone the Source Code
   - In a WSL terminal or Linux terminal:
      - Navigate to the desired directory you want to install the source code to, such as your home folder: 
      ```
      cd ~
      ```
      - Then clone the KeeperFX source code using the command:
      ```
      git clone --recursive https://github.com/dkfans/keeperfx.git
      ```
   - **(Windows users)** Do not use a normal command prompt for git clone, this must be done inside a WSL terminal so that it's installed inside the WSL directory.

### 6. Open the Project in VSCode
   - **(Windows Users)** Put VSCode in WSL Mode first before opening the project:
      - Open the Extensions tab.
      - Search for and install the "WSL" extension.
      - Click the blue icon in the bottom left corner to "Open a Remote Window" to enter WSL Mode.
   - Click on `File -> Open Folder` and select the `keeperfx` directory that was created when you cloned the KeeperFX source code.

### 7. Compile
   - Press `Ctrl` + `~` to open the terminal in VSCode.
   - Type `make standard` to begin compiling the project, or `make -j8 standard` for a faster compile.
   - After the files are compiled, you'll find them in the `/bin/` subfolder of your source code.
   - (Windows users) If you have trouble, ensure you're in WSL Mode first. _(see step 6)_

### 8. Copy the Compiled Files to Your Game Directory
   - Copy (don't cut) and paste the compiled files from `/bin/` to your game directory, replacing the originals. Leaving copies inside your `/bin/` folder allows for faster subsequent compiling.
   - In VSCode's 'Explorer' tab, locate the `/bin/` directory, right-click on it and choose "Reveal in Explorer" to view the compiled files in your system.
   - Alternatively, use terminal commands in VSCode, such as:
      ```
      cp bin/* /mnt/d/DungeonKeeper/
      ```
   - **(Windows Users)** Remember to format your DK game directory as a Linux path. For instance, `/mnt/d/DungeonKeeper/` corresponds to `D:\DungeonKeeper\`

### 9. Run the Game
   - Using your operating system manually browse to your game folder and double-click `keeperfx.exe`. Or set up a shortcut to it.
   - Alternatively, use VSCode's terminal to run the game:
      ```
      cd /mnt/d/DungeonKeeper/
      /mnt/d/DungeonKeeper/keeperfx.exe -level 00021 -campaign personal -nointro -alex -altinput
      cd ~/keeperfx
      ```
   - Better yet, attach a bash script to the VSCode Task and automatically copy the files and launch the game when it's compiled

## Extra

- Manually typing out _make_ commands can be tiresome, use Tasks in VSCode instead. You can press `Ctrl`+`Shift`+`B` to run the automatic 'Compile' task that comes set up with KeeperFX. There's also a "Clean" task but it's harder to access, you'll have to type `Run task` into the command palette (`Ctrl`+`Shift`+`P`). In VSCode's _Keyboard Shortcuts_ you can bind "Tasks: Run Task" to a key so you can access both tasks. Or just type `make clean` into the terminal.

- In `keeperfx.cfg` set `DISABLE_SPLASH_SCREENS=TRUE` and `SKIP_HEART_ZOOM=TRUE` to further reduce the time spent in the iteration loop.

- Subsequent compiles will be much faster due to caching. However, if you alter any header files in the source code, you will need to run `make clean` to prevent unexpected bugs or crashes, but keep in mind this will remove the "cached" status and your next compile will take a longer time.

- (Windows) If you have compilation issues, there is a very good chance you can resolve it by reinstalling WSL and starting over:
   - Open a command prompt and type `wsl --list` to list all installed distributions.
   - Uninstall the distribution with the command: `wsl --unregister distroName` (replace 'distroName' with the name of the distribution you listed).
   - Setup to use WSL2 instead of WSL1: `wsl --set-default-version 2`
   - Then install with: `wsl --install -d Ubuntu`

If any of the steps in this guide weren't explanatory enough, seek out further help on the [Keeperklan Discord](https://discord.gg/zKTjfDh).