<a name="overview"></a>
# 🔧 Overview About The Options
UNDER CONSTRUCTION

## Main Category
<br />

| Category | Name | Nr. |
| --- | --- | --- |
| `Main Category` | complete | `1` |
| | custom | `2` |
| | forensic | `3` |
| | pentest | `4` |
| | hardening | `5` |
| | training | `6` |
| | red_teaming | `7` |
| | development | `8` |

## Second Category
<br /> 

### Forensic
| Category | Name | Nr. |
| --- | --- | --- |
| `Forensic` | complete | `1` |
| | cloud | `2` |
| | crypto | `3` |
| | infrastructure | `4` |
| | mobile | `5` |
| | | |


### Pentest
| Category | Name | Nr. |
| --- | --- | --- |
| `Pentest` | infrastructure | `1` |
| | iot | `2` |
| | mobile | `3` |
| | web | `4` |
| | cloud | `5` |
| | | |

### Hardening
| Category | Name | Nr. |
| --- | --- | --- |
| `Hardening` | complete | `1` |
| | cloud | `2` |
| | infrastructure | `3` |
| | | |

### Red Teaming
| Category | Name | Nr. |
| --- | --- | --- |
| `Red Teaming` | complete | `1` |
| | active_directory | `2` |
| | osint | `3` |
| | phishing | `4` |
| | physical | `5` |
| | | |

### Development
| Category | Name | Nr. |
| --- | --- | --- |
| `Development` | complete | `1` |
| | source_code_analysis | `2` |
| | reverse_engineering | `3` |
| | exploit_development | `4` |
| | | |

## Local Hardening Options
<br />

| Category | Name | Nr. |
| --- | --- | --- |
| `Hardening` | complete configuration | `1` |
| | firewall configuration | `2` |
| | sysctl hardening | `3` |
| | SSH hardening | `4` |
| | Apache hardening | `5` |
| | nginx hardening | `6` |

## Custom
<br />

| Category | Name | Nr. |
| --- | --- | --- |
| `Custom Configuration` | complete configuration | `1` |
| | automated updates | `2` |
| | custom configs | `3` |
| | custom screenrc config | `4` |
| | custom vim config | `5` |
| | kali repository change | `6` |
| | workspace file shredding script | `7` |
| | custom tmux config | `8` |

<br /><br />

<a name="automated_install"></a>
# 🔧 Example
If you are already familiar with the program, then you can also run it completely automatically using the `cat <<EOF` command.

```bash
# Automated Variant text based without Hardening
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py -sH
pentest
infrastructure
full
complete
homesen
homesen
cronjob
EOF

# Automated Variant without Hardening with numbers
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py -sH
4
1
1
1
1
1
1
EOF

# Automated Variant with multiple pentesting categories without Hardening with numbers
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py -sH
4
1,5
1
1
1
1
EOF
```

<br /><strong>Notice:</strong> Make sure that if you use the Complete installation from Hardening part, that you also specify the IP address for the SSH server, otherwise you will end up in an exception.

```bash
# Automated Variant with multiple pentesting categories text based
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py
pentest
infrastructure,web
complete
192.168.2.1
complete
homesen
homesen
cronjob
EOF

# Automated Variant with multiple pentesting categories with numbers
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py
4
1,5
1
192.168.2.1
1
1
1
1
EOF
```

<br />