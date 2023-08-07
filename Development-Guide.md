## Step-by-step development for KeeperFX

### 1. Install KeeperFX Alpha
   - Download and install [the latest released alpha version](https://keeperfx.net/downloads). It's important that you are on the latest version of KeeperFX while testing your compiled binary, otherwise issues could pop up.

### 2. Install Visual Studio Code

   - Download and install [Visual Studio Code](https://code.visualstudio.com/). This code editor is compatible with both Windows and Linux.

### 3. Set Up Your WSL Environment

   - (Linux) Linux users can skip this step.

   - (Windows) Open your Start Menu, type `PowerShell` and click "Windows PowerShell". Type `wsl --install` into the Powershell window to install WSL, then reboot your PC.

      - **How to Use WSL**: Open your Start Menu, type `WSL` and click "WSL". Or alternatively, open a terminal in VSCode by pressing `Ctrl` + `~`, then type `wsl` into VSCode's terminal. WSL allows you to run Linux commands on Windows.
      - **VSCode Extension**: Open VSCode, click the extensions tab, search for "WSL" and install the extension. Click the blue icon in the bottom left corner to "Open a Remote Window" and put VSCode in WSL mode.

### 4. Install Required Packages

   - Open a WSL terminal or Linux terminal and use these commands:
      ```
      sudo apt update
      sudo apt install make
      sudo apt install unzip
      sudo apt install gcc
      sudo apt install g++
      sudo apt install gcc-mingw-w64-i686
      sudo apt install g++-mingw-w64-i686
      ```

### 5. Get the Source Code

   - (Windows) You have two options for the directory you can clone the source code to:
      - Use a typical Windows directory such as `C:\Github\keeperfx\`, however this will result in much slower compile times. You can download and install [Github Desktop](https://desktop.github.com/) for easy cloning.
      - Alternatively, install the source code to the special `\\WSL$` directory for fastest compile times. To do this, open a WSL terminal _(see step 3)_ then follow the Linux steps below to git clone it. **(note: do not use a normal command prompt, this must be done using a WSL terminal)**

   - (Linux/WSL) Navigate the directory to where you want to install the source code to, such as:
      ```
      cd /home/username/
      ```
      Then download and clone the KeeperFX source code using the command:
      ```
      git clone https://github.com/dkfans/keeperfx.git
      ```
      Clone to an SSD rather than a HDD for fastest compilation.

### 6. Open the Project in VSCode

   - Open VSCode, click on _File -> Open Folder_, and select the directory where you cloned the KeeperFX source code. Windows users may want to install the VSCode WSL extension to navigate through the WSL directory.

### 7. Compile the Project

   - Press `Ctrl` + `~` to open the terminal in VSCode.

   - Type `make standard` to begin compiling the project, or type `make -j8 standard` for a faster compile.
   - Once the compilation is done, the compiled files will be in the /bin/ subfolder of your keeperfx source directory.

   - (Windows) If you are not in VSCode's WSL mode, then you'll need to prefix the command with "wsl" like so: `wsl make -j8 standard`

### 8. Run the Game

   - Navigate to the /bin/ subfolder and copy-paste those files into the KeeperFX directory, replacing the originals. You can now run the game.

## Extra

Manually typing out _make_ commands and copy-pasting files can be tiresome. Here's some tips to automate that process.

- In VSCode you can press `Ctrl`+`Shift`+`B` to run the automatic 'Compile' task that comes set up with KeeperFX. There's also a "Clean" task but it's harder to access, you'll have to type `Run task` into the command palette (`Ctrl`+`Shift`+`P`). In VSCode's _Keyboard Shortcuts_ you can bind "Tasks: Run Task" to a key so you can access both tasks. Or just type `make clean` into the terminal.

- (Windows) If you mess something up and want to reinstall WSL: Open PowerShell, type `wsl --list` to list all installed distributions. To uninstall a distribution, use the following command: `wsl --unregister distroName` (replace 'distroName' with the name of the distro you listed with `wsl --list`).
When reinstalling if `wsl --install` doesn't work then try `wsl --install -d Ubuntu`

If on Windows you've got your game directory installed in a Windows directory (c:)


- In `keeperfx.cfg` set `DISABLE_SPLASH_SCREENS=TRUE` and `SKIP_HEART_ZOOM=TRUE` to further reduce the time spent in the iteration loop.

## Debugging

Who knows.

**Note:** Subsequent compiles will be much faster due to caching. However, if you alter certain files in the source code, you may need to run `make clean` to prevent unexpected bugs or crashes, but keep in mind this will remove the "cached" status and your next compile will take a longer time.