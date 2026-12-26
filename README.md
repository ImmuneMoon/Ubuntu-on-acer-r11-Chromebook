# Installing Ubuntu on an Acer R11 Chromebook

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Acer R11 Chromebook](https://img.shields.io/badge/Device-Acer%20R11%20Chromebook-4285F4?logo=googlechrome&logoColor=white)
![Requires removing the write-protect screw](https://img.shields.io/badge/Requires-write--protect%20screw%20removal-d73a49)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Ubuntu-on-acer-r11-Chromebook?label=updated)](https://github.com/ImmuneMoon/Ubuntu-on-acer-r11-Chromebook/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Ubuntu-on-acer-r11-Chromebook.pdf)**

---

## **Ubuntu-on-acer-r11-Chromebook**

2 years ago, I put Ubuntu on a Chromebook, and didn't think to document the process besides a social media post. **So I'm doing it now**, let's make more old devices **reusable** and **reduce e-waste.**

---

# **Installing Ubuntu on Acer R11 Chromebook**

---

## **First off,**
shut the Chromebook down fully (not just the lid closed) and unplug its charger before you open it. Then  
you'll need to remove the write-protect screw from the motherboard. There are several screws on the back that can be removed with a Phillips head screwdriver, you'll need a set from a specialty kit most likely,  
**especially for the actual write-protect screw.**

### **Once you take the back off**
you'll see a big black screw nearish to the left-center of the motherboard, it'll have an arrow pointing to it. Just take it out and throw it away, there's no point in putting Chrome OS on it again. If you're not sure what to remove, just google "acer r11 Chromebook write protect screw". Also,  
**it strips easily, so be careful.**

---

## **Enable Developer Mode:**
Hold down the Esc and Refresh keys and Power button to enter recovery mode. At the recovery screen, press  
> **Ctrl+D,**

agree to the prompt, and you’ll boot into developer mode. When you transition to developer mode,  

* **Refresh** is the key with a circular arrow in the top row, above the number keys. Hold **Esc** and **Refresh** together, tap **Power**, then let go.
* The recovery screen says Chrome OS is missing or damaged and asks for a recovery USB stick (unsure of the exact wording). You don't need one: just press **Ctrl+D**.
* The prompt asks you to press **Enter** to turn OS verification off, and warns that local data will be cleared (unsure of the exact wording). Press **Enter** to agree.


### **your Chromebook’s local data will be erased,**  
it can take a little while, just be patient.

### **From now on**, 
whenever you boot your Chromebook (until the new firmware below is in), you’ll see a warning screen. **This is normal.**  
You’ll need to press  
> **Ctrl+D,**

or wait **30 seconds**  to continue booting.

The warning screen says OS verification is off and offers to turn it back on with the **Space** key (unsure of the exact wording). **Don't press Space**: that switches developer mode off and wipes the Chromebook again.

Once in developer mode, **don't worry about setting up an account.** You only need ChromeOS long enough to run one script.

---

## **Now you install your new BIOS**

This replaces the Chromebook's own firmware with **MrChromebox's UEFI firmware** (the "Full ROM"), a standard PC-style BIOS that can start Ubuntu from a USB stick and from the Chromebook's own storage. The write-protect screw has to be out for this, which you've already done.

Older guides point to John Lewis's SeaBIOS script at johnlewis.ie. That site no longer answers. MrChromebox's other kind of firmware, **RW_LEGACY**, isn't offered for the R11 any more either, because the model is past its end-of-life date. The Full ROM is the one that still is.

> **Know the risk first.** Writing new firmware can leave the Chromebook unable to start if it goes wrong partway, and fixing that takes a special clip-on programmer. Keep the charger plugged in the whole time, and don't close the lid or turn it off while the script is working.

**You'll need:**
* **The charger,** plugged in.
* **Your Wi-Fi name and password.** The script downloads the firmware.
* **A USB stick formatted FAT32,** for a backup copy of the Chromebook's original firmware. The script asks for it, and the backup is your only way back to ChromeOS. Most small sticks come as FAT32. To check one on a Windows PC: open File Explorer (**Windows key + E**), click **This PC**, right-click the stick, choose **Properties**, and look at **File system**. If it says something else, right-click the stick, choose **Format**, set **File system** to **FAT32**, and click **Start** (this erases the stick). Windows offers FAT32 only for sticks up to 32 GB (unsure on every Windows version), so use a small one. Eject it before unplugging, as in **After bootable drive is ready** below.

### **1. Connect to Wi-Fi**
On ChromeOS's welcome screens, go as far as the network screen, pick your Wi-Fi, and type its password. You don't need to sign in: once it says it's connected, carry on to step 2 from whatever screen comes next (unsure of the exact screens on your ChromeOS version).

### **2. Open the text console**
Press  
> **Ctrl + Alt + F2**

Chromebook keyboards have no F keys: **F2** is the **→** (forward arrow) key in the top row, between the back arrow and **Refresh**. The screen turns into a black text console that asks `localhost login:`.

Type `chronos` at the `localhost login:` prompt and press **Enter**. On many Chromebooks that's the user name, and it signs you straight in; if it then asks for a password, type `chronos` again (unsure which your firmware asks for).
* **Went well:** a prompt ending in `$` (unsure of the exact text before it).
* **If it says the login is incorrect:** developer mode isn't on; go back to **Enable Developer Mode**.

### **3. Download and start the script**
At the prompt, type this exactly, then press **Enter**:
> **cd; curl -LOf https://mrchromebox.tech/firmware-util.sh && sudo bash firmware-util.sh**

What the parts do:
* `cd` moves you to your home folder, and `;` runs the next command after it.
* `curl` downloads the script from that address. `-L` follows the site's redirect to where the file really is, `-O` saves it under its own name (`firmware-util.sh`), and `-f` stops with an error instead of saving an error page. That's a capital **O** (the letter, not zero) and a lowercase **f**.
* `&&` runs the rest only if the download worked.
* `sudo bash firmware-util.sh` runs the script as the administrator, which it needs to read and write the firmware. Don't type `sudo su` first: the script says running it as the root user breaks things.

* **Went well:** after a few seconds, a menu framed in `*` characters, with details about your Chromebook at the top and numbered options below.
* **If curl says it could not resolve the host:** the Chromebook isn't online. Go back to step 1, then press **Ctrl + Alt + F2** again.
* **If curl reports a certificate error:** run it again with `-LOfk` in place of `-LOf`. MrChromebox's own instructions give this fix; `k` skips the certificate check.
* **The window:** this console stays on screen until you power off in step 6. Don't turn the Chromebook off or close the lid while the script is writing.

### **4. Choose the Full ROM**
The menu lists options such as `1) Install/Update RW_LEGACY Firmware` and `2) Install/Update UEFI (Full ROM) Firmware`. On the R11, option 1 is greyed out. Type `2` and press **Enter**.

* **If it says** `Hardware write-protect enabled, cannot flash Full ROM firmware.`: the write-protect screw is still in. Power off (step 6), take it out as in **First off**, and start again from step 2.

### **5. Answer its questions**
The script asks these, in order:

1. A warning that flashing firmware can brick the device and that **flashing Full ROM firmware will remove your ability to run ChromeOS**, then `Do you wish to continue? [y/N]`. Type `y` and press **Enter** to carry on. Anything else, including just **Enter**, goes back to the menu without changing anything.
2. `NOTE: After flashing UEFI firmware, you will need to install a UEFI-compatible OS; ChromeOS will no longer be bootable.`, then `Press Y to continue or any other key to abort.` Type `y` and press **Enter**. Ubuntu is a UEFI-compatible OS.
3. `Create a backup copy of your stock firmware?`, then `Create backup now? [Y/n]`. Press **Enter** (or type `y`) to make the backup. Typing `n` skips it, and then there's no way back to ChromeOS.
4. `Connect the USB/SD device to store the firmware backup and press [Enter] to continue.` Plug in the FAT32 stick, wait a few seconds, and press **Enter**. It's best to have no other USB stick or SD card plugged in.
5. A list under `Devices available:`, then `Enter the number for the device to be used for firmware backup:`. Type the number next to your stick (it shows the stick's maker and model) and press **Enter**.
6. `Saving firmware backup as stock-firmware-CYAN-<date>.rom`, then `Firmware backup complete. Remove the USB stick and press [Enter] to continue.` The script has already ejected the stick for you, so take it out now and press **Enter**. Copy that `.rom` file onto your PC later and keep it safe.

Then it downloads and writes the firmware by itself: `Downloading Full ROM firmware`, then `Installing Full ROM firmware (may take up to 90s)`. Don't touch anything while it works.

* **Went well:** `Full ROM firmware successfully installed/updated.`, a note that the first start after flashing can take 30 seconds or more, and `Press [Enter] to return to the main menu.` Press **Enter**.
* **If it says** `USB backup device failed to mount; cannot proceed. Ensure your USB is FAT32-formatted and try again.`: the stick isn't FAT32. Nothing was written. Format it as above and start again from step 2.
* **If it says** `An error occurred flashing the Full ROM firmware.`: **don't turn the Chromebook off.** Write down what the screen says and look it up in MrChromebox's [Known Issues](https://docs.mrchromebox.tech/docs/known-issues.html) and [FAQ](https://docs.mrchromebox.tech/docs/faq.html) from another device before you do anything else.

### **6. Power off**
Back at the menu, the bottom line says `Select a numeric menu option or R to reboot P to poweroff Q to quit`. Type `p` and press **Enter**. The Chromebook turns off, and that's the end of the console, so there's nothing to close.

From now on the Chromebook skips the developer mode warning screen and starts straight into the new firmware. MrChromebox's [Firmware Utility Script](https://docs.mrchromebox.tech/docs/fwscript.html) page explains every option in its menu.

---

## **Ubuntu thumb drive,**  
After that, it's time to use or make a live Ubuntu thumb drive, or an operating system of your choice, the lighter the better. Some other recommendations are **Kubuntu**, **Kali** (for the hacker bros), and googling **"lightweight linux distros."** If you need help building a bootable USB, my [Linux install guide](https://github.com/ImmuneMoon/Linux-Install-Guide) walks through it.

---

### **After bootable drive is ready,**  
If you made it on a Windows PC, eject it there first: in File Explorer, right-click the drive, choose **Eject**, and wait for **Safe To Remove Hardware** before you unplug it. A **Problem Ejecting USB Mass Storage Device** notice means a program or window still has a file open on it: close it, and eject again.

Turn off your Chromebook, plug it into its charger, plug in the Ubuntu stick, then turn it on. The first start after the new firmware can show a blank screen for 30 seconds or more; be patient.

* A boot screen with the coreboot logo (a brown hare) appears, with a prompt to press **ESC** (unsure of the exact wording). Press **Esc** while it shows.
* That opens the firmware's main menu. Use the arrow keys to pick **Boot Menu**, and press **Enter**.
* The **Boot Menu** lists the drives. Pick the line with your USB stick's name and press **Enter**. It might take a second to load, but then just follow the install prompts.
* **If the stick isn't in the list:** press **Esc** to go back to the main menu, unplug the stick and plug it back in, wait about 3 seconds, and open **Boot Menu** again. If it's still missing, try the other USB port or another stick.
* Leave the stick plugged in the whole time you're installing. It's only safe to pull out once the Chromebook is off, so there's nothing to eject.

**Ubuntu's installer questions (Ubuntu 24.04 and later), in order.** Other versions and other Linux options ask much the same things in their own words (unsure of the exact order on each version):

| Screen | What it means |
|---|---|
| **Choose your language** | The language for the installer and for Ubuntu. |
| **Accessibility in Ubuntu** | Optional helpers such as a screen reader or larger text. **Next** skips them. |
| **Select your keyboard layout** | The layout printed on your keyboard. |
| **Connect to the internet** | Pick your Wi-Fi and type its password, or choose not to connect. Connecting lets it fetch updates and extra drivers while it installs. |
| **Try or install Ubuntu?** | **Install Ubuntu** carries on. **Try Ubuntu** opens the desktop from the stick without changing anything. |
| **What type of installation?** | **Interactive installation** asks each question. The other choice is for automated setups, so skip it. |
| **What apps would you like to install to start with?** | **Default selection** is the basics, which suits this small Chromebook's storage. **Extended selection** adds office apps and more. |
| **Install recommended proprietary software?** | Third-party drivers for graphics and Wi-Fi, and support for more media formats. Ticking them is usually a good idea when you're online. |
| **How do you want to install Ubuntu?** | **Erase disk and install Ubuntu** wipes the Chromebook's internal storage (ChromeOS too) and installs Ubuntu on it. Pick the internal storage, not the USB stick, if it asks which drive. |
| **Create your account** | Your name, the computer's name, a username (lowercase), and a password. You'll need this password to install updates. |
| **Select your timezone** | Your area. It sets the clock. |
| **Review your choices** | Check it lists the internal storage, then click **Install**. |

When it says Ubuntu is installed, turn the Chromebook off and take the stick out. If you click its **Restart now** button instead, a black screen asks you to remove the installation medium and press **Enter** (unsure of the exact wording): take the stick out, press **Enter**, and it restarts.

And now when you turn it on, it starts straight into Ubuntu: no warning screen and no keys to press. If it ever stops at the hare screen or can't find Ubuntu, press **Esc** at the hare screen, open **Boot Menu**, and pick the internal storage, the line that isn't a USB stick, often named for the built-in eMMC storage chip (unsure of the exact text).

---

# **Congrats, you should have a working ex-chromebook linux machine!**

# **!!! Known issues !!!**
- There is a problem with video playback, likely an incompatible driver or something. The audio will screech, and the video will cut out randomly whether it's in a browser or not.
- **The function keys will likely need mapping**
- Touch screen isn't perfect
