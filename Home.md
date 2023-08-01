### Compilation speed
The iteration loop of _"change something -> see result -> repeat"_ being as quick and snappy as possible is key to making development an enjoyable experience. Here's some tips for reducing compilation time:

1) Use the `-j8` argument like so: `make -j8 standard` and this will increase the number of simultaneous jobs running to greatly increase compilation speed. Works on both Windows and Linux.

2) Be sure you're installing the KeeperFX source code to an SSD rather than a HDD, so that it can handle more small files faster. A more powerful PC in general will certainly help too.

3) Keep in mind that subsequent compiles (running `make -j8 standard` again) will be much faster because everything gets cached after the first compile (but I think you have to leave the previous .exe that was created in the /bin/ folder for the cache to work?). Remember that `make clean` will remove the "cached" status and your compile will take a long time again. `make clean` is necessary to use when altering certain files in the source code. If you alter those kinds of files but fail to run `make clean` you'll have unexpected bugs or crashes when running game, so be careful.

4) If you're on Windows, your compile will be a fair bit slower in comparison to Linux. There is a remedy to this which will get you Linux speeds, and that's for the KeeperFX source to be installed inside the **WSL directory**, as opposed to a Windows directory such as `C:\keeperfx\`. It matters a lot where your files are stored. Read on to set up the WSL build environment and install to the WSL directory...

### Setting up WSL build environment for Windows

This step by step guide will help you install the KeeperFX source code to the WSL directory. This special directory treats the files as if they were on Linux, allowing for faster compilation time. Compiling the source code inside a Windows directory (such as `C:\keeperfx\`) is possible but that will be slower.

1) Remove any previous WSL environment. This step will delete all files in your WSL directory, starting from scratch can resolve compilation errors.
To reset your Windows Subsystem for Linux (WSL) directory completely, you can uninstall and reinstall it. Here's how:
Open PowerShell as Administrator and run this command to list the installed distributions:
wsl --list --verbose
To uninstall a distribution (for example, Ubuntu), use this command:
wsl --unregister Ubuntu
This command will delete the instance and all its data. Remember to back up any important data before you uninstall a distribution, as this process will delete all data associated with that distribution.

2) To install the distribution, type "Microsoft Store" into your start menu, open Microsoft Store, search for "Ubuntu" and click "Install".

3) Set your username and password. This is an operating system so your username will be used in the name of your directory like /home/username/keeperfx/.

4) Run WSL.exe (type `WSL` while on your start menu, or type `WSL` into a command prompt or Run prompt)

It'll look something like this:


// You should start out on /home/username/ but if not, then this will take you there
```
cd /home/rainlizard/
```
// This will copy the entire keeperfx source code to your /home/keeperfx/ (the keeperfx folder is created automatically)
// Note that you should avoid directly copying and pasting files from a Windows directory ("C:\keeperfx\") to the WSL directory, instead let the git clone command do it
```
git clone https://github.com/rainlizard/keeperfx
```

// This changes directory, navigating to your keeperfx directory
```
cd /home/rainlizard/keeperfx/
```

// This command installs the application "make" into your emulated Linux Ubuntu OS.
```
sudo apt install make
```
// This command installs mingw which is necessary for compilation
```
sudo apt-get install gcc-mingw-w64-i686
sudo apt-get update
sudo apt-get install g++-mingw-w64
```

// Be sure you're navigated to `/home/rainlizard/keeperfx/` before you run this, or it won't work
```
make -j8 standard
```
Enter `\\wsl$` into the File Explorer's address bar to access your WSL folder, or right click on your desktop go to `New -> Shortcut`, type in `\\wsl$` and this shortcut will take you to the WSL directory where you can see your Linux files and navigate to the KeeperFX source that you've cloned.

To edit the source code on the WSL directory you'll want to:
1. Download [VSCode](https://code.visualstudio.com/)
2. In the `Extensions` tab search for "WSL" and install the WSL plugin.
3. Click the blue symbol in the bottom left corner to "Open a remote window" and open a WSL connection
4. Click `File -> Open Folder` and select your keeperfx folder, perhaps located in `/home/username/keeperfx`

You can set up Github Desktop to point to the WSL directory and use Github Desktop as normal - it does behave a little slower than usual because it's performing actions cross-platform but it's still very usable. When you `Add a local repository` the file path should be that of your keeperfx folder in your WSL directory. It might look something like: `\\wsl.localhost\Ubuntu-22.04\home\username\keeperfx`

### Further automation

After a successful compile your  you can set up the executable to be automatically copied over to your KeeperFX directory. Here's a basic script if you're using WSL on Windows:

Here's a more advanced script that runs gdb.exe to help trace crashes:

In `keeperfx.cfg` set `DISABLE_SPLASH_SCREENS=TRUE` and `SKIP_HEART_ZOOM=TRUE` to further reduce the time spent in the iteration loop.