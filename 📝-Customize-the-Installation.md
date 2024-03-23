<a name="custom_install"></a>
All configuration files can be edited to add your own tools to the list to customize it (Make sure that the heading must always begin with a `#`).

In this example the configuration file for `infrastructure penetration testing` was selected, which can be found under the following path `Config/Linux/Pentest/Infrastructure/minimal.txt`

<strong>Notice:</strong> The `minimal.txt` is set for special installation, e.g. if you are designing internal penetration tests remotely and can only connect to your target system via SSH and have no way to use GUI-based applications unless X11 forwarding is available.

After opening the file `minimal.txt` with an editor of your choice, you will now see a number of tools that have already been defined for various package managers.

```bash
# APT
bloodhound
dhcpig
fcrackzip

...
```

In this example we add the tool `Feroxbuster` under the header `#APT`, now at the next start the added tool will be installed.

<strong>Notice:</strong> When inserting new tools, make sure that you add it to the correct section of the respective package manager.

```bash
# APT
bloodhound
dhcpig
fcrackzip
feroxbuster

.....
```
Now you can add more tools as you wish.

When you arrive at the `Wget` section, you need to see that they follow the structure below.
```
URL Name Method
```
1. Insert a `URL` in the `first position` and make sure that the links can be called with a direct download and are not provided with a timer.
2. Note the `name` of the program to the `second place`, this is necessary that the file is named with a simpler name during the download and thus it is also easier to filter.
3. In the `third place` now follows the `method`, what kind of format the file has and how the program should behave, for example to unpack an archive. A detailed list of the available methods follows in the next chapter.
<br /><br /><br />


<a name="method_install"></a>
## 📝 Methods Overview
### Archive
With the `Archive` argument you specify that you are downloading an archive, which is then loaded into the provided Python script and unpacked.
```bash
# Wget
https://dl.pstmn.io/download/latest/linux64 Postman Archive
```
### DPKG
The argument `DPKG` is used to download a package, which will be imported/installed afterwards.
```bash
# Wget
https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb chrome DPKG
```
### Executable
With `Executable`, you specify that you are downloading an executable file that is for example downloadable via Github like kerbrute.
```bash
# Wget
https://github.com/ropnop/kerbrute/releases/download/v1.0.3/kerbrute_linux_amd64 kerbrute Executable
```
### Installer
The `Installer` argument specifies that you download an installation package like .msi, which is subsequently launched, as is done with the Soap UI ready, for example, if you use the template for web penetration testing.
```bash
# Wget
https://sh.rustup.rs rust Installer
```
### Extension
With the `Extension` argument you specify that a browser addon should be installed. This has already been implemented for the Web Penetration Testing Template, for example.

<strong>Notice:</strong> Currently this is only possible for Firefox.
```bash
# Wget
https://addons.mozilla.org/android/downloads/file/3616824/foxyproxy_standard-7.5.1.xpi foxyproxy Extension
```
<br /><br />

<a name="custom_install_II"></a>
## 📝 Build From Scratch
You can also build the file from scratch. To do this, navigate to the directory `Config/Linux/Custom` and edit the file `install.txt`
```bash
# APT

# Cargo

# Docker

# Gem

# Git

# Git_Branch

# Git_Submodules

# Go

# NPM

# Python

# Wget

# Wordlists

# Hashcat_Rules
```
---

From `version 0.9b` it is now also possible to perform certain `branches` in Git and also installations with `submodules`.

The following example shows a preview from the `Red Teaming` category.

Please make sure that you also include the name of the branch you are trying to download.

```bash
...

# Git_Branch
https://github.com/PowerShellMafia/PowerSploit dev

# Git_Submodules
https://github.com/cobbr/Covenant

...
```


<a name="custom_install_III"></a>
## 📝 Example Config

```bash
# APT
enum4linux-ng

# Cargo
dfir-toolkit

# Docker
tenableofficial/nessus

# Gem
winrm

# Git
https://github.com/fortra/impacket

# Git_Branch
https://github.com/PowerShellMafia/PowerSploit dev

# Git_Submodules
https://github.com/cobbr/Covenant

# Go
https://github.com/gophish/gophish

# NPM
jwt-cracker

# Python
beautifulsoup4

# Wget
https://dl.pstmn.io/download/latest/linux64 Postman Archive
https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb chrome DPKG
https://github.com/ropnop/kerbrute/releases/download/v1.0.3/kerbrute_linux_amd64 kerbrute Executable
https://addons.mozilla.org/android/downloads/file/3616824/foxyproxy_standard-7.5.1.xpi foxyproxy Extension

# Wordlists
https://github.com/danielmiessler/SecLists

# Hashcat_Rules
https://github.com/stealthsploit/OneRuleToRuleThemStill
```

---

After that, start the tool and select the `Custom` category to use your self-created list.
```bash
💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀
💀                                                       💀
💀                      Yggdrasil                        💀
💀                     Version 0.9c                      💀
💀           Rainer Christian Bjoern Herold              💀
💀                                                       💀
💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀


           Please choose between one category
-------------------------------------------------------------
|                                                           |
| [1] complete    :  installation of all          toolkits  |
| [2] custom      :  installation of custom       tools     |
| [3] forensic    :  installation of forensic     tools     |
| [4] pentest     :  installation of pentest      tools     |
| [5] hardening   :  installation of hardening    tools     |
| [6] training    :  installation of training     tools     |
| [7] red_teaming :  installation of red teaming  tools     |
| [8] development :  installation of development  tools     |
|                                                           |
-------------------------------------------------------------

Your Choice: custom
```
<br /><br />

<a name="customized_scripts"></a>
## 📝 Include Customized Scripts
In addition, it is also possible that you can place your own scripts or packages in the provided `Custom` directory or your own directory and use them in the installation script.

<strong>Currently the following formats are available to install external scripts or packages:</strong>
  - Bash/Shell
  - DPKG

<strong>The following scripts are already included.</strong>

| Bash Script           | Description |
| --------------------- | ----------- |
| display-driver   | The script is used to install a special display driver which allows to use more than one external monitor e.g. via a docking station. |
| edge-install    | This will post-install the Edge web browser. |
| old-kali-wallpapers   | With this script it is possible to install all wallpapers from older Kali releases. |
| wlan-driver       | This script is used to install missing WLAN drivers (Currently limited to `rtl88xxau` and `rtl8188eus`). |
| covenant_install | UNDER CONSTRUCTION |
| burp_install | UNDER CONSTRUCTION |
| sliver_install | UNDER CONSTRUCTION |

You must use the parameter `-cP` in combination with the absolute path, as in the example below

<a name="directory_install"></a>
## Example for All Scripts
```bash
python3 /opt/Yggdrasil/yggdrasil.py -cP /mnt/MY_DIRECTORY
```

## Example for One Script
```bash
python3 /opt/Yggdrasil/yggdrasil.py -cP /opt/Yggdrasil/Custom/old-kali-wallpapers.sh
```

<br />