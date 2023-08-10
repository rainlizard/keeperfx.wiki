### 1. Install KeeperFX Alpha
   - Download and install the [latest alpha patch](https://keeperfx.net/downloads). It's important that you are on the latest version of KeeperFX while running your compiled binary, otherwise issues could arise.

### 2. Install Visual Studio Code

   - Download and install [Visual Studio Code](https://code.visualstudio.com/). This code editor is compatible with both Windows and Linux.

### 3. Set Up Your WSL Environment

WSL allows you to run Linux commands on Windows, it's essential for compiling KeeperFX on Windows.

   - (Linux) Linux users can skip this step.

   - (Windows) [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install#prerequisites) by typing `wsl --install` into a command prompt.

      - **How to run WSL**: Open your Start Menu, type `WSL` and click "WSL". Or type `wsl` into a command prompt. You can also put VSCode in WSL Mode, more on that later.

### 4. Install Required Packages

   - Open a WSL terminal or Linux terminal and use these commands:
      ```
      sudo apt update
      sudo apt install -y build-essential g++-mingw-w64-i686 libpng16-16
      ```

### 5. Get the Source Code

   - (Windows) Open a WSL terminal then follow the steps below to git clone it. **(note: do not use a normal command prompt, this must be done using a WSL terminal)**

   - Navigate the directory to where you want to install the source code to, such as your home folder:
      ```
      cd ~
      ```
      Then download and clone the KeeperFX source code using the command:
      ```
      git clone --recursive https://github.com/dkfans/keeperfx.git
      ```

### 6. Open the Project in VSCode

   - (Windows) Put VSCode in WSL Mode first before opening the project. Open the `Extensions` tab, search for "WSL" and install the extension. Then click the blue icon in the bottom left corner to "Open a Remote Window" and put VSCode in WSL Mode.

   - Click on `File -> Open Folder`, and select the `keeperfx` directory you created when you cloned the KeeperFX source code.

### 7. Compile the Project
   - (Windows) Before attempting to compile be sure you are in WSL Mode first. _(see step 6)_
   - Press `Ctrl` + `~` to open the terminal in VSCode.
   - Type `make standard` to begin compiling the project, or type `make -j8 standard` for a faster compile.
   - Once the compilation is done, the compiled files can be found in the `/bin/` subfolder of your keeperfx source directory.

### 8. Copy the Compiled Files to Your Game Directory
   - You must now copy-paste the compiled files from the `/bin/` folder into the KeeperFX directory, replacing the originals. Be sure to only copy those files and not cut/move them out of the `/bin/` folder, because leaving copies in there will allow for faster subsequent compiling.
   - To view the compiled files in your operating system, go to the `Explorer` tab of VSCode and look for the `/bin/` directory, then right click on it and click "Reveal in Explorer" to see the real files.

   - Alternatively, you can use commands from the VSCode terminal, for example:
      ```
      cp bin/* /mnt/d/DungeonKeeper/
      ```
   - (Windows) Note that you must write your DK game directory as a Linux directory, `/mnt/d/DungeonKeeper/` would be equivalent to `D:\DungeonKeeper\`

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