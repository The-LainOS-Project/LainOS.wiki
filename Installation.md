## Installation - Live system

   1. Download LainOS ISO from [releases](https://github.com/The-LainOS-Project/LainOS/releases)

   2. Burn the .iso to USB/DVD with a tool like rufus.

   3. Check your BIOS, UEFI must be ON and Secure Boot OFF.

   4. Boot the system using your USB/DVD, once you are on the user log in select Xfce on the top left button (Calamares only works in Xfce), login with ```user:liveuser and password: ``` (no password) to enter the Xfce live installation environment.

Post installation:

- use `sudo pacman -Sy` to update package databases, followed by `sudo pacman -Syu` to update the system.

- use `chsh -s $(which zsh)` to get the custom shell prompt theme,(reboot for changes to take effect).

- and use `nano` open LazyVim, then Shift+U to update LazyVim once you are in ZSH.

## Installation - Virtual Machine (Virtual Box)

### 1. Download LainOS ISO from [releases](https://github.com/The-LainOS-Project/LainOS/releases).

### 2. Create a New machine.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/1.png" alt="screenshot1" width="700"/>

### 3. Select a name and select the ISO file, select Linux and ArchLinux on Type and Subtype.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/2.png" alt="screenshot2" width="700"/>

### 4. Select the memory (RAM) and CPU Cores that will have the VM, this will depend on your system.
> [!TIP]
> Don't go above green
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/3.png" alt="screenshot3" width="700"/>

### 5. Select the Size of the disk to give to the system and then select finish. 
> minimum: 30gb
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/4.png" alt="screenshot4" width="700"/>

### 6. Go to Settings -> display and select the max video memory for the system.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/5.png" alt="screenshot5" width="700"/>

### 7. The system is done! Launch it, it should look like this, Select the first option.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/6.png" alt="screenshot6" width="700"/>

### 8. This is the LainOS Login, for the first Login you need to do some things.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/7.png" alt="screenshot7" width="700"/>

### 9. Select the top left icon and select ```Xfce Session```
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/8.png" alt="screenshot8" width="700"/>

### 10. Login with the credentials ```"liveuser" " "``` and press login
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/9.png" alt="screenshot9" width="300"/>

### 11. Calamares should open and you will see the installer, in case it doesn't appear select this icon and search it.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/10.png" alt="screenshot10" width="700"/>