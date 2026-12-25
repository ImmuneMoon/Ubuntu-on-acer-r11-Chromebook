# Installing Ubuntu on an Acer R11 Chromebook

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Acer R11 Chromebook](https://img.shields.io/badge/Device-Acer%20R11%20Chromebook-4285F4?logo=googlechrome&logoColor=white)
![Requires removing the write-protect screw](https://img.shields.io/badge/Requires-write--protect%20screw%20removal-d73a49)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Ubuntu-on-acer-r11-Chromebook?label=updated)](https://github.com/ImmuneMoon/Ubuntu-on-acer-r11-Chromebook/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Ubuntu-on-acer-r11-Chromebook.pdf)**

---

## **Ubuntu-on-acer-r11-Chromebook**

2 Years ago, I put Ubuntu on a chromebook, and didnt think to document the process besides a social media post. **So I'm doing it now**, lets make more old devices **reusable** and **reduce e-waste.**

---

# **Installing Ubuntu on acer r11 Chromebook**

---

## **First off,**
shut the Chromebook down fully (not just the lid closed) and unplug its charger before you open it. Then  
youll need to remove the write protect screw from the motherboard. There are several screws on the back that can be romoved with a phillips head screwdriver, youll need a set from a specialty kit most likely,  
**especially for the actual write protect screw.**

### **Once you take the back off**
you'll see a big black screw nearish to the left-center of the motherboard, it'll have an arrow pointing to it. Just take it out and throw it away, theres no point and putting chrome os on it again. If you're not sure what to remove, just google "acer r11 Chromebook write protect screw". Also,  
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
whenever you boot your Chromebook, you’ll see a warning screen. **This is normal.**  
You’ll need to press  
> **Ctrl+D,**

or wait **30 seconds**  to continue booting.

The warning screen says OS verification is off and offers to turn it back on with the **Space** key (unsure of the exact wording). **Don't press Space**: that switches developer mode off and wipes the Chromebook again.

Once in developer mode, **dont worry about setting up an account,** just skip through and log in under guest.

---

## **Now you install your new bios**
Log in to your wifi and press  
> **CTRL+ALT+T**

to open a crosh session in your browser.  

To connect to Wi-Fi as a guest, click the clock in the bottom right corner, click the Wi-Fi icon, pick your network, and type its password. **Ctrl+Alt+T** then opens a browser tab with a `crosh>` prompt (crosh is ChromeOS's own small terminal).

We're going to use the  **johnlewis BIOS,**  cuz I like it and it's simple and was the best choice at the time. The johnlewis BIOS is a custom version of seaBios

Then type  
> **shell**

and hit  
> **enter**

there, Type:
> **cd;bash <(curl https://johnlewis.ie/flash_cb_fw.sh)**

Choose the option to  
> **Modify my Chromebook’s RW_LEGACY slot**

and follow the on-screen instructions.

What these do:
* `shell` switches crosh into a full Linux command line. It only works in developer mode. **Went well:** the prompt changes from `crosh>` to one ending in `$`. **If it says the command isn't found or isn't allowed:** developer mode isn't on; go back to **Enable Developer Mode**.
* `cd` moves you to your home folder, and `;` runs the next command after it. `curl https://johnlewis.ie/flash_cb_fw.sh` downloads the firmware script from that address, and `bash <( ... )` runs what it downloads.
* **Went well:** the script starts and shows a menu with the RW_LEGACY option. Choose it by typing the number or letter shown next to it and pressing **Enter** (unsure how this script labels its choices).
* **If curl says it could not resolve or connect to the host:** check the Wi-Fi first. If the Chromebook is online and it still fails, the script's site may be offline. MrChromebox's firmware utility (mrchromebox.tech) also installs RW_LEGACY firmware on many Chromebooks, but its steps differ from this guide (unsure whether it covers this model the same way).
* **The window:** keep the crosh tab open until the script says it's done. Closing it partway through stops the script while it's writing firmware. When it's finished, you can close the tab.

---

### **Enable USB boot**
Pressing  
> **Ctrl + D**
 
at the screen with the red exclamation mark on startup will take you to your **Chrome OS install**, but pressing  
> **Ctrl + L**

will take you to the **BIOS screen** where you will boot from your USB drive that you either have prepared, or will make after this.

---

### **Let’s turn on the Ctrl + L functionality next:**

1. Press:
   > **Ctrl + D**
   
   at the initial startup screen to load Chrome OS.  
2. Press:
   > **Ctrl + Alt + F2**
   
   at the Chrome OS login screen.  

   Chromebook keyboards have no F keys: **F2** is the **→** (forward arrow) key in the top row, between the back arrow and **Refresh**. The screen turns into a black text console that asks `localhost login:`.

Login using the password:
> **chronos**  

Type `chronos` at the `localhost login:` prompt and press **Enter**. On many Chromebooks that's the user name, and it signs you straight in; if it then asks for a password, type `chronos` again (unsure which your firmware asks for).

At the terminal prompt, type:
> **sudo crossystem dev_boot_usb=1 dev_boot_legacy=1**

* `sudo` runs the command as the administrator. `crossystem` changes the Chromebook's firmware settings. `dev_boot_usb=1` allows starting from a USB drive, and `dev_boot_legacy=1` allows **Ctrl + L** to start the BIOS you installed.
* **Went well:** it prints nothing and goes back to the prompt.
* **If it prints an error** about a parameter, check the spelling (underscores, no spaces around `=`) and try again. If it says the command isn't found, you're at the login prompt still, not signed in (unsure of the exact error text).
  
Power off the Chromebook by typing in: 
> **sudo poweroff**

`sudo poweroff` shuts the Chromebook down. The screen goes dark, and that's the end of this text console, so there's nothing to close.

Now on startup, if you press  
> **Ctrl + L,**

you will get the  
> **BIOS screen**

instead of Chrome OS.

---

## **Ubuntu thumb drive,**  
After that, it's time to use or make a live Ubuntu thumb drive, or an operating system of your choice, the lighter the better. Some other recommendations are **Kubuntu**, **Kali** (for the hacker bros), and googling **"lightweight linux distros."** If you need help building a bootable USB, my [Linux install guide](https://github.com/ImmuneMoon/Linux-Install-Guide) walks through it.

---

### **After bootable drive is ready,**  
If you made it on a Windows PC, eject it there first: in File Explorer, right-click the drive, choose **Eject**, and wait for **Safe To Remove Hardware** before you unplug it. A **Problem Ejecting USB Mass Storage Device** notice means a program or window still has a file open on it: close it, and eject again.

Turn off your Chromebook, plug it in to a power supply, then turn it back on. Hit  
> **Ctrl + L**

again, then  
> **esc**

and select the USB stick name. After, it might take a second to load but just follow the install prompts. I used  
> **RW_LEGACY**

I believe, but once the install is finished, turn off your Chromebook and unplug your thumbdrive.

* The BIOS screen shows a line asking you to press **ESC** for the boot menu. The menu is a numbered list of drives: press the number next to the line with your USB stick's brand or model name (unsure of the exact text).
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

When it says Ubuntu is installed, turn the Chromebook off and take the stick out, as above. If you click its **Restart now** button instead, a black screen asks you to remove the installation medium and press **Enter** (unsure of the exact wording): take the stick out, press **Enter**, and it restarts to the warning screen below.

And now when you turn it back on it'll be on that warning screen again, but just hit  
> **Ctrl + L, esc,**

then select the internal storage and it'll boot into your Ubuntu install.

The internal storage is the line in that numbered list that isn't your USB stick, often named for the built-in storage chip, such as eMMC (unsure of the exact text). Press its number.

You’ll have to do this every time unless you get another bios or modify it for a fast boot, or just wait 30 seconds for it to power on by itself. 
### **It'll beep a few times when you just let it boot on its own, that's normal.**

---

# **Congrats, you should have a working ex-chromebook linux machine!**

# **!!! Known issues !!!**
- There is a problem with video playback, likely an imncompatible driver or something. The audio will screech, and the video will cut out randomly whether its on a browser or now.
- **The function keys will likely need mapping**
- Touch screen isnt perfect
