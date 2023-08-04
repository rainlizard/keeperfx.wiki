## Basics

1. **Install Visual Studio Code:** Download and install [Visual Studio Code](https://code.visualstudio.com/).

2. **Install WSL:** Install Windows Subsystem for Linux (WSL) following Microsoft's official guide.

3. **Install required tools:** 

   - For Windows: Download and install MinGW (Minimalist GNU for Windows) from the official MinGW website.

   - For Linux: Install the necessary packages (make, unzip, gcc, g++) using the command: `sudo apt install [package name]`.

4. **Prepare Your WSL Environment:** Reset your WSL if necessary and reinstall it from the Microsoft Store. Install the necessary packages (make, unzip, gcc, g++, gcc-mingw-w64-i686, g++-mingw-w64-i686) using the command: `sudo apt install [package name]`.

5. **Get the Source Code:** 

   - For Windows: Download and install [Github Desktop](https://desktop.github.com/), or use the command line, to clone the KeeperFX source code from the repository on Github.

   - For Linux: Clone the KeeperFX source code using the command: `git clone https://github.com/dkfans/keeperfx.git`

   Clone the source to an SSD for fastest compilation.

6. **Open the Project in VSCode:** Open Visual Studio Code, click on File -> Open Folder, and navigate to the directory where you downloaded or cloned the KeeperFX source code.

7. **Compile the Project:** 

   - For Windows: Press `Ctrl + ~` to open a new terminal in VSCode. Type `wsl make -j8 standard` and press Enter to compile the project using parallel jobs to increase compilation speed.

   - For Linux: Press `Ctrl + ~` to open a new terminal in VSCode. Type `make -j8 standard` and press Enter to compile the project using parallel jobs to increase compilation speed.

8. **Run the Game:** Install the latest alpha version of the game and replace the original KeeperFX executable with the one you just compiled. You can now run the game.

## Windows WSL:

Read this section if you want your compile speeds to be twice as fast on Windows.

1. **Install VSCode Extensions:** Install the `Remote - WSL` and `C/C++` extensions from the VSCode marketplace.

2. **Get the Source Code in WSL Environment:** Clone the KeeperFX source code in your WSL environment using the command: `git clone https://github.com/dkfans/keeperfx.git`.

3. **Open the Project in VSCode:** Open VSCode, press `F1`, type `Remote-WSL: Open Folder in WSL...` and select the KeeperFX folder that you've cloned in your WSL environment.

4. **Create a CopyAndLaunch.sh Script:** Create a bash script with the given code, replacing the `game_dir` and `source_code_dir` variables with your own paths.

5. **Compile the Project:** In your VSCode terminal, navigate to the directory of the source code and run `make -j8 standard`

6. **Run the Script:** After successful compilation, run the bash script created in step 4. This will close any previous DK processes, copy the new binaries to your game directory, launch the game with gdb, and output the game log to VSCode.

7. **Run the Game:** Install the latest alpha version of the game and replace the original KeeperFX executable with the one you just compiled. You can now run the game.

## Automation




## Debugging

Who knows.

**Note:** Remember to install the KeeperFX source code to an SSD for faster compilation. Also, subsequent compiles will be much faster due to caching. However, if you alter certain files in the source code, you may need to run `make clean` to prevent unexpected bugs or crashes, but keep in mind this will remove the "cached" status and your next compile will take a longer time.