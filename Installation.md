## Installation - Live system

   1. Download LainOS ISO from [releases](https://gitlab.com/lainos/lainOS/-/releases)

   2. Burn the .iso to USB/DVD with a tool like Balena Etcher.(Rufus may cause issues, either balena etcher or the `dd` command are recommended.)

   3. Check your BIOS, UEFI must be ON and Secure Boot OFF(I'm told that secure boot, doesn't need to be turned off, Libreboot and Coreboot compatible also).

   4. Boot the system using your USB/DVD. Once you are at the user login, select Openbox from the upper left corner menu (Calamares only works in Openbox). Login with ```user:liveuser and password: ``` (no password) to enter the Openbox live installation environment. You DO NOT need an internet connection. Skip the Installer 'No Internet' message.(I will fix this soon)

Post installation: 

-Issue the command `sudo pacman -Syyu` in the terminal to update the package databases and system(and `sudo pacman -Syu` to update every time thereafter), then issue `nano` to activate LazyVim, let it update, followed by Shift+U to force update LazyVim.


## Installation - Virtual Machine (Virtual Box) NOT Recommended: Write the system to a USB for test drives

### 1. Download LainOS ISO from [releases](https://gitlab.com/lainos/lainOS/-/releases).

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

### 12. Select your language and start the install.
> if are an advanced user you can skip to 
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/11.png" alt="screenshot11" width="700"/>

### 13. Here you need to **Erase disk** and select btrfs.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/12.png" alt="screenshot12" width="700"/>


### 14. Here edit your user and select a secure password. (not like mine...)
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/13.png" alt="screenshot13" width="700"/>

### 15. LainOS installer should start now!.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/14.png" alt="screenshot14" width="700"/>

### 16. Once is done shut down the VM and let's move some things.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/15.png" alt="screenshot15" width="700"/>

### 17. You need to go to VM settings -> Storage and select the **Controller: IDE**, You need to disable it clicking the red X.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/16.png" alt="screenshot16" width="700"/>

### 18. Start the VM again, should look like this! Press enter and it should enter again on XFCE.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/17.png" alt="screenshot17" width="700"/>

### 19. Exit the session clicking the top right user.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/18.png" alt="screenshot18" width="700"/>

### 20. Change again the session on the top left corner and select OpenBox.
> Hyprland is not supported on VM for now, on live should work.
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/19.png" alt="screenshot19" width="300"/>

### 21. Insert your credentials and log in!
<img src="https://github.com/The-LainOS-Project/.github/blob/main/images/Install/20.png" alt="screenshot20" width="300"/>

### Common questions.
Why switch to openbox for the install?: Hyprland does not support calamares installer.

I don't remember my credentials! what do i do?: log in with liveuser and create a new user.