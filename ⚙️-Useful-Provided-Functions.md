The page serves as an overview to show which useful functions have been implemented in the tool.

<a name="encrypted_vnc"></a>
## ⚙️ Encrypted VNC Server
In some cases, you may end up on a Windows jumphost through a Citrix host and have no way to post-install tools unless you attempt unauthorized actions. The problem here is that either X11 forwarding is disabled for an SSH session or you have no way to install an X11 client on the jump host, however in some cases you may be able to reach your Kali instance from the jump host on any ports, you can use this to set up a VNC server to use applications like BURP Suite.

In advance, security aspects were also taken into account, since VNC natively acts unencrypted, here, for example, encrypted transmission via a proxy server was ensured and at the same time a password constraint was added to the alias, so that you should not use the same one every time. Furthermore, it is also possible that you accidentally set up the alias and forget to turn off the server again, which would be a vulnerability per se, to counteract this, an idle timeout was set to `900 seconds`.

Use the alias `yggdrasil-vnc` to set up the instance. In the next step, a password is requested to ensure greater security. A randomly generated password is suitable for this purpose using a password manager.

<strong>Notice:</strong> In some cases the firewall settings must reconfigured to open up the proxy port `8081`.

Navigate to the browser on the jumphost and enter the URL `https://<your-kali-machine-ip-address>:8081`. After the page has been called up, the self-signed certificate must be accepted and the sub-item "vnc.html" must be navigated to. The password that was previously entered must then be transferred. Any settings can now be made from the jump host.

<strong>Notice:</strong> In some cases it can happen that the machine is not simply accessible, try here a SSH tunneling and bind the port in your browser, should this also not work, then the variant is omitted.

<p align='left'>
    <a href="https://www.youtube.com/watch?v=dcU8esh6ZYo">
        <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/yggdrasil_vnc_client.jpg" width=1024 height=420>
    </a>
</p>
<br />

<a name="nmap_exclude"></a>
## ⚙️ Exclude Local IP-Addresses Within Nmap Scans
In some cases, for example, you may receive an entire network as a target, in which case your Kali machine may also be located. As a result, it would be possible that you discover yourself with multiple vulnerabilities, to avoid this, this feature was built.

Whenever nmap is called, all local addresses are automatically included as exclude parameters, so if you have a network (e.g. `192.168.30.0/24`) as target and your machine has the IP address `192.168.30.50`, this and also the local `IPv6 addresses` will be `ignored`.

```r
# Nmap 7.93 scan initiated Thu Feb 16 06:28:47 2023 as:
nmap --exclude 127.0.0.1,::1,192.168.30.50,fe80::20c:29ff:fe69:66b3,172.17.0.1 192.168.30.1

Nmap scan report for 192.168.30.1
Host is up (0.00054s latency).

...
```
<br /><br />

<a name="manual_tool_updater"></a>
## ⚙️ Manual Tools Updater
In many cases it can happen that sometimes tools were downloaded via Github, which may not have been fully operational at that time, for this purpose automated tasks were also built, but they always start after `5 hours`.

To speed up the process and manually pull updates from the repos, the alias `git-tools-update` was created.

<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/git_tools_update.gif" width=700 height=500>
</p>

Furthermore, a manual updater for the package manager `Cargo` has also been created, which can be called by using `cargo-tools-update`.

<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/cargo_update_tools.gif" width=700 height=500>
</p>

<strong>Important:</strong> Be careful not to remove the two files `update.info` and `update_cargo.info` from your installation directory, they contain the packages that will be updated.

<strong>Notice:</strong> Only the tools installed by Yggdrasil are affected by an update.
<br /><br />

<a name="manual_url_opener"></a>
## ⚙️ Manual URL Opener
In some cases, you may need certain URLs and lack the time to always set them up as home pages in the browser.

<br />

| Alias                 | Description |
| --------------------- | ----------- |
| yggdrasil-education   | This alias is used to load pages into your default browser, which can be used for training purposes. |
| yggdrasil-forensic    | This alias is used to load web pages into your browser that are relevant for forensic purposes. |
| yggdrasil-hardening   | This alias is used to load web pages that are relevant for hardening purposes. |
| yggdrasil-osint       | This alias opens URLs that are relevant for OSINT. |
| yggdrasil-pentesting  | This alias is used to load web pages into your browser that are relevant for pentest purposes. **(Available at Version 0.9b)** |
| yggdrasil-web | This alias is used to load web pages that are relevant for web pentests. **(Available at Version 0.9c)** |
| yggdrasil-custom | This alias is used to load your own configured web pages. **(Available at Version 0.9c)** |

In this example, the alias `yggdrasil-education` was used.

<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/yggdrasil_url_opener.gif" width=700 height=500>
</p>

<br />

In addition, I have developed another tool <a href="https://github.com/Jarl-Bjoern/Tyr">TYR</a>, which also loads URLs automatically into the default browser. This is integrated by default in Yggdrasil if you have selected the `Penetration Testing` category `Web` during the installation.
<br /><br />

<a name="manual_info_show"></a>
## ⚙️ Manual Yggdrasil Info Show
After installing the tool, a colored output with useful information is displayed, which can be called up again using the alias `yggdrasil-info`.

<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/yggdrasil_info.gif" width=700 height=500>
</p>
<br />

<a name="manual_rust_update"></a>
## ⚙️ Manual Rust Updater
In some cases, it is not possible to install various cargo packages due to an outdated version of Rust.

The alias `yggdrasil-rust-update` attempts to update the current Rust version to the latest version.

**Notice: Only available at version 0.9b**
<br /><br />

<a name="ls_replace"></a>
## ⚙️ Exa as Replace for Ls
It has been noticed that a colored display of texts makes more sense to find one's way around more quickly, especially with large amounts of data. In the course of this, the tool `ls` was replaced with the tool `Exa`.

**Notice: Note that the replacement is done only if you had selected the configuration of `aliases`, because for this the alias `ls` is overwritten.**

With the command `ls` exa is used.

<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/exa_demonstration.jpg" width=474 height=198>
</p>
<br />

<a name="external_scripts"></a>
## ⚙️ Provided External Scripts
The developer has also already provided smaller scripts, which are located in folder `Custom`.

| Script           | Description |
| --------------------- | ----------- |
| display-driver   | The script is used to install a special display driver which allows to use more than one external monitor e.g. via a docking station. |
| edge-install    | This will post-install the Edge web browser. |
| old-kali-wallpapers   | With this script it is possible to install all wallpapers from older Kali releases. |
| wlan-driver       | This script is used to install missing WLAN drivers (Currently limited to `rtl88xxau` and `rtl8188eus`). |
| covenant_install | UNDER CONSTRUCTION |
| burp_install | UNDER CONSTRUCTION |
| sliver_install | UNDER CONSTRUCTION |

The scripts listed can be installed with the `-cP` parameter or manually (eg. `sudo bash /opt/yggdrasil/custom/wlan-driver.sh`).
<br /><br />

<a name="provided_aliases"></a>
## ⚙️ More Provided Aliases
There are many more aliases available, which are implemented by Yggdrasil. A detailed list and description can be found in the table below.

| Alias | Description |
| ----- | ----------- |
| cls | This alias can also be used to clear the terminal as usual under Windows. |
| df | The command displays the output as human readable. |
| du | The command displays the output as human readable. |
| ffs | The last command is repeated with sudo. |
| grep | The matches are highlighted in red. |
| kali-repo-switch | This alias can be used to manually switch between the download repositories `kali-last-snapshot` and `kali-rolling`. |
| ls_old | This alias was designed to use the old `ls` command instead of the new one with `exa`. |
| microcode-update | In some cases an annoying message may appear from the `microcode`, which can be tried to be fixed using the provided alias `microcode-update`. |
| rot13 | The alias is used to encrypt a provided text in the Caesar 13 rotation. Example: `echo "hello world" | rot13` |
| sslyze | This command activates all options when checking TLS with sslyze. |

<br /><br />

<a name="provided_custom_confs"></a>
## ⚙️ Provided Custom Configs
Various custom configurations can be selected within the selection menu. The exact functions are described as follows.

### 🔗 Screenrc
<h4>HomeSen's Config</h4>

The config provided by `@HomeSen` offers a reskin of the original interface.
<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/yggdrasil_homesen_screenrc_conf.png" width=800 height=560>
</p>

----

<h4>Jarl-Bjoern's Config</h4>

The config provided by `@Jarl-Bjoern` offers a reskin of the original interface and additionally five tabs are opened at the start of a new `Screen` session.
<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/yggdrasil_bjoern_screenrc_conf.png" width=800 height=560>
</p>


### 🔗 Tmux
<h4>Jarl-Bjoern's Config</h4>

The config provided by `@Jarl-Bjoern` offers a reskin of the original interface.
<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/yggdrasil_tmux_conf.png" width=800 height=560>
</p>

### 🔗 Vim
<h4>HomeSen's Config</h4>

`set laststatus=2` forces the status bar to always be displayed.

In addition, the status bar shows the following things:
- the current file
- which syntax was used
- the current position of the cursor (column, line and relative to the file size)

<p align='center'>
    <img src="https://github.com/Jarl-Bjoern/Jarl-Bjoern/blob/main/Screencasts/yggdrasil_vim_config.png">
</p>

---

<h4>Nayaningaloo's Config</h4>
UNDER CONSTRUCTION

<br />