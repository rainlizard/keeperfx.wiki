## Basics

1. **Install Visual Studio Code:** Download and install [Visual Studio Code](https://code.visualstudio.com/).

2. **Set Up Your WSL Environment:**

   - (Windows) Install Windows Subsystem for Linux (WSL) by opening PowerShell as an admin, typing wsl --install, and rebooting your PC. Microsoft's official guide? Reset your WSL if necessary and reinstall it from the Microsoft Store.

   - (Linux) You can skip this step.

3. **Install required tools:** 

   - (Windows) After rebooting, open the WSL terminal and install the necessary packages (make, unzip, gcc, g++, gcc-mingw-w64-i686, g++-mingw-w64-i686) using the command: `sudo apt install [package name]`. Download and install [MinGW](https://www.mingw-w64.org/downloads/).

   - (Linux) Install the necessary packages (make, unzip, gcc, g++) using the command: `sudo apt install [package name]`.

4. **Get the Source Code:** 
   - (Windows) You have two options for the directory you clone the source code to:
      * Use a typical directory such as `C:\games\keeperfx\`, however this will result in much slower compile times. You can download and install [Github Desktop](https://desktop.github.com/) for easy cloning.
      * Alternatively, use the Windows `\\WSL$` directory for fastest compile times. To do this, open the terminal in Visual Studio Code by pressing `Ctrl` + `~`, then type `wsl` into VSCode's terminal (or a command prompt, or search for `WSL.exe` in the Start Menu). WSL allows you to run Linux commands so then follow the Linux steps below to git clone it.

   - (Linux) Navigate directory to where you want to install the source code to, such as:
      ```
      cd /home/username/
      ```
      Then download and clone the KeeperFX source code using the command:
      ```
      git clone https://github.com/dkfans/keeperfx.git
      ```
      Clone to an SSD rather than a HDD for fastest compilation.

5. **Open the Project in VSCode:** Open Visual Studio Code, click on File -> Open Folder, and navigate to the directory where you cloned the KeeperFX source code.

6. **Compile the Project:** 

   - Press `Ctrl` + `~` to open the terminal in VSCode.

   - (Windows) Enter WSL mode by typing `wsl` into VSCode's terminal.

   - Type `make -j8 standard` to compile the project. The compiled files will be outputted to the /bin/ subfolder of your keeperfx source.

8. **Run the Game:** The compiled files will be in the /bin/ folder, install the latest alpha version of the game and replace the original KeeperFX executable with the one you just compiled. You can now run the game.

## Using the faster WSL filesystem (Windows)

If you're on Windows and want your compile speeds to be twice as fast, then follow these steps. The source code needs to be in the WSL directory if you want fast compiles.

1. **Install VSCode Extensions:** Install the `Remote - WSL` and `C/C++` extensions from the VSCode marketplace.

2. **Get the Source Code in WSL Environment:** Clone the KeeperFX source code in your WSL environment using the command: `git clone https://github.com/dkfans/keeperfx.git` Do not use Github Desktop for this step.

3. **Open the Project in VSCode:** Open VSCode, press `F1`, type `Remote-WSL: Open Folder in WSL...` and select the KeeperFX folder that you've cloned in your WSL environment.

4. **Create a CopyAndLaunch.sh Script:** Create a bash script with the given code, replacing the `game_dir` and `source_code_dir` variables with your own paths.

5. **Compile the Project:** In your VSCode terminal, navigate to the directory of the source code and run `make -j8 standard`

6. **Run the Script:** After successful compilation, run the bash script created in step 4. This will close any previous DK processes, copy the new binaries to your game directory, launch the game with gdb, and output the game log to VSCode.

7. **Run the Game:** Install the latest alpha version of the game and replace the original KeeperFX executable with the one you just compiled. You can now run the game.

## Automation

1. In `keeperfx.cfg` set `DISABLE_SPLASH_SCREENS=TRUE` and `SKIP_HEART_ZOOM=TRUE` to further reduce the time spent in the iteration loop.

## Debugging

Who knows.

**Note:** Remember to install the KeeperFX source code to an SSD for faster compilation. Also, subsequent compiles will be much faster due to caching. However, if you alter certain files in the source code, you may need to run `make clean` to prevent unexpected bugs or crashes, but keep in mind this will remove the "cached" status and your next compile will take a longer time.