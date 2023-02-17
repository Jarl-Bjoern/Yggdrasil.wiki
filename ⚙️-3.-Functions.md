<a name="useful_functions"></a>
# ⚙️ Useful provided functions
If you have chosen the provided `alias configuration`, you can use the aliases listed in the next chapter.

<a name="nmap_exclude"></a>
## ⚙️ Exclude local IP-Addresses within nmap scans
In some cases, for example, you may receive an entire network as a target, in which case your Kali machine may also be located. As a result, it would be possible that you discover yourself with multiple vulnerabilities, to avoid this, this feature was built.

Whenever nmap is called, all local addresses are automatically included as exclude parameters, so if you have a network (e.g. `192.168.30.0/24`) as target and your machine has the IP address `192.168.30.50`, this and also the local `IPv6 addresses` will be `ignored`.

```r
# Nmap 7.93 scan initiated Thu Feb 16 06:28:47 2023 as:
nmap --exclude 127.0.0.1,::1,192.168.30.50,fe80::20c:29ff:fe69:66b3,172.17.0.1 192.168.30.1

Nmap scan report for 192.168.30.1
Host is up (0.00054s latency).

...
```

<a name="manual_tool_updater"></a>
## ⚙️ Manual Tools Updater
In many cases it can happen that sometimes tools were downloaded via Github, which may not have been fully operational at that time, for this purpose automated tasks were also built, but they always start after `5 hours`.

To speed up the process and manually pull updates from the repos, the alias `git-tools-update` was created.

```r
┌──(kali💀pentest-kali)-[/home/kali]
└─# git-tools-update                                  

Update: /opt/pentest_tools/EyeWitness
Already up to date.
------------------------------------------------
Update: /opt/pentest_tools/evil-winrm
Already up to date.
------------------------------------------------
Update: /opt/pentest_tools/enum4linux-ng
Already up to date.
------------------------------------------------
Update: /opt/pentest_tools/PowerSploit
Already up to date.
------------------------------------------------
Update: /opt/pentest_tools/PEASS-ng
Already up to date.
------------------------------------------------
Update: /opt/pentest_tools/impacket
Already up to date.
------------------------------------------------
```

Furthermore, a manual updater for the package manager `Cargo` has also been created, which can be called using `cargo-tools-update`.

```r
┌──(kali💀pentest-kali)-[/opt]
└─# cargo-tools-update
------------------------------------------------
Update: evtx
    Updating crates.io index
  Installing evtx v0.8.0
  Downloaded fastrand v1.9.0
  Downloaded 1 crate (11.9 KB) in 0.52s
   Compiling autocfg v1.1.0
   Compiling libc v0.2.139
   Compiling cfg-if v1.0.0
   Compiling proc-macro2 v1.0.51
   Compiling unicode-ident v1.0.6
   Compiling quote v1.0.23
   Compiling syn v1.0.107
   Compiling memchr v2.5.0
   Compiling crossbeam-utils v0.8.14
   Compiling serde_derive v1.0.152
   Compiling encoding_index_tests v0.1.4
   Compiling serde v1.0.152
   Compiling log v0.4.17
   Compiling termcolor v1.1.3
   Compiling scopeguard v1.1.0
   Compiling itoa v1.0.5
   Compiling rayon-core v1.10.2
   Compiling regex-syntax v0.6.28
   Compiling serde_json v1.0.93
   Compiling quick-error v1.2.3
   Compiling thiserror v1.0.38
   Compiling anyhow v1.0.69
   Compiling bitflags v1.3.2
   Compiling time-macros v0.2.4
....
```

<strong>Important:</strong> Be careful not to remove the two files `update.info` and `update_cargo.info` from your installation directory, they contain the packages that will be updated.

Last but not least, in some cases an annoying message may appear from the `microcode`, which can be tried to be fixed using the provided alias `microcode-update`.

<strong>Notice:</strong> Only the tools installed by Yggdrasil are affected by an update.

<a name="manual_url_opener"></a>
## ⚙️ Manual URL Opener
In some cases, you may need certain URLs and lack the time to always set them up as home pages in the browser.

The following aliases were created:
  - yggdrasil-education
  - yggdrasil-forensic
  - yggdrasil-hardening
  - yggdrasil-osint

In addition, I have developed another tool <a href="https://github.com/Jarl-Bjoern/Tyr">TYR</a>, which also loads URLs automatically into the default browser. This is integrated by default in Yggdrasil if you have selected the `Penetration Testing` category `Web` during the installation.

<a name="manual_info_show"></a>
## ⚙️ Manual Yggdrasil Info show
After installing Yggdrasil you will get a colored output of minor information, sometimes it may be needed again, to ensure this, this feature was built.

With the alias `yggdrasil-info` the output can be given up as often as you like.

```r
┌──(kali💀pentest-kali)-[/home/kali]
└─# yggdrasil-info     

---------------------------------------------------------------------------------
...

##################### Confirm Shell Configuration ############################
# source ~/.zshrc
##############################################################################

...

######################## Change Default Browser ##############################
# sudo update-alternatives --config x-www-browser
##############################################################################

---------------------------------------------------------------------------------
```

<br />